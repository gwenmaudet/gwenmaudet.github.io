---
layout: default
title: Work with me
permalink: /work-with-me/
description: "Contact, Master's theses, collaborations and open PhD and postdoctoral positions with Gwen Maudet (University of Luxembourg)."
---
{%- assign p = site.data.profile -%}
<section class="page-section work-with-me">
<h1>Work with me</h1>

{% capture intro %}
I work on **mathematical optimization and machine learning**: learning for exact MILP
solvers, metaheuristics, stochastic optimization, and their industrial applications.
I am open to:

- **Master's theses and internships** on these topics. Send me a short email with your CV and the subjects that interest you.
- **Research collaborations** with academic teams and companies: joint projects, visits,
  co-supervision and grant proposals.
- **PhD and postdoctoral positions**, when funding is available (see below).
{% endcapture %}
{{ intro | markdownify }}

<h2 id="themes">Research themes</h2>
<p class="theme-intro">A few examples of what I work on. These topics are illustrations, not a limit: other ideas in optimization and machine learning are welcome.</p>
<div class="theme-grid">
{%- for th in site.data.research_themes %}
  <article class="theme-card{% if th.wide %} theme-wide{% endif %}">
    {% if th.image %}<a href="{{ th.image | relative_url }}"><img src="{{ th.image | relative_url }}" alt="{{ th.alt | default: th.title }}" loading="lazy"></a>{% if th.caption %}<p class="theme-caption">{{ th.caption }}</p>{% endif %}{% endif %}
    <h3>{{ th.title }}</h3>
    <p>{{ th.text }}</p>
    {% if th.keywords %}<div class="teaching-keywords">{% for k in th.keywords %}<span>{{ k }}</span>{% endfor %}</div>{% endif %}
  </article>
{%- endfor %}
</div>

<h2 id="open-positions">Open positions</h2>
{%- assign open_jobs = site.data.jobs | where: "status", "open" %}
{% if open_jobs.size == 0 %}
<p>There are no open positions at the moment, but spontaneous applications are welcome.</p>
{% else %}
<div class="job-list">
{%- for job in open_jobs %}
  <article class="job-card" id="{{ job.id }}">
    <div class="job-type">{{ job.type }}{% if job.project %} · {{ job.project }}{% endif %}</div>
    <h3>{{ job.title }}</h3>
    <p>{{ job.summary }}</p>
    <dl class="job-facts">
      {% if job.location %}<dt>Location</dt><dd>{{ job.location }}</dd>{% endif %}
      {% if job.start %}<dt>Start</dt><dd>{{ job.start }}</dd>{% endif %}
      {% if job.duration %}<dt>Duration</dt><dd>{{ job.duration }}</dd>{% endif %}
      {% if job.salary %}<dt>Salary</dt><dd>{{ job.salary }}</dd>{% endif %}
      {% if job.deadline %}<dt>Apply by</dt><dd>{{ job.deadline }}</dd>{% endif %}
    </dl>
    {{ job.description | markdownify }}
  </article>
{%- endfor %}
</div>
{% endif %}

<h2 id="contact">Contact</h2>
<p>
  Email: <a href="mailto:{{ p.email }}">{{ p.email }}</a><br>
  {% for a in p.affiliations %}<a href="{{ a.url }}">{{ a.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}<br>
  <a href="{{ p.linkedin }}">LinkedIn</a> · <a href="{{ p.orcid }}">ORCID</a>
</p>
</section>
