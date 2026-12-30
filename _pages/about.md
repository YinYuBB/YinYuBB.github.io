---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I'm a second-year PhD student at the University of Queensland, working under the guidance of [Prof. Guido Zuccon](https://about.uq.edu.au/experts/22857), [Assoc. Prof. Bevan Koopman](https://bevankoopman.github.io/), and [Dr. Shuai Wang](https://wshuai190.github.io/).

My research focuses on the safety and robustness of agentic search. I am also interested in how to better adapt traditional IR technologies to agentic search, and in what agentic search that is both effective and efficient should look like.

## 📰 **Recent News** {#recent-news}

<ol class="news-list">
{% assign news = site.data.news | sort: 'date' | reverse %}
{% for item in news %}
  <li class="news-item">
    <span class="news-date">[{{ item.date | date: "%Y.%m.%d" }}]</span> {{ item.content }}
  </li>
{% endfor %}
</ol>

## 🎓 **Education** {#education}
- <span class="entry-date">2026–present</span> **PhD in Computer Science**, University of Queensland
- <span class="entry-date">2023–2024</span> **Master's in Computer Science**, Imperial College London, supervised by [Dr. Qingyu Chen](https://medicine.yale.edu/profile/qingyu-chen/)
- <span class="entry-date">2019–2023</span> **Bachelor's in Computer Science**, Xi'an Jiaotong-Liverpool University and University of Liverpool, supervised by [Dr. Meng Fang](https://mengfn.github.io/)
{: .entry-list}

## 💼 **Work Experience** {#work-experience}
- <span class="entry-date">2026</span> **Teaching Assistant**, School of Electrical Engineering and Computer Science, The University of Queensland, Course: INFS7410
- <span class="entry-date">2024–2025</span> **Research Assistant**, School of Biomedical Informatics and Data Science, Yale University, supervised by [Dr. Qingyu Chen](https://medicine.yale.edu/profile/qingyu-chen/)
{: .entry-list}

## 🤝 **Academic Services** {#academic-services}
- Conference reviewer — ACL
- Journal reviewer — ACM Trans. on Computing for Healthcare
- Volunteer, EMNLP 2025, Suzhou
