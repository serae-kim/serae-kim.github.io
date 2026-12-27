---
layout: page
permalink: /publications/
title: publications
description: Peer-reviewed publications in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<style>
  .publications ol.bibliography li .abbr abbr.badge { background-color: #f09e39 !important; color: #222 !important; }
</style>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
