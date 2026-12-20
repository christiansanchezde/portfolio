---
layout: default
title: Embedded Software Developer
description: "Christian Sanchez is an embedded software developer with a PhD in electronics and a background in research, real-time systems, and hardware."
---

<section class="hero" aria-labelledby="hero-title">
    <div class="hero-layout">
        <div class="hero-intro">
            <p class="eyebrow">Embedded software developer · PhD in electronics</p>
            <h1 id="hero-title">Embedded software and real-time systems.</h1>
            <p class="hero-text">I’m an embedded software developer with a PhD in electronics, based in Germany. I develop software close to hardware, but i also enjox high levele as personal intereset (altough sometimes is handy to help myself and others test the embedded devices I program); I still ahve certain impulso for reasearsch, I like innovation and I liek to communicate ideas when i think they are worth tryoing out: I also enjoy teaching and showing other colleagues when i get to know about other technologies or improvements taht help organizations move forwared and make impact in the business. But one has only so much time, so i try to have some Personal projects to explore ideas and learn new tools.</p>
            <div class="hero-actions">
                <a class="button" href="#projects">View projects <span aria-hidden="true">↗</span></a>
                <a class="text-link" href="#about">About me <span aria-hidden="true">↓</span></a>
            </div>
            <ul class="hero-topics" aria-label="Areas of interest">
                <li>Software Development</li>
                <li>Embedded Systems</li>
                <li>Platform Architecture</li>
                <li>Electronics</li>
                <li>Research</li>
                <li>Data Analysis</li>
            </ul>
        </div>

        <aside class="hero-aside" aria-label="Professional focus">
            <img src="{{ '/assets/images/profile.jpg' | relative_url }}" alt="Christian Sanchez" width="608" height="609">
            <div class="aside-content">
                <p class="eyebrow">Current focus</p>
                <p class="aside-title">Real-time systems and embedded Linux.</p>
                <p class="aside-copy">TI DSPs and RTOS-based software. Deepening my experience with embedded Linux and Yocto.(Learning RUST...)</p>
            </div>
        </aside>
    </div>
</section>

<section class="content-section projects-section" id="projects" aria-labelledby="projects-title">
    <div class="section-heading">
        <div>
            <p class="eyebrow">01 / Personal projects</p>
            <h2 id="projects-title">Curiosity, in practice.</h2>
        </div>
        <p class="section-description">A selection of things I’ve built to explore ideas, learn new tools and enjoy the process.</p>
    </div>

    <div class="project-grid">
        {% for project in site.data.projects %}
        <article class="project-card">
            <div class="project-top" aria-hidden="true">
                <span>0{{ forloop.index }}</span>
                <span class="project-arrow">↗</span>
            </div>
            <h3>{{ project.name | escape }}</h3>
            <p>{{ project.description | escape }}</p>
            <div class="project-bottom">
                <span>{{ project.tags | join: ' · ' | escape }}</span>
                <a href="{{ project.url | escape }}" aria-label="View {{ project.name | escape }} on GitHub">View project <span aria-hidden="true">↗</span></a>
            </div>
        </article>
        {% endfor %}
    </div>
</section>

<section class="content-section about-section" id="about" aria-labelledby="about-title">
    <div class="about-grid">
        <div>
            <p class="eyebrow">02 / About</p>
            <h2 id="about-title">Background and experience.</h2>
        </div>

        <div class="about-copy">
            <p>My background spans hardware and software. I’ve developed bare-metal software for NXP microcontrollers and small robots and devieces, worked on real-time systems using Beckhoff PLCs for ultra high precision machines (µm accuracy), and developed hardware and software for research, including during my PhD. Research remains part of how I work: investigating questions, analysing data and testing ideas.</p>
            <p>More recently, my focus has been on software, including applications for TI DSPs, RTOS-based systems, maintaining MFC software and C# development (WPF). I’ve used Linux for years and am now deepening my experience with embedded Linux and Yocto while exploring device platforms.</p>
            <p>I enjoy working with colleagues across software, hardware, systems engineering and more. When a problem is unfamiliar, I ask questions, test assumptions and learn from others. I like connecting with other people, sometime in interdischiplinary work is where the best ideas come out.</p>
        </div>

        <div class="focus-list" aria-label="Areas of experience">
            <div>
                <h3>Recent work</h3>
                <p>TI DSPs, RTOS-based systems, C++, C# and MFC.</p>
            </div>
            <div>
                <h3>Embedded foundations</h3>
                <p>NXP microcontrollers, bare-metal development and real-time work with Beckhoff PLCs.</p>
            </div>
            <div>
                <h3>Continuing to explore</h3>
                <p>Embedded Linux and Yocto, Python projects and learning Rust.</p>
            </div>
        </div>
    </div>
</section>

{% assign publications = site.data.publications | sort: 'year' | reverse %}
<section class="content-section research-section" id="research" aria-labelledby="research-title">
    <div class="research-grid">
        <div>
            <p class="eyebrow">03 / Research</p>
            <h2 id="research-title">Research and publications.</h2>
            <p class="section-description research-intro">My doctoral research focused on optical communication for space applications.</p>
        </div>

        <div>
            <ul class="publication-list">
                {% for publication in publications limit: 3 %}
                <li>
                    <span class="publication-year">{{ publication.year | escape }}</span>
                    <div>
                        <a href="{{ publication.url | escape }}">{{ publication.title | strip | escape }} <span aria-hidden="true">↗</span></a>
                        <span class="publication-meta">{{ publication.type | escape }} · {{ publication.context | escape }}</span>
                    </div>
                </li>
                {% endfor %}
            </ul>

            {% if publications.size > 3 %}
            <details class="earlier-publications">
                <summary>Earlier publications and thesis</summary>
                <ul class="publication-list">
                    {% for publication in publications offset: 3 %}
                    <li>
                        <span class="publication-year">{{ publication.year | escape }}</span>
                        <div>
                            <a href="{{ publication.url | escape }}">{{ publication.title | strip | escape }} <span aria-hidden="true">↗</span></a>
                            <span class="publication-meta">{{ publication.type | escape }} · {{ publication.context | escape }}</span>
                        </div>
                    </li>
                    {% endfor %}
                </ul>
            </details>
            {% endif %}
        </div>
    </div>
</section>

<section class="content-section sharing-section" aria-labelledby="sharing-title">
    <div class="sharing-grid">
        <div>
            <p class="eyebrow">04 / Working together</p>
            <h2 id="sharing-title">Teaching and knowledge sharing.</h2>
        </div>
        <div class="sharing-copy">
            <p>Sharing knowledge has been part of my work since my studies, when I supported teaching in analog electronics and taught LabVIEW during my master’s studies in measurement and instrumentation. More recently, I’ve given workshops on topics including Python data analysis, WPF and MVVM, motion control, Yocto and AI-assisted development.</p>
            <p>I find AI useful for exploring ideas and developing software. For systems that need to last, I also value careful technical decisions, testing and maintainability.</p>
        </div>
    </div>
</section>
