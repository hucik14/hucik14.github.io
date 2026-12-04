---
---
<div class="justify_align">
{{ "Welcome to a small collection of various mechanisms I’ve made. Hopefully you will share the passion for kinematics with me and appreciate the beautiful geometry behind the presented mechanisms. My name is Daniel, currently a postdoc at the Ulsan National Institute of Science and Technology (UNIST), Korea." | markdownify }}
<!-- Robotics Laboratory, Seoul National University, Korea. If you want to reach out, find my email on our [lab's website](https://sites.google.com/robotics.snu.ac.kr/fcp/people/researchers) -->

</div>

<div class="center_align">
{{ "Visit also my [GitHub](https://github.com/hucik14) · [Google Scholar](https://scholar.google.com/citations?user=5sNQdNMAAAAJ) · [Printables](https://www.printables.com/@hucik14_497869) profiles." | markdownify }}
</div>
---
 
<p class="toc">
Jump to a project: 
{% for p in site.data.projects %}
  {% assign pid = p.id | default: p.title | slugify %}
  <a href="#{{ pid }}">{{ p.title }}</a>{% unless forloop.last %}  |  {% endunless %}
{% endfor %}
</p>

---

{% for p in site.data.projects %}
  {% include project.html p=p %}
  {% unless forloop.last %}<hr>{% endunless %}
{% endfor %}

---

## Other projects and useful links

- [Rational Linkages](https://github.com/hucik14/rational-linkages) · Python package that I developed for CAD synthesis and prototyping of single-loop rational linkages.

- [PyRigi](https://github.com/PyRigi/PyRigi) · Python package for the rigidity and flexibility of bar-and-joint framework; I did minor contributions ([#124](https://github.com/PyRigi/PyRigi/pull/124), [#156](https://github.com/PyRigi/PyRigi/pull/156)) there for generation of STL models of the framework bars.

- [DOI to Bibtex Apple Shortcut](https://github.com/hucik14/doi2bibtex-mac-shortcuts) · Fast bibtex generation on macOS.

---

## License

Site code: Apache 2.0 (see [LICENCE](https://github.com/hucik14/hucik14.github.io/blob/main/LICENSE))  
Content (text/images/gifs): CC BY-NC 4.0 (see [LICENCE-CONTENT](https://github.com/hucik14/hucik14.github.io/blob/main/LICENSE-CONTENT))
