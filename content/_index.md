---
title: ""
date: 2022-10-24
type: landing

design:
  spacing: "5rem"

sections:
  - block: resume-biography-3
    content:
      username: admin
      text: ""
      button:
        text: Download CV
        url: uploads/resume.pdf
    design:
      css_class: portfolio-hero dark
      background:
        color: black
        image:
          filename: stacked-peaks.svg
          filters:
            brightness: 0.72
          size: cover
          position: center
          parallax: false

  - block: markdown
    content:
      title: 'Research at a Glance'
      text: |-
        I build learning-based robotic systems that can **understand multimodal inputs, manipulate the physical world, and recognize when their behavior is likely to fail**.

        **Robot Learning & VLA Safety**  
        Robust failure detection and calibration for vision-language-action policies under visual, language, and state distribution shifts.

        **Learning from Demonstration**  
        RGB-D perception, visual servoing, gesture-based demonstrations, multimodal trajectory collection, replay, and policy-training pipelines on real robots.

        **Manipulation & Assistive Robotics**  
        Assistive dressing, contact-rich manipulation, trajectory optimization, perception, and robot teleoperation.
    design:
      columns: '1'
      css_class: research-glance

  - block: collection
    id: projects
    content:
      title: Featured Robotics Projects
      text: Selected work spanning robot learning, real-robot systems, manipulation, and assistive robotics.
      filters:
        folders:
          - project
    design:
      view: article-grid
      columns: 2
      fill_image: false
      css_class: featured-projects

  - block: collection
    id: papers
    content:
      title: Selected Publications
      text: Recent work in robot learning, world models, manipulation, perception, and human-robot interaction.
      filters:
        folders:
          - publication
        featured_only: true
    design:
      view: citation
      columns: 1
      css_class: selected-publications

  - block: markdown
    content:
      title: 'More'
      text: |-
        Explore my [full publication list](/publication/), [research experience](/experience/), or [GitHub](https://github.com/HarshithaBR).
    design:
      columns: '1'
      css_class: more-links
---
