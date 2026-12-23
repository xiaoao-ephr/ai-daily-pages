---
layout: brief
title: 日报汇总
archive: true
---

{% assign issues = site.posts | where: "lang", "zh" | sort: "date" | reverse %}
{% assign latest = issues | first %}
{% if latest %}
<section class="archive-latest" aria-labelledby="latest-title">
  <h2 id="latest-title">最新一期</h2>
  <a class="issue-link" href="{{ latest.url | relative_url | escape }}">
    <time datetime="{{ latest.date | date: '%Y-%m-%d' }}">{{ latest.date | date: "%Y 年 %-m 月 %-d 日" }}</time>
    {% comment %}The brief renders one linked h3 per selected item. Keep the whole preview a single link to its issue.{% endcomment %}
    {% assign stories = latest.content | split: '<h3' %}
    {% for story in stories offset:1 limit:3 %}
      {% if story contains '</a>' %}
        {% assign headline = story | split: '</a>' | first | split: '>' | last | strip %}
        <span class="issue-headline">{{ headline | strip_html | escape_once }}</span>
      {% endif %}
    {% endfor %}
    <span class="issue-action">阅读本期 <span aria-hidden="true">→</span></span>
  </a>
</section>
{% else %}
<p>首期简报发布后会显示在这里。</p>
{% endif %}

{% if issues.size > 1 %}
<section aria-labelledby="earlier-title">
  <h2 id="earlier-title">往期简报</h2>
  {% for issue in issues offset:1 %}
    <a class="issue-row" href="{{ issue.url | relative_url | escape }}">
      <time datetime="{{ issue.date | date: '%Y-%m-%d' }}">{{ issue.date | date: "%Y.%m.%d" }}</time>
      <span aria-hidden="true">→</span>
    </a>
  {% endfor %}
</section>
{% endif %}

{% assign english = site.posts | where: "lang", "en" %}
{% if english.size > 0 %}
<details lang="en">
  <summary>English editions</summary>
  {% for issue in english %}
    <a class="issue-row" href="{{ issue.url | relative_url | escape }}">{{ issue.date | date: "%Y.%m.%d" }} <span aria-hidden="true">→</span></a>
  {% endfor %}
  <a href="{{ '/feed-en.xml' | relative_url }}">RSS</a>
</details>
{% endif %}

<nav class="archive-footer" aria-label="使用说明">
  <a href="{{ '/configuration.html' | relative_url }}">配置指南</a>
  <a href="{{ '/scrapers.html' | relative_url }}">资讯来源</a>
  <a href="{{ '/scoring.html' | relative_url }}">评分说明</a>
</nav>
