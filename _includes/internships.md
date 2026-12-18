<section class="section" id="experience" markdown="0">
<div class="section-head">
<h2>Internship</h2>
</div>
<div class="intern-list">
{% for item in site.data.internships.main %}
<div class="intern-card">
<div class="intern-logo-box">
<img src="{{ item.logo }}" alt="{{ item.org }}" class="{{ item.logo_class }}">
</div>
<div class="intern-body">
<div class="intern-top">
<div class="intern-org-group">
<span class="intern-org">{{ item.org }}</span>
<span class="intern-role-tag">{{ item.role }}</span>
</div>
<span class="intern-date">{{ item.date }}</span>
</div>
<div class="intern-meta">
<span>{{ item.group }}</span>
<span class="meta-dot">&middot;</span>
<span>{{ item.mentor }}</span>
</div>
</div>
</div>
{% endfor %}
</div>
</section>
