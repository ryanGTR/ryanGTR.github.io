---
layout: page
title: 系列
permalink: /series/
---

照主題分組，每組由舊到新排，從第 1 篇往下讀就是原本的順序。

{% assign groups = site.posts | group_by: "series" | sort: "name" -%}
{%- for g in groups -%}
{%- if g.name != "" %}
## {{ g.name }}（{{ g.items.size }} 篇）

{% assign items = g.items | reverse -%}
{%- for p in items %}
{{ forloop.index }}. [{{ p.title }}]({{ p.url | relative_url }})
{%- endfor %}
{% endif -%}
{%- endfor %}

## 單篇

{% for g in groups -%}
{%- if g.name == "" -%}
{%- for p in g.items %}
- [{{ p.title }}]({{ p.url | relative_url }})（{{ p.date | date: "%Y-%m-%d" }}）
{%- endfor -%}
{%- endif -%}
{%- endfor %}
