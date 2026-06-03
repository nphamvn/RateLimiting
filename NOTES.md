# Q&A Notes — Rate Limiting ASP.NET Core

---

## Q1: `AddFixedWindowLimiter` mặc định limit theo gì? Theo IP address không?

**Không.** `AddFixedWindowLimiter` (named policy) mặc định **không partition theo gì cả** — tất cả request từ mọi người dùng chung **1 counter duy nhất** trên toàn server.

```csharp
// Đây là: tổng cộng 4 req/12s cho CẢ SERVER
options.AddFixedWindowLimiter("fixed", opt =>
{
    opt.PermitLimit = 4;
    opt.Window = TimeSpan.FromSeconds(12);
});
```

Muốn per-IP thì phải dùng `GlobalLimiter` + `PartitionedRateLimiter` với `partitionKey` là IP:

```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(ctx =>
    RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: ctx.Connection.RemoteIpAddress?.ToString() ?? "unknown",
        factory: _ => new FixedWindowRateLimiterOptions { PermitLimit = 4, Window = TimeSpan.FromSeconds(12) }));
```

---

## Q2: Bức tranh tổng quát — các thành phần cần config trong `AddRateLimiter`

```
AddRateLimiter(options =>
{
    options.GlobalLimiter = ...         // (1)
    options.AddFixedWindowLimiter(...)  // (2)
    options.OnRejected = ...            // (3)
    options.RejectionStatusCode = ...   // (4)
})
```

### (1) `GlobalLimiter` — optional
- Type: `PartitionedRateLimiter<HttpContext>`
- Áp dụng **tự động cho tất cả endpoint**
- Chạy **trước** named policy
- **Mặc định**: `null` → không có global limit

### (2) Named Policies — optional
- Đăng ký bằng `Add*Limiter(name, ...)`
- **Chỉ chạy khi endpoint opt-in** qua `.RequireRateLimiting("name")` hoặc `[EnableRateLimiting("name")]`
- **Mặc định**: không có → endpoint không bị limit (trừ GlobalLimiter)

### (3) `OnRejected` — optional
- Callback khi request bị từ chối
- **Mặc định**: trả `503 Service Unavailable`, body rỗng

### (4) `RejectionStatusCode` — optional
- **Mặc định**: `503 Service Unavailable`
- Thường override thành `429 Too Many Requests`
- Bị ignore nếu tự set status code trong `OnRejected`

### Flow khi có request:

```
Request đến
    ↓
[GlobalLimiter] ← nếu có, partition theo key
    ↓ pass
[Named Policy] ← nếu endpoint có RequireRateLimiting
    ↓ pass
Handler xử lý request

    ↓ (nếu bất kỳ limiter nào reject)
OnRejected → trả response (mặc định 503)
```

---

## Q3: `GlobalLimiter` bắt buộc dùng `PartitionedRateLimiter`? Có type khác không? Quan hệ với `AddFixedWindowLimiter`?

### Type hierarchy

Có 2 tầng trừu tượng hoàn toàn **khác nhau**:

```
System.Threading.RateLimiting
│
├── RateLimiter (abstract)                        ← single limiter, 1 counter
│   ├── FixedWindowRateLimiter
│   ├── SlidingWindowRateLimiter
│   ├── TokenBucketRateLimiter
│   └── ConcurrencyLimiter
│
└── PartitionedRateLimiter<TResource> (abstract)  ← nhiều counter, chia theo key
    └── (internal implementations)
        tạo qua:
        - PartitionedRateLimiter.Create<TResource, TKey>(...)
        - PartitionedRateLimiter.CreateChained(...)
```

`GlobalLimiter` có type là `PartitionedRateLimiter<HttpContext>` — không có V2, không có interface khác. **Bắt buộc là `PartitionedRateLimiter`** vì framework cần resolve limiter per-request dựa vào `HttpContext`.

Không thể gán `RateLimiter` trực tiếp vào `GlobalLimiter`.

### `GlobalLimiter` vs `AddFixedWindowLimiter` — không liên quan nhau

Cả hai đều *dùng* `FixedWindowRateLimiter` bên dưới, nhưng là 2 instance độc lập:

```
GlobalLimiter
└── PartitionedRateLimiter.Create(...)
    └── factory: ctx => RateLimitPartition.GetFixedWindowLimiter(...)
        └── tạo FixedWindowRateLimiter (1 cái per partition key)

options.AddFixedWindowLimiter("fixed", ...)
└── tạo 1 FixedWindowRateLimiter duy nhất (1 counter chung)
```

Khi request đến endpoint có `.RequireRateLimiting("fixed")`:

```
Request
  ↓
GlobalLimiter → FixedWindowRateLimiter [per IP]     ← chạy trước
  ↓ pass
Named policy "fixed" → FixedWindowRateLimiter [1 counter chung]
  ↓ pass
Handler
```

`FixedWindowLimiter` chỉ là thuật toán được dùng lại ở cả hai nơi, **không chia sẻ state**.

---

## Q4: Tại sao đặt tên là `GlobalLimiter` thay vì `PartitionedRateLimiter`? Named policy hay GlobalLimiter dùng nhiều hơn?

### Tại sao tên là `GlobalLimiter`?

Tên `GlobalLimiter` mô tả **scope** (áp dụng cho tất cả request), không mô tả **type**. Đây là design không tốt của ASP.NET Core team — tên property và type không khớp về ngữ nghĩa. Phải nhìn vào type signature mới biết:

```csharp
public PartitionedRateLimiter<HttpContext>? GlobalLimiter { get; set; }
```

### Named policy vs GlobalLimiter — cái nào dùng nhiều hơn?

Trong production: **GlobalLimiter dùng nhiều hơn**, vì hầu như lúc nào cũng cần per-IP hoặc per-user.

Named policy (`AddFixedWindowLimiter`, ...) là shortcut cho trường hợp đơn giản, nhưng có giới hạn (1 counter chung). Thực ra named policy cũng có overload mạnh hơn:

```csharp
// Overload đơn giản — 1 counter chung
options.AddFixedWindowLimiter("fixed", opt => { opt.PermitLimit = 10; ... });

// Overload mạnh hơn — có thể partition
options.AddPolicy("fixed", PartitionedRateLimiter.Create<HttpContext, string>(ctx => ...));
```

| | Named Policy (helper) | GlobalLimiter |
|---|---|---|
| Scope | Chỉ endpoint opt-in | Tất cả endpoint |
| Partition | Không (mặc định) | Bắt buộc có |
| Use case | Demo, internal API đơn giản | Production, public API |
