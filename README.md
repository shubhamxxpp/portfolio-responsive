# Responsive Personal Portfolio Website (CSS Advanced)

**Web Dev I – Lab Assignment 3**
**Student:** Shubham Yadav  **Roll No.:** 2601060202

## Description
A one-page responsive portfolio built on the Lab 2 project, using Flexbox, CSS Grid, media queries, relative units, transitions and keyframe animations.

## Sections
Header · Hero · About · Skills · Projects · Contact · Footer · Back to Top button

## CSS techniques
- **Flexbox:** header (logo + nav), hero (text left, image right), contact form, footer.
- **CSS Grid:** skills cards and project cards (1 / 2 / 3 columns depending on screen size).
- **Mobile-first media queries**, with relative units (`rem`, `em`, `%`, `vw`, `vh`).
- **Animations:** color-changing "Aspiring Web Developer" text, fade-in and slide-in on load.
- **Hover effects and transitions:** nav links, buttons, cards, profile image.
- Google Font: Poppins. Colors: blue `#0b4ea2`, orange `#ff6b4a`, grey `#f5f5f5`.

## How to view the responsive behavior
1. Open `index.html` in Chrome or Edge.
2. Press `F12`, then the device toolbar (`Ctrl+Shift+M`), and resize the viewport.

| Breakpoint tested | Layout |
|---|---|
| Below 480px (mobile) | Hero text above image, header and footer stacked, all grids single column |
| 480px+ | Skills in 2 columns |
| 768px+ (tablet) | Header/footer in a row, projects in 2 columns |
| 1024px+ (desktop) | Hero text left / image right, skills and projects in 3 columns |
| 1400px+ | Larger root font size |

## Files
```
index.html
style.css
images/profile.jpg
README.md
```
