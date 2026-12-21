---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
description: "Curriculum vitae of Kinan Abbas, postdoctoral researcher at ENS Lyon (CNRS)."
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<style>
  .cv-page {
    --cv-blue: #1f5f8b;
    --cv-teal: #15847b;
  }

  .cv-page h2 {
    color: var(--cv-blue);
    border-bottom: 2px solid var(--cv-teal);
    padding-bottom: 0.25rem;
  }

  .cv-page strong {
    color: var(--cv-teal);
  }

  .cv-page h3 {
    color: var(--cv-blue);
    margin-top: 1.2em;
  }

  .cv-page .cv-pubs li {
    font-size: 0.9em;
    margin-bottom: 0.5em;
  }
</style>

<div class="cv-page" markdown="1">

## Research Interests

Statistical signal and image processing, blind source separation, inverse problems, multifractal and multiscale analysis, multispectral imaging, and generative models (diffusion models, GANs) for textures and complex signals.

## Education

- **June 20, 2021 - September 3, 2024** - **Ph.D.**  
  Specialty: Information and Communication Science and Technology - Signal and Image Processing  
  [LISIC Lab](https://lisic-prod.univ-littoral.fr/){:target="_blank"}, [ULCO University](https://www.univ-littoral.fr/){:target="_blank"}, France  
  Supervisors: [Matthieu Puigt](https://www-lisic.univ-littoral.fr/~puigt/){:target="_blank"} and [Gilles Roussel](https://scholar.google.com/citations?user=gtdZ87MAAAAJ&hl=fr){:target="_blank"}  
  *Ph.D. defense on September 3, 2024.*

- **March 1, 2017 - June 16, 2020** - **Research Master's Degree in Informatics Engineering / Computer Networks and Systems**  
  [Latakia University](https://latakia-univ.edu.sy/fr){:target="_blank"} (formerly Tishreen University), Latakia, Syria

- **September 1, 2010 - August 1, 2015** - **Bachelor's Degree in Informatics Engineering / Systems and Networks**  
  [Latakia University](https://latakia-univ.edu.sy/fr){:target="_blank"} (formerly Tishreen University), Latakia, Syria

## Professional Experience After the Ph.D.

- **Since January 15, 2026** - **Postdoctoral Researcher**  
  [CNRS](https://www.cnrs.fr/){:target="_blank"}, [Physics Laboratory, ENS Lyon](https://www.ens-lyon.fr/PHYSIQUE/){:target="_blank"}, Lyon, France  
  Research conducted in collaboration with [Patrice Abry](https://perso.ens-lyon.fr/patrice.abry/){:target="_blank"} and [Stéphane Roux](https://perso.ens-lyon.fr/stephane.roux/){:target="_blank"}, focusing on multifractal analysis and multiresolution statistical analysis applied to spatial data (geographic rasters), as well as texture analysis and generative models for imaging.

- **July 15, 2024 - January 14, 2026** - **Research Engineer**  
  [Physics Laboratory, ENS Lyon](https://www.ens-lyon.fr/PHYSIQUE/){:target="_blank"}, Lyon, France  
  In collaboration with [Pulsalys](https://www.pulsalys.fr/){:target="_blank"} and [XMBauble](https://xmbauble.com/){:target="_blank"}. Research conducted with [Patrice Abry](https://perso.ens-lyon.fr/patrice.abry/){:target="_blank"} and [Stéphane Roux](https://perso.ens-lyon.fr/stephane.roux/){:target="_blank"}, focusing on statistical learning, texture analysis, and generative models for image analysis.

## Professional Experience Before the Ph.D.

These positions were part-time remote jobs carried out alongside my studies. They helped me build strong programming experience, which later supported my research projects.

- **June 25, 2016 - July 17, 2019** - **Software Developer**  
  Remote at **Maidscc**, Dubai, United Arab Emirates  
  ERP development with [Java Spring Boot](https://spring.io/projects/spring-boot){:target="_blank"}, [Salesforce](https://www.salesforce.com/){:target="_blank"} integration, and IT management.

## Awards

- **2022** - **Best Paper Award**, IEEE Workshop on Hyperspectral Imaging and Signal Processing: Evolution in Remote Sensing (WHISPERS 2022), Rome, Italy, for ["Filtering-Based Endmember Identification Method For Snapshot Spectral Images"](https://ieeexplore.ieee.org/document/9955128){:target="_blank"}.

## Publications

### Journal Articles and Preprints

<ul class="cv-pubs">{% for post in site.publications reversed %}{% if post.category == "Journal Articles" %}
  <li>{{ post.citation }}{% if post.paperurl %} <a href="{{ post.paperurl }}" target="_blank">[link]</a>{% endif %}</li>{% endif %}{% endfor %}
</ul>

### International Conferences with Proceedings

<ul class="cv-pubs">{% for post in site.publications reversed %}{% if post.category == "International Conferences with Proceedings" %}
  <li>{{ post.citation }}{% if post.award %} <span style="color: red; font-weight: bold;">{{ post.award }}.</span>{% endif %}{% if post.paperurl %} <a href="{{ post.paperurl }}" target="_blank">[link]</a>{% endif %}</li>{% endif %}{% endfor %}
</ul>

### International Conferences without Proceedings

<ul class="cv-pubs">{% for post in site.publications reversed %}{% if post.category == "International Conferences without Proceedings" %}
  <li>{{ post.citation }}{% if post.paperurl %} <a href="{{ post.paperurl }}" target="_blank">[link]</a>{% endif %}</li>{% endif %}{% endfor %}
</ul>

### National Conferences with Proceedings

<ul class="cv-pubs">{% for post in site.publications reversed %}{% if post.category == "National Conferences" %}
  <li>{{ post.citation }}{% if post.paperurl %} <a href="{{ post.paperurl }}" target="_blank">[link]</a>{% endif %}</li>{% endif %}{% endfor %}
</ul>

## Teaching

- **2026-2027** - **Machine Learning**, M2 Sciences de la Matière (Systèmes complexes), ENS Lyon. Jointly responsible for the course with Pierre Borgnat; lectures on deep generative models.
- **2022-2024** - **EILCO** (École d'Ingénieurs du Littoral Côte d'Opale): research presentation, computer science, PIC and bibliography projects.
- **2022-2024** - **IUT ULCO**: Computer Science, Algorithms and Arduino.
- **2018-2021** - **Latakia University**: Digital Communications, Information Theory, Computer Architecture.

Details and lecture slides are on the [Teaching]({{ '/teaching/' | relative_url }}) page.

## Supervision

- **2026** - Jhonatan Ancco Cerda, M2 internship on generative models for multivariate multifractal textures, co-supervised with Patrice Abry and Stéphane Roux.
- **2024** - A. El Hyani, M.Sc. internship on accelerating joint demosaicing and unmixing for snapshot multispectral images, co-supervised with Matthieu Puigt, G. Caron and Gilles Roussel.
- **2022-2024** - Four research-oriented engineering student projects (ING2 and ING3) at EILCO, co-supervised with Matthieu Puigt.

Details are on the [Advising]({{ '/advising/' | relative_url }}) page.

## Talks

- **November 2026** - GdR IASIS scientific day *Geometry and time-series processing*, ENS Paris-Saclay, Gif-sur-Yvette, France.
- **October 2026** - ANAIS network meeting, Bordeaux, France.
- **May 2025** - Seminar at the LS2N laboratory, Nantes, France.
- Conference presentations at EUSIPCO 2025, GRETSI 2025, GRETSI 2023, ICASSP 2023, WHISPERS 2022 and GRETSI 2022.

The full list is on the [Talks]({{ '/talks/' | relative_url }}) page.

</div>
