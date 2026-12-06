# CSS Selectors Explanation

1. Element Selector (`p`, `h1`, `button`)
   - What it does:** Targets every HTML element on the page that matches the specified tag name.
   - Example: `button { padding: 10px 18px; }` applies base padding to all `<button>` elements across the document.
   - Specificity: Low (`0, 0, 1`).

2. Class Selector (`.price`)
   - What it does:** Targets any HTML element that contains the matching `class` attribute value, allowing reusable styling across multiple unrelated elements.
   - Example: `.price { font-weight: 700; }` styles every product price tag consistently.
   - Specificity: Medium (`0, 1, 0`).

3. ID Selector (`#featured-product`)
   - What it does: Targets a single, unique HTML element whose `id` attribute matches the selector. An ID should appear only once per page.
   - Example: `#featured-product { border: 2px solid #d97706; }` highlights the single featured Keyboard card.
   - Specificity: High (`1, 0, 0`).

4. Descendant Selector (`#products-section article h3`)
   - What it does: Uses a space separator to target any matching element nested anywhere inside a specified ancestor, regardless of how many levels deep it sits.
   - Example: `#products-section article h3` targets every `<h3>` title inside any `<article>` within `#products-section`.

5. Child Combinator Selector (`#products-section > article`)
   - What it does: Uses the `>` symbol to target *only* direct children of a parent element, ignoring deeper nested descendants.
   - Example: `#featured-product > button` selects only the direct `<button>` child inside `#featured-product`.

6. Pseudo-Class Selector (`:hover`, `:disabled`, `:first-of-type`, `:last-of-type`)
   - What it does: Uses a single colon (`:`) to target elements based on a dynamic user state, form state, or structural position in the DOM without adding extra HTML classes.
   - Example: `button:disabled` styles the out-of-stock Mouse button differently from active buttons, while `article:first-of-type` targets the first product card (Laptop).