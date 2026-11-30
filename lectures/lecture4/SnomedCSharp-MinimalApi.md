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

The Minimal API exposes these concept operations:

- `GET /api/concepts?term=diabetes` searches active concepts.
- `GET /api/concepts/{conceptId}` looks up one concept by identifier.
- `GET /api/concepts/{conceptId}/descriptions` returns descriptions, including synonyms.
- `GET /api/concepts/{conceptId}/parents`, `/ancestors` and `/descendants` return hierarchy data.

The routes delegate common query validation to `IEndpointUtil`. This method returns a typed `400 Bad Request` when the query is empty, otherwise it awaits the supplied search and returns `200 OK`:

```csharp
public async Task<Results<Ok<IReadOnlyList<T>>, BadRequest<string>>> GetListAsync<T>(
    string? term,
    Func<string, CancellationToken, Task<IReadOnlyList<T>>> searchAsync,
    CancellationToken cancellationToken)
{
    ArgumentNullException.ThrowIfNull(searchAsync);

    if (string.IsNullOrWhiteSpace(term))
    {
        return TypedResults.BadRequest(
            "A search term must be provided in the 'term' query parameter.");
    }

    var results = await searchAsync(term, cancellationToken);
    return TypedResults.Ok(results);
}
```

`GET https://localhost:7130/api/concepts?term=diabetes` returns concept names and identifiers, for example `Diabetes mellitus` / `73211009`.

`ConceptEndpointsImplementation` calls the generated `ISnowstormClient` methods and maps results to API response records. Some concept results arrive as `JsonElement`, so the implementation deserializes them to `ConceptMini` before mapping. Treat `Snowstormclient.cs` as generated code; add endpoint behavior to the mappings, not to the generated client.

The Blazor project uses a separate generated client for this Minimal API. That client is generated from the API's OpenAPI document; it does not call Snowstorm directly.

The demo repository contains the generated upstream client, API project, generated API client and integration tests:

- [Demo repository](https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp)
- [API project](https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp/tree/main/Client/Snowstorm.Snomed.Csharp.MinimalApi)
- [Generated API client](https://github.com/toreaurstadboss/Snowstorm.Snowmed.CSharp/tree/main/Client/Snowstorm.Snomed.Csharp.ApiClient)

<div class="lecture-pager">
  <a href="SnomedCSharp-Setup.html">&larr; Run the Demo</a>
  <a href="SnomedCSharp-Blazor.html">Blazor Browser &rarr;</a>
</div>
