# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK).  
Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

---

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

---

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./screenshot.jpg)



### Links

- Solution URL: (https://github.com/tech-goddezz/Four-Card-Feature-Section.git)
- Live Site URL: (https://four-card-feature-section-b3qb.vercel.app/)

---

## My process

### Built with

- Semantic HTML5 markup  
- CSS custom properties  
- Flexbox  
- CSS Grid  
- Mobile-first workflow  

---

### What I learned

Working on this project helped me strengthen my knowledge of **CSS Grid layout** and how to make a card span multiple rows/columns.  

Here’s a quick snippet I’m proud of:

```css
@media (min-width: 48rem) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
    grid-template-areas:
      "supervisor team calculator"
      "supervisor karma calculator";
  }

  .team {
    grid-row: 1 / span 2; /* Team Builder spans two rows */
  }
}
````

This made the layout match the design perfectly.

---

### Continued development

In future projects, I’d like to focus more on:

* Perfecting responsive layouts with **Grid + Flexbox combinations**
* Improving accessibility and semantic HTML
* Practicing component-based design for reusability

---

### Useful resources

* [CSS Grid Guide – MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) – Helped me understand grid-template-areas better.
* [Frontend Mentor Slack Community](https://www.frontendmentor.io/slack) – Great place to ask questions and get feedback.

---

## Author

* Twitter - [@tech_goddezz](https://www.twitter.com/tech_goddezz)

---

## Acknowledgments

Thanks to the **Frontend Mentor community** for their feedback and resources
```
