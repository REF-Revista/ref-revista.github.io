---
layout: default
title: Contribuições
permalink: /contribuicoes/
---
# Contribuições

*O que podemos aprender e que alternativas merecem consideração?*

Esta secção apresenta contributos intelectuais independentes, interpretações fundamentadas, propostas e alternativas de política económica e financeira.

As contribuições deverão decorrer da análise dos factos e da evidência disponível, considerar explicações alternativas e explicitar pressupostos, limitações, custos e benefícios. As propostas dos autores serão distinguidas dos resultados empíricos.

{% for post in site.posts %}{% if post.pilar == 'contribuicoes' %}
### [{{ post.title }}]({{ post.url | relative_url }})
{{ post.excerpt }}
{% endif %}{% endfor %}

Secção em preparação.

[Eventos]({{ '/eventos/' | relative_url }}) · [Análise económica]({{ '/analise/' | relative_url }})
