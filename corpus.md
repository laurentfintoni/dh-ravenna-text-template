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

<table>
  <thead>
    <tr><th>ID</th><th>Title</th><th>Creator</th><th>Date</th><th>Language</th><th>Source</th><th>Rights</th><th>Text origin</th></tr>
  </thead>
  <tbody>
  {% for d in site.data.corpus %}
    <tr>
      <td>{{ d.objectid }}</td>
      <td>{% if d.filename and d.filename != "" %}<a href="corpus/{{ d.filename }}">{{ d.title }}</a>{% else %}{{ d.title }}{% endif %}</td>
      <td>{{ d.creator }}</td>
      <td>{{ d.date }}</td>
      <td>{{ d.language }}</td>
      <td>{% if d.source_url and d.source_url != "" %}<a href="{{ d.source_url }}">{{ d.source }}</a>{% else %}{{ d.source }}{% endif %}</td>
      <td>{{ d.rights }}</td>
      <td>{{ d.text_origin }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
