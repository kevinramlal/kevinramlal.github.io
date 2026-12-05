---
description: "Kevin Ramlal writes about rates, macro and market microstructure, and builds open-source tools for working with rates and macro data."
---

<p class="eyebrow">Hello</p>

# I'm Kevin.

<p class="lede">I trade rates and macro, and in my spare time I build tools for working with rates and macro data. This is where I write about that work.</p>

[More about me](about.html)

{% if site.posts.size > 0 %}
<h2 class="section-label">Writing</h2>

<ul class="cards">
{% for post in site.posts %}
  <li>
    <a class="card" href="{{ post.url | relative_url }}">
      <span class="card-meta">{{ post.date | date: "%-d %B %Y" }}</span>
      <span class="card-title">{{ post.title }} {% include icon.html name="arrow" %}</span>
      {% if post.description %}<span class="card-text">{{ post.description }}</span>{% endif %}
    </a>
  </li>
{% endfor %}
</ul>
{% endif %}

<h2 class="section-label">Archive</h2>

<ul class="cards">
  <li>
    <a class="card" href="{{ "/archive/" | relative_url }}">
      <span class="card-meta">2020</span>
      <span class="card-title">Earlier projects {% include icon.html name="arrow" %}</span>
      <span class="card-text">A market-making and microstructure article series, and Q-Book, a limit order book simulator.</span>
    </a>
  </li>
</ul>
