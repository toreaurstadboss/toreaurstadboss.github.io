---
layout: default
title: SNOMED CT with C# - Run the Demo
---

<div class="lecture-menu">
  <a href="SnomedCSharp-Overview.html">1. Overview</a>
  <a href="SnomedCSharp-Architecture.html">2. Architecture</a>
  <a href="SnomedCSharp-Setup.html" aria-current="page">3. Run the Demo</a>
  <a href="SnomedCSharp-MinimalApi.html">4. Minimal API</a>
  <a href="SnomedCSharp-Blazor.html">5. Blazor Browser</a>
</div>

# Run the Demo

Requirements:

- .NET 10 SDK
- Docker Desktop
- An imported SNOMED CT RF2 release in Snowstorm

If you have not imported terminology data yet, follow [Lecture 3](../lecture3/Snowstorm.html) first. Clone the [demo repository](https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp), then start Snowstorm from its `Server` folder:

```powershell
git clone https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp.git
Set-Location Snowstorm.Snowmed.CSharp\Server
docker compose up -d
```

From the repository root, start the Minimal API:

```powershell
dotnet run --project Client\Snowstorm.Snomed.Csharp.MinimalApi --launch-profile https
```

In another terminal, start the Blazor app:

```powershell
dotnet run --project Client\Snowstorm.Snomed.Csharp.DemoClient.Blazor --launch-profile https
```

If needed, trust the ASP.NET Core development certificate for the current Windows user:

```powershell
dotnet dev-certs https --trust
```

Open the Blazor app at `https://localhost:7028`. The browser calls the Minimal API at `https://localhost:7130`; this URL is configured in the Blazor project's `wwwroot\client-settings.json`. Keep the API's configured CORS origins aligned with the browser origin if you change the ports.

<div class="lecture-pager">
  <a href="SnomedCSharp-Architecture.html">&larr; Architecture</a>
  <a href="SnomedCSharp-MinimalApi.html">Minimal API &rarr;</a>
</div>
