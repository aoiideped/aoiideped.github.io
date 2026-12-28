---
# Leave the homepage title empty to use the site title
title: ''
date: 2026-10-13
type: landing

sections:
  - block: hero
    content:
      title: Welcome to my AOII DepEd blog 
      text: |-
        **A collection of notes, tips, tricks, learnings, and failures.**

        Check out recent posts below or choose a [topic](/topics/) to explore ✨
    design:
      background:
        gradient_end: '#1976d2'
        gradient_start: '#004ba0'
        text_color_light: true
  - block: collection
    id: posts
    content:
      title: Recent Posts
      subtitle: ''
      text: ''
      # Choose how many pages you would like to display (0 = all pages)
      count: 10
      # Filter on criteria
      filters:
        folders:
          - post
          - links
          - slides
        author: ""
        category: ""
        tag: ""
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ""
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
      archive:
        enable: true
        text: See all posts
        link: post/
    design:
      # Choose a layout view
      view: card
      columns: '1'
---
