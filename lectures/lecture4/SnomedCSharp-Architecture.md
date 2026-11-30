---
layout: default
title: SNOMED CT with C# - Architecture
---

<div class="lecture-menu">
  <a href="SnomedCSharp-Overview.html">1. Overview</a>
  <a href="SnomedCSharp-Architecture.html" aria-current="page">2. Architecture</a>
  <a href="SnomedCSharp-Setup.html">3. Run the Demo</a>
  <a href="SnomedCSharp-MinimalApi.html">4. Minimal API</a>
  <a href="SnomedCSharp-Blazor.html">5. Blazor Browser</a>
</div>

# Architecture

| Component | Port | Responsibility |
|---|---:|---|
| Snowstorm | `8080` | Terminology API backed by Elasticsearch |
| Minimal API | `7130` | Browser-facing API and generated Snowstorm client |
| Blazor app | `7139` | Search and concept navigation |

The browser calls the Minimal API; the Minimal API calls Snowstorm. It never calls Snowstorm directly from browser JavaScript.

```text
Blazor (7139)
    |
    | HTTPS
    v
Minimal API (7130)
    |
    | HTTP
    v
Snowstorm (8080)
    |
    v
Elasticsearch
```

This separation keeps the browser independent of Snowstorm settings and gives the C# API a single place to shape and validate responses.

<div class="lecture-pager">
  <a href="SnomedCSharp-Overview.html">&larr; Overview</a>
  <a href="SnomedCSharp-Setup.html">Run the Demo &rarr;</a>
</div>
