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

Clone the demo and start its server:

```powershell
git clone https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp.git
Set-Location Snowstorm.Snowmed.CSharp\Server
docker compose up
```

Start the Minimal API and Blazor app in separate terminals:

```powershell
dotnet run --project Client\Snowstorm.Snomed.Csharp.MinimalApi --launch-profile https
```

```powershell
dotnet run --project Client\Snowstorm.Snomed.Csharp.DemoClient.Blazor --launch-profile https
```

Trust the local development certificate if .NET requests it:

```powershell
dotnet dev-certs https --trust
```

Open the Blazor app at `https://localhost:7139`. If the API runs elsewhere, update `client-settings.json` in the Blazor project.

<div class="lecture-pager">
  <a href="SnomedCSharp-Architecture.html">&larr; Architecture</a>
  <a href="SnomedCSharp-MinimalApi.html">Minimal API &rarr;</a>
</div>
