---
subject: 11ty
---
# Hello {{ subject }}

Let's test 11ty

## Posts

{%- for post in collections.posts %}
- [{{ post.data.title }}]({{ post.url }})
{% endfor %}
