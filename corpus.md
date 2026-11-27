---
title: Corpus
---

[Essay](./) · [Corpus](corpus.html)

# Corpus

> Describe your corpus in two or three sentences. The table below is built automatically from the file `_data/corpus.csv`: edit that file, not this page.

{% assign txts = site.static_files | where_exp: "f", "f.path contains '/corpus/'" | where: "extname", ".txt" %}
{% assign records = site.static_files | where_exp: "f", "f.path contains '/corpus/'" | where: "name", "records.csv" | first %}

## Open the corpus in Voyant

{% if txts.size > 0 %}
{% capture voyant_files %}{{ site.voyant }}/?{% for f in txts %}input={{ f.path | absolute_url | url_encode }}{% unless forloop.last %}&{% endunless %}{% endfor %}{% endcapture %}
- [Open the {{ txts.size }} text files in Voyant]({{ voyant_files }}): one document per file in the `corpus` folder.
{% endif %}
{% if records %}
{% capture voyant_records %}{{ site.voyant }}/?input={{ records.path | absolute_url | url_encode }}&inputFormat=CSV&tableDocuments=rows&tableTitle=2&tableContent=3{% endcapture %}
- [Open the records table in Voyant]({{ voyant_records }}): one document per row of `corpus/records.csv`.
{% endif %}

These links only work on the published site, not in a preview. Voyant reads the texts directly from this site each time, so the corpus stays here, with your project.

## Documents

{% comment %}
Every column of _data/corpus.csv is shown, in file order, with its header as the label
(underscores become spaces, first letter capitalised). Exceptions: filename and source_url
are used as links on title and source; columns whose name starts with _ are hidden.
{% endcomment %}
{% assign first_row = site.data.corpus | first %}
{% assign skip = "filename,source_url" | split: "," %}
<div style="overflow-x: auto;">
<table>
  <thead>
    <tr>{% for pair in first_row %}{% assign key = pair[0] %}{% assign k0 = key | slice: 0 %}{% unless skip contains key or k0 == "_" %}<th>{% if key == "objectid" %}ID{% else %}{% assign label = key | replace: "_", " " %}{{ label | slice: 0 | upcase }}{{ label | slice: 1, 200 }}{% endif %}</th>{% endunless %}{% endfor %}</tr>
  </thead>
  <tbody>
  {% for d in site.data.corpus %}
    <tr>{% for pair in d %}{% assign key = pair[0] %}{% assign v = pair[1] | strip %}{% assign k0 = key | slice: 0 %}{% assign v4 = v | slice: 0, 4 %}{% unless skip contains key or k0 == "_" %}<td>{% if key == "title" and d.filename and d.filename != "" %}<a href="corpus/{{ d.filename }}">{{ v }}</a>{% elsif key == "source" and d.source_url and d.source_url != "" %}<a href="{{ d.source_url }}">{{ v }}</a>{% elsif v4 == "http" %}<a href="{{ v }}">{{ v }}</a>{% else %}{{ v }}{% endif %}</td>{% endunless %}{% endfor %}</tr>
  {% endfor %}
  </tbody>
</table>
</div>
