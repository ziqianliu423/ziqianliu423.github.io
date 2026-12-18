<section class="section" id="papers" markdown="0">
<div class="section-head">
<h2>Selected Papers <span class="section-subnote">(* equal contribution)</span></h2>
<a class="view-all" href="{{ site.google_scholar }}" target="_blank" rel="noopener">View All on Google Scholar &rarr;</a>
</div>
<div class="paper-list">
{% for pub in site.data.publications.main %}
<div class="paper-row">
<div class="paper-venue-col">
<span class="v-tag {% if pub.is_top_conf %}v-conf{% endif %}">{{ pub.conference_short }}</span>
</div>
<div class="paper-main-col">
<div class="paper-t">
{% if pub.pdf and pub.pdf != "" %}
<a href="{{ pub.pdf }}" target="_blank" rel="noopener">{{ pub.title }}</a>
{% else %}
{{ pub.title }}
{% endif %}
</div>
<div class="paper-a">{{ pub.authors }}</div>
<div class="paper-c">
{{ pub.conference }}
{% if pub.code and pub.code != "" %}
<a class="code-link" href="{{ pub.code }}" target="_blank" rel="noopener">[Code]</a>
{% endif %}
</div>
</div>
</div>
{% endfor %}
</div>
</section>
