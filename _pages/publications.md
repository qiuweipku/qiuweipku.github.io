---
layout: page
permalink: /publications/
title: Publications
description: # publications by categories in reversed chronological order.
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->
<p><sup>*</sup> Co-first author · <sup>†</sup> Co-corresponding author</p>

<div class="publications">

<h2 class="bibliography" id="preprints">Preprints</h2>

{% bibliography -f {{ site.scholar.bibliography }} --group_by none --query @*[abbr=arXiv] %}

{% bibliography -f {{ site.scholar.bibliography }} --query @*[abbr!=arXiv] %}

</div>
