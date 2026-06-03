# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the application
dotnet run

# Run with hot reload
dotnet watch run

# Build
dotnet build

# Restore dependencies
dotnet restore
```

The app runs at `http://localhost:5295` (HTTP) or `https://localhost:7107` (HTTPS) in the default launch profile.

## Architecture

This is a minimal **ASP.NET Core 10.0** web API project targeting .NET 10 (`net10.0`). The entire application lives in [Program.cs](Program.cs) using the minimal API pattern — no controllers, no Startup class.

The project is named `RateLimiting`, suggesting the intent is to demonstrate or implement ASP.NET Core rate limiting middleware (`Microsoft.AspNetCore.RateLimiting`).

**Current state:** Single `/weatherforecast` endpoint used as a test scaffold. Rate limiting features have not yet been implemented.

**Key files:**
- [Program.cs](Program.cs) — all middleware registration and endpoint definitions
- [RateLimiting.http](RateLimiting.http) — HTTP client test file for manually hitting endpoints
- [Properties/launchSettings.json](Properties/launchSettings.json) — local dev ports and environment config
