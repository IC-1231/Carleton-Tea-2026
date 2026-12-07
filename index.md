---
title: "Carleton Tea"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

The Carleton University campus has 8 current locations that offer tea as a product of theirs. I set out to figure out exacltyu what these teas are, where they are from, and how they are prepared.

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

To collect all of this data, the only clear Data Collection Tool was [kobotoolbox.org](https://www.kobotoolbox.org/)
Prior to collecting my data however, I had used the [Carleton Dining Services](https://dining.carleton.ca/locations/) website to search through menus. Then, when arriving at the location, I used a simple table to document Product Name, Tea Category, and Production Location.

![Chart description]({{ '/<img width="3085" height="1368" alt="image" src="https://github.com/user-attachments/assets/badf85fa-4cdd-4954-8345-1a2b073b11fc" />' | relative_url}})

* **Source / target:** ...
* **Tool built:** ...
* **Collection rules / scope:** ...

</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

Describe the raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

Communicate your findings in this section. 

You might also wish to create a table summarizing your findings; the table below is generated automatically from `_data/findings_summary.csv` which you can modify as appropriate. If you don't want the table, delete its html from `index.md`:

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Count</th>
      <th>Key Observation</th>
    </tr>
  </thead>
  <tbody>
    {% for row in site.data.findings_summary %}
    <tr>
      <td>{{ row.category }}</td>
      <td>{{ row.count }}</td>
      <td>{{ row.observation }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>

<!-- To add a chart uploaded to assets/images/, uncomment and update the filename:
![Chart description]({{ '/assets/images/my-chart.png' | relative_url }})
-->

</section>

<!-- To add a 3d model on any of the .md pages, copy and paste this line (uncommented of course) where you want it:

{% include model-viewer.html
   file="your_model_file.glb"
   alt="3D scan of a human thoracic vertebra (T5 or T6)"
   caption="Figure 1: Interactive 3D mesh of human thoracic vertebra T5/T6 (drag to rotate, scroll to zoom)." %}

-->
