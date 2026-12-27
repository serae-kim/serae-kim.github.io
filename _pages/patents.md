---
layout: page
permalink: /patents/
title: patents
description: Patents and software copyright registrations.
nav: true
nav_order: 3
---

{% include site-colors.liquid %}

<!-- This list is read from _data/cv.yml, so updating cv.yml updates this page too. -->

{% for section in site.data.cv.cv.sections %}
{% if section[0] contains "Patent" or section[0] contains "Software" %}

## {{ section[0] }}

{% for entry in section[1] -%}
- {{ entry.bullet }}
{% endfor %}

{% endif %}
{% endfor %}
