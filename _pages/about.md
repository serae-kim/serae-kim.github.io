---
layout: about
title: about
permalink: /
subtitle: >-
  <span class="name-icons"><a href="mailto:seraekim@snu.ac.kr" title="Email" aria-label="Email"><i class="fa-solid fa-envelope"></i></a><a href="https://scholar.google.com/citations?user=Aki_t3oAAAAJ" title="Google Scholar" aria-label="Google Scholar"><i class="ai ai-google-scholar"></i></a><a href="https://www.linkedin.com/in/serae-kim-a43601241" title="LinkedIn" aria-label="LinkedIn"><i class="fa-brands fa-linkedin"></i></a><a href="https://github.com/serae-kim" title="GitHub" aria-label="GitHub"><i class="fa-brands fa-github"></i></a></span><span class="name-sub">Ph.D. Candidate, <a href="https://en.snu.ac.kr">Seoul National University</a> · Cellular Networks and Networked Systems</span>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false

selected_papers: false # the Selected Publications list below replaces it
social: false # icons are shown next to the name instead

announcements:
  enabled: false

latest_posts:
  enabled: false
---

{% include site-colors.liquid %}

<style>
  .post-header { display: flex; flex-wrap: wrap; align-items: center; column-gap: 1rem; }
  .post-header .post-title { margin-bottom: 0; font-weight: 700; }
  .post-header .desc { display: contents; }
  .name-icons { display: inline-flex; gap: 0.7rem; font-size: 1.4rem; line-height: 1; }
  .name-icons a, .name-icons a:hover { text-decoration: none; }
  .name-sub { flex-basis: 100%; margin: 0.4rem 0 1rem; }
</style>

Hello! I'm a Ph.D. candidate in Electrical and Computer Engineering at Seoul National University, advised by Prof. Kyunghan Lee in the [Networked Computing Lab (NXC)](https://nxc.snu.ac.kr/home).

As applications, end devices, networks, and compute platforms become increasingly interconnected, the boundaries that once separated them can no longer be treated as fixed. I see cellular networks as part of the AI infrastructure that is emerging from this shift, and I envision systems that coordinate across these layers to meet changing needs, rather than optimizing each in isolation.

I work toward this vision in cellular RANs, where real-time requirements, standardized protocol stacks, and shared compute make such cross-boundary design both consequential and challenging. My research interests include **RAN cloudification**, **cellular systems**, and **AI infrastructure**.

I'm always glad to talk about these topics. The best way to reach me is by email at [seraekim@snu.ac.kr](mailto:seraekim@snu.ac.kr).

<div style="clear: both"></div>

{% include paper-groups.liquid only="selected" %}
