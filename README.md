# Frontend Mentor - Blog preview card solution

This is my solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).

I built this project using HTML and CSS to practice creating a responsive card layout and matching a design as closely as possible.

## Table of contents

* [Overview](#overview)

  * [The challenge](#the-challenge)
  * [Screenshot](#screenshot)
  * [Links](#links)
* [My process](#my-process)

  * [Built with](#built-with)
  * [What I learned](#what-i-learned)
  * [Continued development](#continued-development)
  * [Useful resources](#useful-resources)
  * [AI Collaboration](#ai-collaboration)
* [Author](#author)
* [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

* View the optimal layout depending on their device's screen size
* Structuring a page with semantic HTML

### Screenshot

![Screenshot of my Blog Preview Card solution](Solution-Screenshot.png)

### Links

* Solution URL: [https://www.frontendmentor.io/solutions/blog-preview-card-using-flexbox-uOdDtRVt7Q]
* Live Site URL: [https://hsu525.github.io/FM-lesson-blog-preview-card/]

## My process

I write CSS part by part starting from Reset, Base Styles, Main Layout and Footer.

### Built with

* Semantic HTML5 markup
* CSS custom properties
* Flexbox
* Responsive design
* Mobile-first workflow
* Google Fonts

### What I learned

This project helped me practice building a small responsive component from a design and paying attention to spacing, typography, colors, borders, and shadows.

I also improved my understanding of:

* Structuring a page with semantic HTML
* Using Flexbox to control the layout
* Creating responsive designs with media queries
* Using CSS variables for reusable values
* Matching font sizes, weights, spacing, and colors to a design
* Creating hover states for interactive elements

One part I particularly practiced was using Flexbox to align and position the content inside the card:

```css
.card-container {
  display: flex;
  flex-direction: column;
}
```

I also practiced creating reusable CSS custom properties:

```css
:root {
  --yellow: hsl(47, 88%, 63%);
  --white: hsl(0, 0%, 100%);
  --gray-500: hsl(0, 0%, 42%);
  --black: hsl(0, 0%, 7%);
}
```

### Continued development

For my next projects, I want to continue improving my:

* Responsive design skills
* CSS Flexbox and Grid
* Understanding of accessibility and semantic HTML
* Ability to accurately recreate designs from Frontend Mentor
* CSS positioning and spacing
* JavaScript skills as I continue moving toward front-end development

I also want to become more comfortable building projects using @media.

### Useful resources

* [Frontend Mentor](https://www.frontendmentor.io/) - I used this platform to practice building realistic projects from professional designs.
* [MDN Web Docs](https://developer.mozilla.org/) - A useful reference for HTML and CSS concepts.
* [Google Fonts](https://fonts.google.com/) - Used to find and use the font required for the design.

### AI Collaboration

I used ChatGPT as a learning and debugging assistant during this project.

I mainly used AI to:

* Understand HTML and CSS concepts
* Debug CSS issues
* Check whether my approach was correct
* Get explanations when I was stuck
* Review and improve parts of my code
* Better understand responsive design and layout decisions

I wrote and implemented the project myself, while using AI to help me understand problems and learn from mistakes.

## Author

* Frontend Mentor - [@Hsu525](https://www.frontendmentor.io/profile/Hsu525)
* GitHub - [@Hsu525](https://github.com/Hsu525)

## Acknowledgments

Thanks to Frontend Mentor for providing the design and challenge.

I would also like to thank the developers and community members who share their solutions and feedback, which helped me learn and improve my front-end development skills.
