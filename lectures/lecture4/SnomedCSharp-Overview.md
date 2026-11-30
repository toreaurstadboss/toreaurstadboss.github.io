---
layout: default
title: SNOMED CT with C# - Overview
---

<div class="lecture-menu">
  <a href="SnomedCSharp-Overview.html" aria-current="page">1. Overview</a>
  <a href="SnomedCSharp-Architecture.html">2. Architecture</a>
  <a href="SnomedCSharp-Setup.html">3. Run the Demo</a>
  <a href="SnomedCSharp-MinimalApi.html">4. Minimal API</a>
  <a href="SnomedCSharp-Blazor.html">5. Blazor Browser</a>
</div>

# Overview - Introduction about Snomed CT standard

CT = Clinical Terms.

One important note about <b>Polyhierarhcy</b> concerning <i>Snomed CT codes</i>. 

## Polyhierarhcy
 A SNOMED CT concept can have multiple direct parents, giving it multiple paths to its ancestors. Its `IS-A` relationships are not a single-parent tree.

##  Example Diabetes mellitus type 2
We see that Diabetes mellitus type 2 is a Clinical Finding, it is a Disease, it is a Disorder by body site and it is a Disorder of metabolism and so on. The Snomed Clinical Terms (CT) is an international standard covering medical terms in a polyhierarchical structure. 

### Usage of Snomed CT terminology in EPJ worldwide

The SNOMED CT terminology is used in electronic health records (EHRs) and other healthcare applications to ensure consistent and accurate representation of clinical information.

 ![Sample poly hierarchy example - Diabetes melltius type 2](overviewpolyhierarchy.png)

This lecture follows the demo in the [original notes](https://toreaurstad.blogspot.com/2026/11/snowstorm-snomed-c-minimalapi-and.html). It builds a browser experience on top of the local Snowstorm server:

- Snowstorm exposes SNOMED CT concepts, descriptions, synonyms and relationships.
- A .NET Minimal API validates requests and maps generated-client results into small response records.
- An NSwag-generated Snowstorm client keeps the server's HTTP operations out of endpoint code.
- A second generated client lets the Blazor app call the Minimal API.
- Blazor displays search results, concept descriptions, ancestors, parents and descendants.

The demo queries the local `MAIN` branch. Search for `diabetes mellitus`, select a concept, then inspect its descriptions and hierarchy.

<div class="lecture-pager">
  <a href="SnomedCSharp.html">&larr; Lecture menu</a>
  <a href="SnomedCSharp-Architecture.html">Architecture &rarr;</a>
</div>
