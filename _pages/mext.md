---
layout: page
title: MEXT
permalink: /mext/
nav: true
nav_order: 2
---

The Japanese Government (MEXT) Scholarship is offered by Japan's Ministry of Education, Culture, Sports, Science and Technology to international students who wish to study at Japanese universities. It is one of the most generous scholarships for study in Japan, providing full tuition, monthly stipends, and round-trip travel expenses. Applicants for the undergraduate program take written exams, including math. **Math A** is for humanities and social science applicants, and **Math B** for science and engineering applicants.

Below are past math exams, along with my handwritten solutions. For current application details, see [Study in Japan](https://www.studyinjapan.go.jp/en/) or contact the Japanese embassy in your country.

[MEXT Math Cheat Sheet](/assets/mext/mext-cheat-sheet.pdf)

{% assign years = "2025 2024 2023 2020 2019 2018 2017 2016 2015 2014 2013 2012 2010 2009 2008 2007" | split: " " %}
{% assign a_solutions = "2025 2024 2020 2019 2018 2017 2016 2015 2014 2008 2007" | split: " " %}
{% assign b_solutions = "2025 2024 2023 2020 2019 2018 2017 2016 2015 2014 2013 2012 2010 2009 2008 2007" | split: " " %}

| Year | Math A | Math B |
|---|---|---|
{% for y in years -%}
| {{ y -}}
| [exam](/assets/mext/mext-math-a-{{ y }}.pdf){% if a_solutions contains y %}, [solutions](/assets/mext/sol-mext-math-a-{{ y }}.pdf){% endif -%}
| [exam](/assets/mext/mext-math-b-{{ y }}.pdf){% if b_solutions contains y %}, [solutions](/assets/mext/sol-mext-math-b-{{ y }}.pdf){% endif -%}
|
{% endfor -%}
{: .mext-table}

<!--
**Tutoring**

If you would like help preparing for the MEXT math exams, I offer 1-on-1 lessons through [Preply](https://preply.in/KOHEI6EN830770102?ts=17954903).
-->
