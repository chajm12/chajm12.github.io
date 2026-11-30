---
layout: about
title: about
permalink: /
subtitle: ELION LAB · Konkuk University

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items

latest_posts:
  enabled: true
  scrollable: false # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

건국대학교 ELION LAB에서 **언어 에이전트**를 공부하고 있습니다.
에이전트가 가진 기술(Skill)이 어떤 형태로 표현되는지, 그리고 그 기술을 고르는 언어가 실제 행동과 어디서 어긋나는지에 관심이 있습니다.

이 블로그는 논문을 읽고, 코드를 직접 돌리고, 실패한 지점을 기록하는 공부 노트입니다.

## Study Log

{% assign all_series_posts = site.posts | where_exp: "p", "p.series" %}
시리즈 {{ site.data.series | size }}개, 글 {{ all_series_posts | size }}편입니다. 시리즈 안에서는 번호 순서대로 읽으면 이어집니다.

<div class="series-cards">
{% for entry in site.data.series %}
  {% assign key = entry[0] %}
  {% assign info = entry[1] %}
  {% assign posts = site.posts | where: "series", key | sort: "series_order" %}
  <section class="series-card">
    <p class="series-card-label">{{ info.label }} · {{ info.kind }} · {{ posts | size }} posts</p>
    <h3 class="series-card-title"><a href="{{ posts.first.url | relative_url }}">{{ info.title }}</a></h3>
    <p class="series-card-desc">{{ info.desc }}</p>
    <ol class="series-card-list">
      {% for p in posts %}
        <li><a href="{{ p.url | relative_url }}">{{ p.series_title | default: p.title }}</a></li>
      {% endfor %}
    </ol>
  </section>
{% endfor %}
</div>

## Current Focus

| Topic                           | So far                                                                                     | Next                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------ |
| Skill representations           | 자연어 메모(Reflexion), 실행 코드(Voyager), 신경망 가중치(VPT · STEVE-1)를 비교            | —                                                |
| Language–action mismatch        | ALFWorld에서 지시문의 동사 하나로 성공률 45% → 80%                                         | 다른 환경에서도 같은 틀로 보기                   |
| STEVE-1 instruction experiments | 지시문 20개 × 10판. "get dirt" 12.2개 대 "obtain dirt" 1.1개, 단어 순서를 섞어도 같은 행동 | 영상으로 실제 행동 확인, 문장이 바뀌는 벡터 재기 |
