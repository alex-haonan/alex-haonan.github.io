---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I work on Alibaba’s AI Inference Platform, where I focus on improving the
reliability and performance of inference engines and caches for large language
models.

At Shanghai Jiao Tong University, my doctoral advisor is
[Guangtao Xue][guangtao-xue], and my co-advisor is [Erci Xu][erci-xu] of the
[OASIS Lab][oasis-lab].

## News

- I joined Alibaba’s AI Inference Platform team.
- **July 2026** · [StriaTrace]({{ '/publication/2026-osdi' | relative_url }}) appeared at OSDI 2026.
- **April 2026** · [Omar]({{ '/publication/2026-eurosys' | relative_url }}) appeared at EuroSys 2026.
- **February 2026** · [ThinkAhead]({{ '/publication/2026-fast' | relative_url }}) appeared at FAST 2026.

## Publications

{% assign publications = site.publications | sort: 'date' | reverse %}
{% for publication in publications %}
- **{{ publication.venue }} {{ publication.date | date: '%Y' }}** ·
  [{{ publication.title }}]({{ publication.url | relative_url }})<br>
  {{ publication.excerpt | strip_html | strip | replace: 'Haonan Wu', '**Haonan Wu**' }}
{% endfor %}

[guangtao-xue]: https://www.cs.sjtu.edu.cn/en/jiaoshiml/xueguangtao.html
[erci-xu]: https://giorgioercixu.github.io/
[oasis-lab]: https://oasis-sjtu.github.io/
