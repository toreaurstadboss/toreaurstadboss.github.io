---
layout: default
title: SNOMED CT with C# - Minimal API
---

<div class="lecture-menu">
  <a href="SnomedCSharp-Overview.html">1. Overview</a>
  <a href="SnomedCSharp-Architecture.html">2. Architecture</a>
  <a href="SnomedCSharp-Setup.html">3. Run the Demo</a>
  <a href="SnomedCSharp-MinimalApi.html" aria-current="page">4. Minimal API</a>
  <a href="SnomedCSharp-Blazor.html">5. Blazor Browser</a>
</div>

# Minimal API

The Minimal API uses a generated Snowstorm C# client instead of duplicating Snowstorm HTTP calls. Endpoint mappings add focused operations such as concept search and concept lookup.

One representative method calls the generated Snowstorm client and maps the result:

```csharp
internal static async Task<IReadOnlyList<ConceptResponse>> SearchConceptsAsync(
    ISnowstormClient client,
    string branch,
    string term,
    CancellationToken cancellationToken)
{
    var result = await client.FindConceptsAsync(
        branch,
        term: term,
        activeFilter: true,
        limit: 100,
        accept_Language: "en",
        cancellationToken);

    return result.Items
        .Select(item => new ConceptResponse(item.Pt.Term, item.ConceptId))
        .OrderBy(concept => concept.Name)
        .ToArray();
}
```

`GET https://localhost:7130/api/concepts?term=diabetes` returns names and IDs such as `Diabetes mellitus` / `73211009`.

Keep generated files generated. Put reusable endpoint behavior in endpoint utilities and keep concept-specific behavior in the endpoint mapping.

The demo repository contains the generated upstream client, API project, generated API client and integration tests:

- [Demo repository](https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp)
- [API project](https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp/tree/main/Client/Snowstorm.Snomed.Csharp.MinimalApi)
- [Generated API client](https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp/tree/main/Client/Snowstorm.Snomed.Csharp.ApiClient)

<div class="lecture-pager">
  <a href="SnomedCSharp-Setup.html">&larr; Run the Demo</a>
  <a href="SnomedCSharp-Blazor.html">Blazor Browser &rarr;</a>
</div>
