<section class="section" id="research" markdown="0">
<div class="section-head">
<h2>Research Directions</h2>
</div>
<div class="dir-list">
{% for dir in site.data.research_directions.main %}
<div class="dir-row">
<div class="dir-head-row">
<span class="dir-title">{{ dir.title }}</span>
<span class="dir-sep">&mdash;</span>
<span class="dir-chips">
{% for work in dir.works %}{% if work.url and work.url != "" %}<a class="b-chip" href="{{ work.url }}" target="_blank" rel="noopener">{{ work.name }}{% if work.venue and work.venue != "" %}@{{ work.venue }}{% endif %} <span class="arr">&nearr;</span></a>{% else %}<span class="b-chip b-chip-muted">{{ work.name }}{% if work.venue and work.venue != "" %}@{{ work.venue }}{% endif %}</span>{% endif %}{% endfor %}
</span>
</div>
{% if dir.description %}
<p class="dir-desc">{{ dir.description }}</p>
{% endif %}
</div>
{% endfor %}
</div>
</section>
