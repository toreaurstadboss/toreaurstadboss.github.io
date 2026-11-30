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

# Overview

This lecture builds a browser experience on top of the local Snowstorm server:

- Snowstorm exposes SNOMED CT concepts, descriptions and relationships.
- A .NET Minimal API validates browser requests and calls Snowstorm.
- An NSwag-generated C# client hides the Snowstorm HTTP details.
- A Blazor app provides search results and a concept hierarchy.

The demo uses the local `MAIN` branch and a diabetes search as a visible example.

<div class="lecture-pager">
  <a href="SnomedCSharp.html">&larr; Lecture menu</a>
  <a href="SnomedCSharp-Architecture.html">Architecture &rarr;</a>
</div>
