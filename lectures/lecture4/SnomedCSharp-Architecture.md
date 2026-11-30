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

<script>
(function() {
  var script = document.createElement('script');
  script.src = '/assets/js/mermaid.min.js';
  script.onload = function() {
    mermaid.initialize({ startOnLoad: false, securityLevel: 'loose' });
    mermaid.run();
  };
  document.head.appendChild(script);
})();
</script>

# Architecture

| Component | Port | Responsibility |
|---|---:|---|
| Snowstorm | `8080` | Terminology API backed by Elasticsearch |
| Minimal API | `7130` (HTTPS) | Browser-facing API and generated Snowstorm client |
| Blazor app | `7028` (HTTPS) | Search and concept navigation |
| Elasticsearch | `9200` | Terminology index used by Snowstorm |

The browser calls the Minimal API; the Minimal API calls Snowstorm. It never calls Snowstorm directly from the browser. The Blazor app uses a generated client for the Minimal API, while the API uses `ISnowstormClient` to call Snowstorm.

<div class="mermaid" markdown="0" role="img" aria-label="Blazor calls the Minimal API through its generated API client. The Minimal API calls Snowstorm through its generated Snowstorm client. Snowstorm reads and writes terminology in Elasticsearch.">
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Roboto, sans-serif', 'fontSize': '22px', 'primaryTextColor': '#0f172a', 'lineColor': '#475569'}, 'flowchart': {'curve': 'basis', 'nodeSpacing': 30, 'rankSpacing': 40, 'padding': 28}}}%%
flowchart LR
    UI["Blazor UI"] --> ApiClient["Generated API client"]
    ApiClient <-->|HTTPS| Api["Minimal API<br/>Concept endpoints"]
    Api --> SnowstormClient["NSwag Snowstorm client"]
    SnowstormClient <-->|HTTP| Snowstorm["Snowstorm REST API"]
    Snowstorm --> Elasticsearch["Elasticsearch"]

    classDef browserStyle rx:20,ry:20,fill:#e0f2fe,stroke:#0284c7,stroke-width:3px,color:#0f172a
    classDef apiStyle rx:20,ry:20,fill:#ede9fe,stroke:#7c3aed,stroke-width:3px,color:#0f172a
    classDef serverStyle rx:20,ry:20,fill:#dcfce7,stroke:#16a34a,stroke-width:3px,color:#0f172a
    class UI,ApiClient browserStyle
    class Api,SnowstormClient apiStyle
    class Snowstorm,Elasticsearch serverStyle
</div>

NSwag Studio generates the Snowstorm client from Snowstorm's OpenAPI document. The API maps those results into smaller responses for the browser. CORS is enforced at the Minimal API; its development configuration allows `http://localhost:5263` and `https://localhost:7028`.

The local Docker Compose setup disables Elasticsearch security. Keep this stack on a trusted development machine and do not expose it to untrusted networks.

<div class="lecture-pager">
  <a href="SnomedCSharp-Overview.html">&larr; Overview</a>
  <a href="SnomedCSharp-Setup.html">Run the Demo &rarr;</a>
</div>
