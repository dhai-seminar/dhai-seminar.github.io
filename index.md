---
layout: page
title: "The DHAI Seminar"
description: "When Digital Humanities Meet Artificial Intelligence"
header-img: "img/ens-snow.jpg"
---

Welcome to the Digital Humanities / Artificial Intelligence Seminar!


Goal
============================

Fostered by the creation of new algorithms, computation power and the development of deep learning techniques, Artificial Intelligence needs constantly to confront new issues and data sets in order to deepen its methodologies and increase its range of scientific applications.
Digital humanities, developing digital science methodologies in the study of humanities and using the critical approaches of humanities in the analysis of the contemporary "digital revolutions", are constantly in search of new tools to explore more and more complex and diversified data sets.

The coupling AI/DH is globally emerging as one key interface for both domains and will probably prove to be a deep transformative trend in tomorrow intellectual world.

The ambition of this seminar is to be one of the places where this coupling is shaped, fostered and analyzed. It intends to offer a forum where both communities, understood in a very inclusive way, exchange around emerging issues, ongoing projects, and past experiences in order to build a common language, a shared space, and to encourage innovative cooperation on the long run.

Venue
===========================

The seminar takes place on every second Tuesday each month from 10am-12pm usually at the <a href="https://www.bnf.fr/">Bibliothèque nationale de France (BnF)</a>, Site François-Mitterrand - Salle 70. Attendance is free, and no registration is required.

Accès : Entrée Est, face à la rue Emile Durkheim 75013 Paris.

Some thematic sessions may be held elsewhere. Make sure to check the venue in the list of seminars.

Seminars (2026-27)
===========================
<p>
  The upcoming seminar session is <span class="seminar-highlight">highlighted.</span>
</p>

{% for oneitem in site.data.next %}
<p{% if oneitem.highlight %} class="seminar-highlight"{% endif %}>
  <b>Date:</b> {{ oneitem.date }}, {{ oneitem.time }}<br/> 
  <b>Venue:</b> {{ oneitem.room }}<br/> 
  <b>Speaker:</b> <a href="{{ oneitem.url }}">{{ oneitem.speaker }}</a>  ({{ oneitem.affiliation }})<br/>
  <b>Title:</b> <i>{{ oneitem.title }}</i><br/>
  <b>Abstract:</b> {{ oneitem.abstract }}<br/>
  </p>
{% endfor %}


Past seminars
===========================

You can access [here the list of past seminars](../past/).


Mailing list
===========================

You can [subscribe to the mailing list from here](https://listes.services.cnrs.fr/wws/subscribe/dhai-seminaire?previous_action=info), in order to receive the announcements of the seminars.


Scientific Committee
============================

- [Mathieu Aubry](https://mathieuaubry.github.io/)
- [Marie Carlin](https://www.inha.fr/annuaire/non-classe/marie-carlin/)
- [Chahan Vidal-Gorène](https://www.chartes.psl.eu/annuaire/chahan-vidal-gorene)
- Matthieu Husson
- [Olivier Morin](https://sites.google.com/site/sitedoliviermorin/)
- [Thierry Poibeau](https://www.lattice.cnrs.fr/membres/direction/thierry-poibeau/)
- [Stefan Zieme](https://szieme.github.io)

Previous Committee Members
---------------------------

- [Segolene Albouy](https://github.com/Segolene-Albouy)
- [Jean-Baptiste Camps](http://www.chartes.psl.eu/fr/jean-baptiste-camps)
- [Gabriel Peyré](http://www.gpeyre.com)
- [Léa Saint-Raymond](https://u-paris10.academia.edu/LéaSaintRaymond)
- [Scott Trigg](https://www.prairie-psai.fr/research-and-innovation/community/trigg-scott/)

Supported by
===========================

<p align="center">

<a href="https://www.psl.eu/">
<img width="400" src="img/psl-logo.png"/></a>

<br/><br/>

<a href="http://www.enpc.fr/"><img height="90" src="img/enpc-logo.svg"/></a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://prairie-institute.fr">
<img height="60" src="img/logo-prairie.png"/></a><br/>

<a href="https://ellis-paris.github.io/">
<img src="img/EllisUnit-small.png" width="400"/>
</a>

</p>