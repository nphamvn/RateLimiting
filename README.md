# Rate Limiting trong ASP.NET Core 10.0

Tài liệu tóm tắt từ [Microsoft Docs](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit?view=aspnetcore-10.0).

---

## Tại sao cần Rate Limiting?

- **Chống lạm dụng**: Giới hạn số request của một user/client trong một khoảng thời gian.
- **Đảm bảo công bằng**: Tránh một user độc chiếm tài nguyên.
- **Bảo vệ tài nguyên**: Ngăn server bị quá tải.
- **Tăng cường bảo mật**: Giảm thiểu rủi ro DoS attack.
- **Quản lý chi phí**: Kiểm soát lượng request được xử lý.

> **Lưu ý**: Rate limiting **không** đủ để chống DDoS. Cần thêm các giải pháp như Azure WAF, Cloudflare, AWS Shield.

---

## Setup cơ bản

```csharp
// 1. Đăng ký service
builder.Services.AddRateLimiter(options => { ... });

// 2. Bật middleware (phải gọi sau UseRouting nếu dùng named policies)
app.UseRouting();
app.UseRateLimiter();

// 3. Áp dụng policy lên endpoint
app.MapGet("/api/resource", () => "Hello").RequireRateLimiting("policyName");
```

---

## 4 Thuật toán Rate Limiting

### 1. Fixed Window Limiter

Chia thời gian thành các **cửa sổ cố định**. Mỗi cửa sổ có giới hạn request riêng. Khi cửa sổ hết hạn, counter reset về 0.

```
|-- 12 giây --|-- 12 giây --|-- 12 giây --|
|  4 requests |  4 requests |  4 requests |
```

**Nhược điểm**: Có thể bị burst gấp đôi tại ranh giới giữa 2 cửa sổ (cuối cửa sổ cũ + đầu cửa sổ mới).

```csharp
builder.Services.AddRateLimiter(_ => _
    .AddFixedWindowLimiter(policyName: "fixed", options =>
    {
        options.PermitLimit = 4;                                    // Tối đa 4 request
        options.Window = TimeSpan.FromSeconds(12);                  // Mỗi 12 giây
        options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        options.QueueLimit = 2;                                     // Queue tối đa 2 request
    }));
```

---

### 2. Sliding Window Limiter

Tương tự Fixed Window nhưng chia cửa sổ thành **các segment nhỏ hơn**. Cửa sổ "trượt" theo thời gian — request từ segment đã hết hạn (1 cửa sổ trước) được **hoàn trả** lại vào segment hiện tại.

```
Window = 30s, Segments = 3 → mỗi segment = 10s
Tại t=30s: request từ t=0 được hoàn trả lại
```

**Ưu điểm**: Mượt hơn Fixed Window, không bị burst tại ranh giới.

```csharp
builder.Services.AddRateLimiter(_ => _
    .AddSlidingWindowLimiter(policyName: "sliding", options =>
    {
        options.PermitLimit = 100;
        options.Window = TimeSpan.FromSeconds(30);
        options.SegmentsPerWindow = 3;                              // Chia thành 3 segment × 10s
        options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        options.QueueLimit = 10;
    }));
```

---

### 3. Token Bucket Limiter

Có một "bucket" chứa token. Mỗi request tiêu thụ 1 token. Token được **nạp lại cố định** sau mỗi chu kỳ (không phụ thuộc vào lịch sử như Sliding Window). Số token không vượt quá giới hạn bucket.

```
TokenLimit = 100, ReplenishmentPeriod = 10s, TokensPerPeriod = 20
t=0:  100 tokens → dùng 20 → còn 80
t=10: 80 + 20 = 100 tokens → dùng 10 → còn 90
```

**Ưu điểm**: Cho phép burst ngắn hạn trong giới hạn bucket, phù hợp khi traffic không đều.

```csharp
builder.Services.AddRateLimiter(_ => _
    .AddTokenBucketLimiter(policyName: "token", options =>
    {
        options.TokenLimit = 100;
        options.ReplenishmentPeriod = TimeSpan.FromSeconds(10);
        options.TokensPerPeriod = 20;
        options.AutoReplenishment = true;                           // Tự động nạp token
        options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        options.QueueLimit = 5;
    }));
```

---

### 4. Concurrency Limiter

Giới hạn **số request đang xử lý đồng thời**, không quan tâm đến thời gian. Mỗi request vào giảm 1, request xong tăng 1.

**Dùng khi**: Endpoint tốn nhiều tài nguyên (CPU, DB), cần giới hạn tải đồng thời thay vì tổng số request.

```csharp
builder.Services.AddRateLimiter(_ => _
    .AddConcurrencyLimiter(policyName: "concurrency", options =>
    {
        options.PermitLimit = 10;                                   // Tối đa 10 request đồng thời
        options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        options.QueueLimit = 5;
    }));
```

---

## So sánh các thuật toán

| Thuật toán | Giới hạn theo | Chống burst | Độ phức tạp |
|---|---|---|---|
| Fixed Window | Tổng request / window | Yếu | Thấp |
| Sliding Window | Tổng request / window trượt | Tốt | Trung bình |
| Token Bucket | Token có sẵn | Tốt (burst trong giới hạn) | Trung bình |
| Concurrency | Request đồng thời | N/A | Thấp |

---

## Partitioned Rate Limiting

Chia traffic thành các "bucket" độc lập theo key, mỗi bucket có counter riêng.

### Theo IP Address
```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
    RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: httpContext.Connection.RemoteIpAddress?.ToString() ?? "unknown",
        factory: _ => new FixedWindowRateLimiterOptions { PermitLimit = 50, Window = TimeSpan.FromMinutes(1) }));
```

### Theo User Identity
```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
    RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: httpContext.User.Identity?.Name ?? "anonymous",
        factory: _ => new FixedWindowRateLimiterOptions { PermitLimit = 100, Window = TimeSpan.FromMinutes(1) }));
```

### Theo API Key (tiered service)
```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
{
    var apiKey = httpContext.Request.Headers["X-API-Key"].ToString();
    int limit = apiKey == "premium-key" ? 1000 : 100;
    return RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: apiKey,
        factory: _ => new FixedWindowRateLimiterOptions { PermitLimit = limit, Window = TimeSpan.FromMinutes(1) });
});
```

---

## Chained Limiters

Kết hợp nhiều limiter chạy tuần tự — request phải pass **tất cả** limiter.

```csharp
// Ví dụ: tối đa 4 req/2s VÀ tối đa 20 req/30s
_.GlobalLimiter = PartitionedRateLimiter.CreateChained(
    PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
        RateLimitPartition.GetFixedWindowLimiter(
            httpContext.Request.Headers.UserAgent.ToString(),
            _ => new FixedWindowRateLimiterOptions { PermitLimit = 4, Window = TimeSpan.FromSeconds(2), AutoReplenishment = true })),
    PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
        RateLimitPartition.GetFixedWindowLimiter(
            httpContext.Request.Headers.UserAgent.ToString(),
            _ => new FixedWindowRateLimiterOptions { PermitLimit = 20, Window = TimeSpan.FromSeconds(30), AutoReplenishment = true })));
```

---

## Xử lý khi bị từ chối (OnRejected)

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.OnRejected = async (context, cancellationToken) =>
    {
        // Thêm header Retry-After nếu có
        if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
        {
            context.HttpContext.Response.Headers.RetryAfter =
                ((int)retryAfter.TotalSeconds).ToString();
        }

        context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        await context.HttpContext.Response.WriteAsync("Too many requests. Please try again later.", cancellationToken);
    };
});
```

---

## Request Queuing

Khi bị rate limit, thay vì từ chối ngay, request được **đưa vào hàng đợi** chờ slot trống.

```csharp
options.AddFixedWindowLimiter("api", opt =>
{
    opt.PermitLimit = 10;
    opt.Window = TimeSpan.FromSeconds(10);
    opt.QueueLimit = 5;                                    // Queue tối đa 5 request
    opt.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
});
```

---

## Attributes cho Controller/Razor Pages

```csharp
[EnableRateLimiting("fixed")]          // Áp dụng policy "fixed" cho cả controller
public class MyController : Controller
{
    public IActionResult Index() => View();           // Dùng "fixed"

    [EnableRateLimiting("sliding")]                   // Override bằng "sliding"
    public IActionResult Privacy() => View();

    [DisableRateLimiting]                             // Tắt hoàn toàn rate limiting
    public IActionResult NoLimit() => View();
}
```

> `[DisableRateLimiting]` vô hiệu hóa **cả named policy lẫn global limiter**.

---

## Global Limiter vs Named Policy

| | Global Limiter | Named Policy |
|---|---|---|
| Áp dụng | Tự động cho **tất cả** endpoint | Phải gọi `.RequireRateLimiting()` hoặc `[EnableRateLimiting]` |
| Cấu hình qua | `options.GlobalLimiter` | `AddFixedWindowLimiter(name, ...)` |
| Có thể kết hợp | Có (chạy cùng named policy) | Có |

---

## Thứ tự Middleware

```csharp
app.UseRouting();
app.UseRateLimiter();       // Phải sau UseRouting khi dùng named policies
app.UseEndpoints(...);
```

---

## Kế hoạch implement

Mục tiêu: Demo tất cả 4 thuật toán trên các endpoint riêng biệt, có partitioning theo IP/user, chained limiter, và custom rejection response.

| Endpoint | Thuật toán | Ghi chú |
|---|---|---|
| `GET /fixed` | Fixed Window | 4 req / 12s |
| `GET /sliding` | Sliding Window | 100 req / 30s, 3 segments |
| `GET /token` | Token Bucket | 100 tokens, nạp 20 / 10s |
| `GET /concurrency` | Concurrency | 5 req đồng thời |
| `GET /partitioned` | Fixed Window + Partition by IP | Mỗi IP có bucket riêng |
| `GET /chained` | Chained (Fixed × 2) | 4/2s VÀ 20/30s |
