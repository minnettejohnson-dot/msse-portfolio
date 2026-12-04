---
layout: default
title: "Minnette Johnson | Software Engineering Portfolio"
description: "A graduate student from Belize documenting her software engineering studies, technical decisions, and learning journey."
permalink: /
---
<section class="hero" id="home">
  <div class="container hero-grid">
    <div class="portrait-wrap">
      <div class="portrait-frame">
        <img src="{{ '/minnette.jpg' | relative_url }}" alt="Portrait of Minnette Johnson" onerror="this.style.display='none'; this.nextElementSibling.style.display='grid';">
        <div class="portrait-placeholder" aria-label="Photo placeholder">
          <div>
            <div class="initials" aria-hidden="true">MJ</div>
            <p>Your photo goes here.<br>Upload a portrait named <strong>minnette.jpg</strong>.</p>
          </div>
        </div>
      </div>
      <p class="photo-note">A little corner of my journey, from Belize and beyond.</p>
    </div>

    <div class="hero-text">
      <div class="eyebrow">Graduate Student · From Belize</div>
      <h1>Hi, I’m <em>Minnette.</em></h1>
      <div class="hero-copy">
        <p>I’m a <strong>graduate student from Belize</strong>, interested in how thoughtful software engineering can solve real problems and how the decisions behind a system shape the people who use it.</p>
        <p>I’m currently pursuing a <strong>Master of Science in Software Engineering (MSSE) at <a href="https://www.regis.edu/academics/majors-and-programs/graduate/software-engineering-ms" target="_blank" rel="noopener noreferrer">Regis University</a></strong>. This site brings together selected coursework, the technical decisions I make, and the lessons I take with me as I grow. I’m interested not only in how software works, but in why one approach makes more sense than another—and who benefits from the choices we make.</p>
      </div>
      <div class="hero-actions">
        <a class="primary-link" href="#portfolio">Explore my work</a>
        <a class="text-link" href="#philosophy">A little about how I think →</a>
      </div>
    </div>
  </div>
</section>

<div class="personal-strip" aria-label="Portfolio themes">
  <div class="container personal-strip-inner">
    <span>Learning with intention</span>
    <span>Thoughtful technical decisions</span>
    <span>Room to keep growing</span>
  </div>
</div>

<section class="content-section records-section" id="portfolio">
  <div class="container">
    <div class="section-heading">
      <div class="section-label">Selected graduate work</div>
      <h2>Decisions worth documenting.</h2>
      <p class="section-intro">My portfolio decision records capture more than a final answer. They make space for the problem, the alternatives I considered, the reasons behind a choice, and what I learned along the way.</p>
    </div>

   <article class="record">
  <div class="record-number" aria-hidden="true">01</div>
  <div>
    <div class="record-meta">MSSE-601 · Software Engineering Foundations · Week 4</div>
    <h3>Choosing a Table-Based Inventory Interface</h3>
    <p>
      This decision record explains the selection of a table-based inventory
      interface for the Golden Bike Shop System. It compares alternative
      interface approaches, documents the reasoning behind the decision,
      and considers usability, maintainability, and responsive design trade-offs.
    </p>
  </div>
  <a class="record-link"
     href="{{ '/msse601/inventory-interface/' | relative_url }}">
    Read the record ↗
  </a>
</article>

    <article class="record">
      <div class="record-number" aria-hidden="true">02</div>
      <div>
        <div class="record-meta">MSSE-610 · Software Requirements and Processes · Week 2</div>
        <h3>Defining Bicycle Rentability Through Eligibility Rules</h3>
        <p>
          Extending my MSSE 601 decision record, I examine how independent
          eligibility rules can make bicycle availability more reliable across
          the four Golden Bike Shop locations. The record documents the options,
          owner evidence, verification trade-offs, and the impact of the Week 7
          budget and schedule changes.
        </p>
      </div>
      <a class="record-link"
         href="{{ '/msse610/bicycle-rentability/' | relative_url }}">
        Read the record ↗
      </a>
    </article>

    <div class="coursework-home-callout">
      <div>
        <p class="section-label">MSSE 610 · Project archive</p>
        <h3>Explore the Golden Bike Shop coursework.</h3>
        <p>Weekly project documents, technical contributions and requirements decisions in one place.</p>
      </div>
      <a class="primary-link" href="{{ '/msse610/' | relative_url }}">Browse coursework &rarr;</a>
    </div>
    <p class="coming-note"><a href="{{ '/msse601/choosing-a-table-based-inventory-interface/' | relative_url }}">View the complete MSSE 601 and MSSE 610 decision record ↗</a></p>
    <p class="coming-note">This collection will grow as I move through the programme. I’ll add new records when there is a decision or lesson worth revisiting.</p>
  </div>
</section>

<section class="content-section philosophy-section" id="philosophy">
  <div class="container philosophy-layout">
    <div>
      <div class="section-label">My approach</div>
      <h2>The answer matters.<br>The thinking matters, too.</h2>
    </div>
    <div class="philosophy-copy">
      <blockquote class="philosophy-quote">I want to remember not only what I chose, but why it made sense at the time.</blockquote>
      <div class="quote-spacer" aria-hidden="true"></div>
      <p>Software engineering asks us to make choices, often without a perfect option. I’m learning to slow down enough to ask better questions, compare alternatives fairly, and think about what a decision means beyond the code itself.</p>
      <p>For me, documenting the process is part of the learning. It gives me something honest to look back on: what I understood, what I missed, and how my thinking changes as I gain experience. I don’t expect to have every answer. I do want to stay curious, be willing to reconsider, and keep getting better at the work.</p>
    </div>
  </div>
</section>

<section class="content-section about-section" id="about">
  <div class="container about-grid">
    <div class="about-copy">
      <div class="section-label">A little more about me</div>
      <h2>Rooted in Belize.<br>Still curious about what’s next.</h2>
      <p>Belize is home, and this portfolio is one small part of a much bigger learning journey. Through my graduate studies, I’m building a record of the questions I ask, the decisions I take responsibility for, and the skills I’m developing along the way.</p>
      <p>I hope this site will become a useful record of my growth—not a showcase of perfect work, but a place where the learning is visible, too.</p>
    </div>
    <aside class="future-note">
      <div class="mini-label">Looking a little further ahead</div>
      <p>Looking further ahead, I hope to pursue a PhD in Computer Science, with room to explore how computing, AI, and learning can support people. It is a goal I’m working toward one step at a time. For now, I’m focused on building a strong foundation, staying curious, and learning as much as I can along the way.</p>
    </aside>
  </div>
</section>
