<section class="section" id="research" markdown="0">
<div class="section-head">
<h2>Research Directions</h2>
</div>
<div class="research-list">
{% for dir in site.data.research_directions.main %}
<div class="research-item">
<div class="research-header">
<span class="research-title">{{ dir.title }}</span>
<span class="research-sep">&mdash;</span>
<span class="research-works">
{% for work in dir.works %}{% if work.url and work.url != "" %}<a href="{{ work.url }}" target="_blank" rel="noopener">{{ work.name }}{% if work.venue and work.venue != "" %}@{{ work.venue }}{% endif %}</a>{% if work.status and work.status != "" %} <span class="work-status">({{ work.status }})</span>{% endif %}{% else %}<span class="work-plain">{{ work.name }}{% if work.venue and work.venue != "" %}@{{ work.venue }}{% endif %}</span>{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}
</span>
</div>
{% if dir.description %}
<p class="research-desc">{{ dir.description }}</p>
{% endif %}
</div>
{% endfor %}
</div>
</section>
