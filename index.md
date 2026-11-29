---
layout: default
---

<h2 class="section">記事一覧</h2>

{% for post in site.posts %}
<div class="card">
  <div class="when">{{ post.date | date: "%Y年%m月" }}</div>
  <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
</div>
{% endfor %}

<h2 class="section">これまでの旅</h2>

<div class="card">
  <div class="when">2026年10月〜11月</div>
  <h3>台北（台湾）<span class="badge">完了</span></h3>
  <ul>
    <li>記録は記事「<a href="{{ '/taipei/' | relative_url }}">台北旅行の記録</a>」にまとめました</li>
  </ul>
</div>

<h2 class="section">これからの旅</h2>

<div class="card">
  <div class="when">2027年2月</div>
  <h3>デリー（インド）<span class="badge plan">予定</span></h3>
  <ul>
    <li>初めてのインド。e-Visa の申請は到着の30日前から</li>
  </ul>
</div>

<div class="card">
  <div class="when">2027年5月</div>
  <h3>シェムリアップ（カンボジア）<span class="badge plan">予定</span></h3>
  <ul>
    <li>アンコール遺跡が目的。ハノイ乗継で向かう</li>
  </ul>
</div>

<div class="card">
  <div class="when">2027年7月</div>
  <h3>マニラ（フィリピン）<span class="badge plan">予定</span></h3>
  <ul>
    <li>宿はマカティ方面で検討中</li>
  </ul>
</div>
