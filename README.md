# Frontend Mentor - Social proof section solution

This is a solution to the [Social proof section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-proof-section-6e3mA3dH8). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:
- View the optimal layout for the section depending on their device's screen size
- See hover states for interactive elements

### Screenshot

**Desktop**
![Desktop View](./Screenshot/Desktop-Screenshot.png)

**Mobile**
![Mobile View](./Screenshot/Mobile-Screenshot.png)

### Links

- Solution URL: [https://www.frontendmentor.io/solutions/social-proof-section-using-flexbox-and-mobilefirst-coding-challenge-solution](https://www.frontendmentor.io/solutions/social-proof-section-using-flexbox-and-mobilefirst-coding-challenge-solution)

- Live Site URL: [https://amalalmutairi0.github.io/social-proof-section/](https://amalalmutairi0.github.io/social-proof-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (Variables)
- Flexbox
- Mobile-first workflow

### What I learned

During this challenge, I strengthened my understanding of building responsive layouts using a mobile-first approach and handling alignment nuances in CSS Flexbox. Here are key technical insights I gained:

**1. `gap` property belongs to the Flex container, not child items**
I initially placed `gap` inside child items (`.rate-item`), which didn't create proper spacing between elements. Moving `gap` to the parent container (`.rate-section`) immediately fixed the layout spacing.

**2. Aligning multi-line titles with body text in desktop view**
In mobile view, centering content using `align-items: center` worked well. However, transitioning to desktop required explicitly overriding alignments using `align-items: flex-start` and `text-align: left` on `.hero-text` to keep `<h1>` and `<p>` aligned seamlessly on the same starting edge.

**3. Creating a staggered layout using `:nth-child`**
To achieve the stepped design for rating cards and testimonial cards in desktop view without extra HTML wrapper elements, I used `:nth-child` with progressive `margin-top` and `align-self` properties on `.card:nth-child(2)` and `.card:nth-child(3)`.

**4. Avatar and text alignment inside user profiles**
To line up the user avatar perfectly with the name and verification tag, I grouped the text elements inside a separate `.user-text` container and cleared unnecessary `align-self` properties from the `<img>`.

### Continued development

In future projects, I want to explore using CSS Grid for staggered layouts to compare its flexibility with the Flexbox margin approach used here.

## Author

- Frontend Mentor - [@AmalAlmutairi0](https://www.frontendmentor.io/profile/AmalAlmutairi0)
- Live Site URL: [https://amalalmutairi0.github.io/social-proof-section/](https://amalalmutairi0.github.io/social-proof-section/)