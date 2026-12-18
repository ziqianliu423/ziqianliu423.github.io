<section class="section" id="research" markdown="0">
<div class="section-head">
<h2>Research Directions</h2>
</div>
<div class="dir-grid">
{% for dir in site.data.research_directions.main %}
<div class="dir-panel">
<div class="dir-head-row">
<span class="dir-num">{{ dir.index }}</span>
<h3 class="dir-title">{{ dir.title }}</h3>
</div>
{% if dir.description %}
<p class="dir-desc">{{ dir.description }}</p>
{% endif %}
<div class="dir-chips">
{% for work in dir.works %}{% if work.url and work.url != "" %}<a class="b-chip" href="{{ work.url }}" target="_blank" rel="noopener">{{ work.name }}{% if work.venue and work.venue != "" %}@{{ work.venue }}{% endif %} <span class="arr">&nearr;</span></a>{% else %}<span class="b-chip b-chip-muted">{{ work.name }}{% if work.venue and work.venue != "" %}@{{ work.venue }}{% endif %}</span>{% endif %}{% endfor %}
</div>
</div>
{% endfor %}
</div>
</section>
