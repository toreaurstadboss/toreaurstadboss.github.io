---
layout: default
title: SNOMED CT with C# - Blazor Browser
---

<div class="lecture-menu">
  <a href="SnomedCSharp-Overview.html">1. Overview</a>
  <a href="SnomedCSharp-Architecture.html">2. Architecture</a>
  <a href="SnomedCSharp-Setup.html">3. Run the Demo</a>
  <a href="SnomedCSharp-MinimalApi.html">4. Minimal API</a>
  <a href="SnomedCSharp-Blazor.html" aria-current="page">5. Blazor Browser</a>
</div>

# Blazor Browser

The ready-to-search page shows the same clean search flow on desktop and mobile.

![Blazor browser ready to search](../../assets/images/lecture4/01-ready.png)

Enter at least three characters. Searching for `diabetes mellitus` returns matching concept names and identifiers.

![Blazor browser showing diabetes search results](../../assets/images/lecture4/02-search-results.png)

Selecting a concept loads its descriptions.

![SNOMED CT descriptions for Diabetes mellitus](../../assets/images/lecture4/03-descriptions.png)

The details view identifies the preferred term and shows related descriptions.

![SNOMED CT concept details view](../../assets/images/lecture4/04-search-details.png)

The ancestor context then lets you explore parent and child concepts in the hierarchy.

![SNOMED CT ancestor concept tree](../../assets/images/lecture4/05-concept-tree.png)

The Blazor method of interest validates the search key, then chooses ID lookup or text search:

```csharp
private async Task SearchSnomed()
{
    var searchTerm = Model.SearchKey?.Trim();
    if (string.IsNullOrEmpty(searchTerm) || searchTerm.Length < 3)
        return;

    if (long.TryParse(searchTerm, out _))
    {
        var concept = await SnowstormApiClient.GetConceptByIdAsync(searchTerm);
        Model.SearchResults = [new() {
            ConceptId = concept.ConceptId,
            ConceptTerm = concept.Name
        }];
    }
    else
    {
        var concepts = await SnowstormApiClient.SearchConceptsAsync(searchTerm);
        Model.SearchResults = concepts
            .Select(concept => new HomeModel.HomeResponseModel
            {
                ConceptId = concept.ConceptId,
                ConceptTerm = concept.Name
            })
            .ToList();
    }
}
```

## Next steps

- Add pagination and a search timeout.
- Configure CORS for deployed browser origins.
- Cache repeated concept lookups.
- Add tests around API endpoint mappings and generated-client registration.

<div class="lecture-pager">
  <a href="SnomedCSharp-MinimalApi.html">&larr; Minimal API</a>
  <a href="SnomedCSharp.html">Back to lecture menu &rarr;</a>
</div>
