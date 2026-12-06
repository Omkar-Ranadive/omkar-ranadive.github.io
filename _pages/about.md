---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

------
I am currently a Machine Learning Engineer at [Machine Medicine](https://machinemedicine.io/en/){:target="_blank"}. Previously, I have worked as a Research Specialist at [NU Earth](https://www.earth.northwestern.edu/){:target="_blank"}, as an Applied Scientist at [Alchera Labs](https://www.alchera.ai/){:target="_blank"}, and as a Researcher at [CIERA](https://ciera.northwestern.edu/){:target="_blank"}. 

My research interests lie broadly in Machine Learning, Deep Learning, and Reinforcement Learning. More specifically, my primary research interest is in the science of deep learning, i.e., understanding the underlying behavior and function of neural networks through empirical experiments and foundational theory, and using this knowledge to develop more intelligent systems. Additionally, I am also interested in integrating machine learning algorithms into the scientific development process across various disciplines such that it would help expedite the pace of scientific research.

I completed my M.S. in Computer Science from [Northwestern University](https://www.mccormick.northwestern.edu/computer-science/){:target="_blank"} and my B.Tech. in Computer Engineering from [K.J Somaiya College of Engineering](https://kjsce.somaiya.edu/kjsce/){:target="_blank"}. 

In my free time, I love to try out new dishes and restaurants, play tennis, read manga/manhwa, and travel/explore new places (Check out my [travel map](#travel-map)).  

My CV can be found [here.](../files/CV.pdf){:target="_blank"} Please drop me an email if you have any questions related to my research or if you are interested in a research collaboration.  


# Education
-----
<img align="left" height="100" width="100" src="../images/logos/NWU2.png" style="padding-right:15px">

<span style="font-size: 22px"><strong>Northwestern University</strong></span><br>
<span style="font-size: 18px"><strong>M.S. in Computer Science</strong></span><br>
<span style="font-size: 14px"><strong>Sep 2019 - Mar 2021</strong></span>

-----
<strong>CGPA: </strong> 4.0/4.0 <br>
<strong>Coursework:</strong>
* <strong>Fall'19: </strong>CS349-Machine Learning, DS421-Statistics, CS496-Data Science Seminar, CS348-Intro to AI  <br>
* <strong>Winter'20: </strong>CS496-Advanced Deep Learning, EE435-Deep Learning Foundations <br>
* <strong>Spring'20: </strong>CS397-Statistical Language Modeling, CS336-Algorithms <br>
* <strong>Fall'20: </strong>MSIA490 - Social Network Analytics 

<strong>Labs/Reading Groups: </strong>Research in Automated Listening Methods Lab (REALM), Modern Artificial General Intelligence and Computer Systems Lab (MAGICS), AI Journal Club

-----
<img align="left" height="100" width="100" src="../images/logos/somaiya.png" style="padding-right:15px">

<span style="font-size: 22px"><strong>K.J Somaiya College of Engineering</strong></span><br>
<span style="font-size: 18px"><strong>B.Tech. in Computer Engineering</strong></span><br>
<span style="font-size: 14px"><strong>Aug 2015 - May 2019 </strong></span>

-----
<strong>CGPA:</strong> 8.99/10 <br> 
<strong>Relevant coursework:</strong> Artificial Intelligence, Machine Learning (Topper), Neural Nets, Image Analysis (Topper), Fundamentals of Programming (10/10, AP), Data Structures, Algorithms, Computer Architecture (10/10), Operating Systems (Topper) <br>
<strong>Activities: </strong>Computer Society of India  

# Experience
-----
<img align="left" height="100" width="100" src="../images/logos/mmt.jpg" style="padding-right:15px">

<span style="font-size: 22px"><strong>Machine Medicine</strong></span><br>
<span style="font-size: 18px"><strong>Machine Learning Engineer</strong></span><br>
<span style="font-size: 14px"><strong>Sep 2024 - Present</strong></span>

-----
Responsible for research, development, and productionization of machine learning algorithms for neurological disorders.

* Developed a scalable MLOps infrastructure on GCP using Metaflow, Kubernetes, and Argo Workflows to orchestrate complex ML workflows.
* Built a Dash-based web app enabling users to perform ML analysis on patient data (PHI) securely using GCP Cloud Run, leveraging Firestore DB and Cloud Storage for data management.
* Developing a foundational model for neurological disorders in PyTorch and Hydra using an Argo-integrated training framework.
* Designed an ISO 27001-compliant compute cluster with logically segregated environments and strict access controls, utilizing Kubernetes taints and tolerations to optimize workload isolation for specialized machine learning tasks.
* Architected a FastAPI-based API Gateway deployed on GCP Cloud Run, serving as a centralized service that acts as a security boundary and reverse proxy which aggregates backend services and exposes them through a single, secure interface. 
* Built a multi-cloud compute platform (AWS/GCP) with a GKE provisioning worker, VM host agents, and ephemeral SSH certificates, letting users launch and connect to remote instances directly from VSCode via a custom Go helper.
* Structured a modular Terraform setup to manage and deploy cloud infrastructure from a central repo, decoupling service-level configs into version-tagged modules inside their own repos.
* Built an event-driven hooks system that lets users set custom rules to automatically trigger multi-stage ML pipelines whenever clinical study data is uploaded.
* Implemented a dedicated database service using FastAPI and SQLAlchemy to query CloudSQL Postgres, providing a secure, read-only data access layer for backend services. 
* Engineered a HIPAA-compliant audit logging pipeline with FastAPI middleware, GCP Pub/Sub, and BigQuery, reducing logging costs by 10x.

-----
<img align="left" height="100" width="100" src="../images/logos/aalto.png" style="padding-right:15px">

<span style="font-size: 22px"><strong>Aalto University</strong></span><br>
<span style="font-size: 18px"><strong>Academic Visitor</strong></span><br>
<span style="font-size: 14px"><strong>May 2024 - Sep 2024</strong></span>

-----
Investigated the memorization properties of deep neural networks

-----
<img align="left" height="100" width="100" src="../images/logos/nu_earth.png" style="padding-right:15px">

<span style="font-size: 22px"><strong>NU Earth</strong></span><br>
<span style="font-size: 18px"><strong>Research Specialist</strong></span><br>
<span style="font-size: 14px"><strong>Nov 2022 - Apr 2024 </strong></span>

-----
* Developed machine learning approaches for detecting small seismic events in noisy urban environments.  
  * **Git repository:** [Seismic Chicago](https://github.com/Omkar-Ranadive/Seismic-Chicago){:target="_blank"} 
* Developed an algorithm for the problem of Electrical Impedance Tomography, aimed at optimizing sensitivity volume by efficiently selecting a small subset of rows from a large matrix.
  * **Git repository:** [Electrical Impedance Tomography](https://github.com/Omkar-Ranadive/Electrical-Impedance-Tomography){:target="_blank"}
* Developed [Earthtunes](https://sites.northwestern.edu/earthtunes/){:target="_blank"}, a mobile app which allows users to listen to normally inaudible sounds within the Earth.
  * **App:** [Earthtunes - Android App](https://play.google.com/store/apps/details?id=edu.northwestern.amaral.earthtunes){:target="_blank"} 
* Developed an analytical framework to analyze seismic events on Mars.
  * **Git repository:** [Marsquakes](https://github.com/Omkar-Ranadive/Marsquakes){:target="_blank"}
* Developed Pysmo, a modular Python framework for seismology.
  * **Git repository:** [pysmo](https://github.com/pysmo/pysmo){:target="_blank"}

-----
<img align="left" height="100" width="100" src="../images/logos/alchera.jpg" style="padding-right:15px">

<span style="font-size: 22px"><strong>Alchera Labs</strong></span><br>
<span style="font-size: 18px"><strong>Applied Scientist</strong></span><br>
<span style="font-size: 14px"><strong>Jul 2021 - Oct 2022 </strong></span>

-----
* Developed [FireScout](https://firescout.ai/){:target="_blank"}, an early detection system for wildfires which can detect wildfire smoke with 91.6% accuracy. 
  * **Paper:** [Image-based Early Detection System for Wildfires](https://arxiv.org/abs/2211.01629){:target="_blank"}
* Researched the emergence and importance of class-selective neurons during the early epochs of training and demonstrated through a set of experiments that class selectivity is essential for successful training. 
  * **Paper:** [On the special role of class-selective neurons in early training](https://openreview.net/forum?id=JaNlH6dZYk){:target="_blank"}
  * **Git repository:** [Class Selective Neurons](https://github.com/Omkar-Ranadive/Class-Selective-Neurons){:target="_blank"}

-----
<img align="left" height="100" width="100" src="../images/logos/ciera.jpg" style="padding-right:15px">

<span style="font-size: 22px"><strong>CIERA</strong></span><br>
<span style="font-size: 18px"><strong>Researcher</strong></span><br>
<span style="font-size: 14px"><strong>Jun 2020 - Jun 2021</strong></span>

----- 
I was a part of [Prof. Vicky Kalogera's](https://ciera.northwestern.edu/directory/vicky-kalogera/){:target="_blank"} Research Group and was responsible for developing Machine Learning algorithms and applying ML across different projects. <br><br>
**Earthquake Detective:** <br> 
**Advisor:** [Prof. Suzan Van Der Lee](http://geophysics.earth.northwestern.edu/seismology/suzan/){:target="_blank"}<br>
We compiled the first-ever ML benchmark dataset on potentially triggered seismic events and developed a ML algorithm which can detect these low-amplitude signals with high accuracy. <br>
**Git repository:** [Earthquake Detective](https://github.com/Omkar-Ranadive/Earthquake-Detective){:target="_blank"} <br>
**Website:** [Earthquake Detective crowd-sourcing platform](https://www.zooniverse.org/projects/vivitang/earthquake-detective){:target="_blank"} <br>
**Paper:** [Applying Machine Learning to Crowd-sourced Data from Earthquake Detective](https://arxiv.org/abs/2011.04740){:target="_blank"}

-----
<img align="left" height="100" width="100" src="../images/logos/NWU2.png" style="padding-right:15px">

<span style="font-size: 22px"><strong>Northwestern University</strong></span><br>
<span style="font-size: 18px"><strong>Graduate Research Assistant</strong></span><br>
<span style="font-size: 14px"><strong>Jan 2020 - Jun 2020</strong></span>

-----
**Advisor:** [Dr. Prem Seetharaman](https://pseeth.github.io/){:target="_blank"} <br>
We developed OtoWorld, an interactive environment for training reinforcement learning agents for the task of audio separation. The environment is designed to facilitate reinforcement learning research in computer audition. <br>
**Git repository:** [OtoWorld](https://github.com/pseeth/otoworld){:target="_blank"} <br>
**Paper:**  [OtoWorld: Towards Learning to Separate by Learning to Move](https://arxiv.org/pdf/2007.06123.pdf){:target="_blank"}

-----
<img align="left" height="100" width="100" src="../images/logos/kj.jpg" style="padding-right:15px">

<span style="font-size: 22px"><strong>K.J Somaiya College of Engineering</strong></span><br>
<span style="font-size: 18px"><strong>Research Intern</strong></span><br>
<span style="font-size: 14px"><strong>Jan 2018 - Apr 2018</strong></span>

-----
**Advisor:** [Prof. Grishma Sharma](https://kjsce.somaiya.edu/en/view-member/160102?type=faculty){:target="_blank"} <br>
Researched different methodologies of k-shot learning for facial recognition system. We developed a facial recognition system which can be trained on a small number of samples (k samples) to perform fast and accurate recognition of faces. <br>
**Paper:** [k-Shot Learning for Face Recognition](https://www.ijcaonline.org/archives/volume181/number18/29966-2018917871){:target="_blank"}

-----
<img align="left" height="100" width="100" src="../images/logos/accelo.jpg" style="padding-right:15px">

<span style="font-size: 22px"><strong>Accelo Innovation</strong></span><br>
<span style="font-size: 18px"><strong>Machine Learning Intern</strong></span><br>
<span style="font-size: 14px"><strong>Aug 2017 - Oct 2017</strong></span>

-----
Responsible for developing lane detection, object detection, and depth mapping modules for Accelo's assistive driving system. 

-----
<img align="left" height="100" width="100" src="../images/logos/csi.png" style="padding-right:15px">

<span style="font-size: 22px"><strong>Computer Society of India</strong></span><br>
<span style="font-size: 18px"><strong>Student Representative</strong></span><br>
<span style="font-size: 14px"><strong>Mar 2016 - Jul 2017</strong></span>

-----
* Created technical content for workshops and coding questions for competitions 
* Taught in Machine Learning and Crytography workshops 
* Managed over 20+ events and seminars 

-----
## Travel Map
A travel map showcasing all the countries I have been to!

{%- include travel/visited_places.html -%}
{%- include travel/world_map.html -%}
