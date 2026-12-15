# CSS Assignment Submission
Name: ERIC UMEH
Assignment number: 3.1 — CSS and Selectors
GitHub repository URL: https://github.com/EricDigitalz-coder/module-03-assignment-3.1.git
Live preview URL: https://digihubassignment31.netlify.app
Compulsory platform: X (Twitter)
Direct social post URL: https://x.com/erickenechi/status/2131988602099802481

## What I built
I transformed my semantic HTML5 portfolio page from Module 02 into a styled, presentable webpage using an external stylesheet (`style.css`). I styled the page background, sapphire and golden-orange header, typography, lists, links, images, and button states, and added a three-product Developer Gear section featuring a Laptop, a highlighted Keyboard (`#featured-product`), and an out-of-stock Mouse with a `disabled` button—targeted cleanly with combinator, pseudo-class, and pseudo-element selectors instead of unnecessary classes.

## What I learned (at least three points)
1. Separating Structure from Presentation: Linking an external `style.css` file keeps `index.html` purely semantic while allowing complete visual control over colors, spacing, and hierarchy.
2. Targeting Elements Without Class Bloat: Combining child selectors (`>`), structural pseudo-classes (`:first-of-type`, `:last-of-type`), state pseudo-classes (`:hover`, `:disabled`), and `::first-letter` eliminates the need to add repetitive classes to every HTML tag.
3. Specificity Hierarchy: Understanding how ID selectors (`#featured-product`) override general element and class rules prevents styling conflicts when highlighting specific components.

## Biggest problem and how I fixed it
Initially, my general `button:hover` rule also changed the background color when hovering over the out-of-stock Mouse button. I fixed this by refining the selector to `button:hover:not(:disabled)` and adding a dedicated `button:disabled` rule with `cursor: not-allowed` so disabled controls remain visually distinct.

## Evidence
- Screenshots: https://limewire.com/d/SiPJO#Ih65UBkDBw
- Required exercise/game proof: [Link to CSS Diner all-32-levels completion screenshot]
- Relevant report file: `ANSWERS.md` (included in repository root)
