---
layout: page
title: Projects
permalink: /projects/
description: This is a list of my most important projects and contributions to software and research.
nav: true
nav_order: 1
display_categories: [work, fun]
horizontal: false
---

# Software Portfolio

------

### MUSE Astrometric Registration

**Description**: A multi-method Python pipeline for the astrometric registration of astronomical images, currently configured for frames from the [MUSE](https://www.eso.org/sci/facilities/develop/instruments/muse.html) integral field spectrograph. It is designed for the cases where standard registration tools struggle: small fields of view, few or no point sources, and differences in PSF, observing conditions and instruments between the images being aligned. By combining several independent alignment methods with automated consistency checks, it runs fully automatically.

**My Contribution**: I developed this pipeline under the ESO SSDF1-26C project, supervised by [Enrico Congiu](https://www.enricocongiu.com/).

**Website**: <https://muse-astrometric-registration.readthedocs.io/en/latest/>

**Code**: <https://github.com/KostasValeckas/muse_astrometric_registration>

------

### PyLongslit

**Description**: PyLongslit is a simple manual Python pipeline for processing of astronomical long-slit spectra recorded with CCD detectors. PyLongslit has been used in several research projects and publications, including the analysis of long-slit spectra from various telescopes and instruments. It has also been adopted by other researchers in the field for their own data reduction needs. Furthermore, it has been used in several BSc and MSc theses, as well as in the training of students and researchers in the field of astronomy. I have presented this software at the [Nordic-Baltic Astronomy Days](https://indico.global/event/15138/contributions/148190/).


**My Contribution**: I am the lead designer, developer and maintainer of this project. 

**Website**: <https://kostasvaleckas.github.io/PyLongslit/index.html>

**Paper**: [Valeckas et al., (2025). PyLongslit: a simple manual Python pipeline for processing of astronomical long-slit spectra recorded with CCD detectors. Journal of Open Source Software, 10(116), 9264](https://joss.theoj.org/papers/10.21105/joss.09264)

**Code**: <https://github.com/KostasValeckas/PyLongslit>


-----

### NTE Spectrograph Data Reduction Pipeline

**Description**: This project is based on implementing support for the 3-arm [NTE spectrograph](https://nbi.ku.dk/english/research/astrophysics/nte/) into the [PypeIt Python package](https://pypeit.readthedocs.io/en/stable/). This project utilizes simulated data to test and validate the data reduction pipeline, and to provide feedback on the optical design of the spectrograph by using the Zemax model of the instrument. I have presented this project at the [SPIE Astronomical Telescopes + Instrumentation 2026 conference](https://spie.org/astronomical-telescopes-instrumentation/presentation/Introducing-the-data-reduction-pipeline-for-the-Nordic-Optical-Telescope/14155-15).

**My Contribution**: I have worked on this project together with Arthur M. Kadela (equal contribution).

**Paper**: Valeckas, Kostas, Kadela, Arthur M., Viuho, Joonas K. M., Christensen, Lise B., Fynbo, Johan P. U.,
Andersen, Michael I., Sørensen, Anton N., Milvang-Jensen, Bo, and Heintz, Kasper E., “Introducing the
data-reduction pipeline for the Nordic Optical Telescope Transient Explorer spectrograph,” in [Software and
Cyberinfrastructure for Astronomy IX], Paper 14155–15 (2026).

**Code**: Can be provided upon request.

-----

### Controller Software for Teledyne COSMOS camera

**Description**: This project involves the development of control software for the Teledyne COSMOS camera, using the [PICAM API and SDKs from Teledyne Princeton Instruments](https://www.teledynevisionsolutions.com/products/cosmos/). The software is responsible for managing the camera's settings, diagnostic monitoring, data acquisition, and communication with other systems through a server-client structure. The software is intended to be used for the [NTE visual imager](https://nbi.ku.dk/english/research/astrophysics/nte/).

**My Contribution**: I am the solo developer of this project, responsible for the design and implementation of the software.

**Code**: Can be provided upon request, but to a limited extent, as some of the code is confidential due to observatory IT-security concerns.

-----

### Data reduction pipeline for NTE imagers

**Description**: This project involves developing a flexible data reduction pipeline framework for supporting the [NTE imagers](https://nbi.ku.dk/english/research/astrophysics/nte/). The pipeline is designed to be strongly modular, allowing for easy integration of new cameras, with a design that allows the pipeline functionality to be modified on a per-camera basis without altering the driving core code.

**My Contribution**: I am the solo designer, developer and maintainer of this project. 

**Code**: <https://github.com/KostasValeckas/NTE_IMAGING_PIPELINES>

------

### Contribution to the **grizli** and **msaexp** packages 

**My Contribution**: I have contributed to the maintenance of the grizli and msaexp packages by using AI-driven tools for writing documentation and other minor code maintenance tasks. 

**Code**:

- grizli: <https://github.com/gbrammer/grizli> 
- msaexp: <https://github.com/gbrammer/msaexp> 

------

<br><br>


## Toolbox
------

I have experience with the following programming languages, tools and platforms:

**Programming languages:**

* Python 3
* C
* C++
* C#
* F#
* RISC-V assembly
* Bash
* SQL

**Markup and documentation:**

* HTML
* Markdown
* Read the Docs

**Frameworks and databases:**

* .NET
* PostgreSQL

**Developer tools:**

* VS Code
* Git (including GitHub and GitLab)
* Black (Python code formatter)
* Valgrind
* LLM coding agents (Claude Code, GitHub Copilot)
* Docker

**Operating systems:**

* Red Hat Enterprise Linux
* Ubuntu Linux
* Fedora Linux
* Debian Linux
* Kali Linux
* Windows
* macOS

**IT security:**

* Netcat
* Hydra

<br><br>

# Observing Contributions
------

### Nordic Optical Telescope (La Palma, Spain)

I have observed with the [Nordic Optical Telescope](https://www.not.iac.es/) (NOT) for roughly 100 nights for several different programmes: 

- I held a position as a student support astronomer at the NOT for 1.5 years, where I both conducted observations in service mode for a [large array of science cases](https://ui.adsabs.harvard.edu/search/fq=%7B!type%3Daqp%20v%3D%24fq_database%7D&fq_database=(database%3Aastronomy%20OR%20database%3Aphysics)&q=%20author%3A%22Valeckas%22&sort=date%20desc%2C%20bibcode%20desc&p_=0) and supported visiting astronomers in their observations. I also trained new students and researchers on the telescope and its instruments. Furthermore, I have given telescope tours and presentations to visiting groups of students and researchers, as well as to the general public.
- I have conducted two observing runs as a visiting astronomer at the NOT, where I conducted observations on behalf of [NBI](https://nbi.ku.dk/english/).
- I have supported a 1-week summer school at the NOT, where I both functioned as a support astronomer and teaching assistant for the students, including hands-on tutorials and guidance on data reduction.
<br><br>

--------

### Danish 1.54m Telescope (La Silla, Chile)

I was selected to perform a 12-night run on-site at the Danish 1.54m telescope at La Silla Observatory in Chile on behalf of the [MiNDSTEp mission](http://www.mindstep-science.org/). I have completed training on the telescope and its instruments, but could not perform the observations due to severely bad weather conditions.

<br><br>

--------

### William Herschel and MAGIC telescopes (La Palma, Spain)

I performed exchange nights on the William Herschel Telescope (WHT) and the MAGIC telescopes at the [Roque de los Muchachos Observatory](https://www.iac.es/en/observatories/roque-de-los-muchachos-observatory), where I shadowed observatory staff for a night and learned about the operation of the telescopes and their instruments.

<br><br>

--------    


# Research Projects
--------

My research interests are highly technical, focused on observational astronomy, instrumentation, and data processing. I am involved in several research projects, where my contributions are primarily in data acquisition and processing. See the list of [publications](/publications) for a complete overview of my research contributions.