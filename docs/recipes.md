---
layout: default
title: Recipes
permalink: /recipes/
---

# Recipes

{% for recipe in site.recipes %}
- [{{ recipe.emoji }} {{ recipe.title }}]({{ recipe.url | relative_url }}) — {{ recipe.subtitle }} {% if recipe.made == true %}★ Made and liked{% else %}○ Not yet made{% endif %}
{% endfor %}
