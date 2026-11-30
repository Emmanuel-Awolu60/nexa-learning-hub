# Eko Stars FC: Project 2 (mobile-first, 3 pages)

A 3-page website for a made-up Lagos youth football academy. No JavaScript.
Open `index.html` in Chrome or Edge. Pages: `index.html`, `fixtures.html`, `join.html`. One shared `style.css`.

## What is new compared to Project 1
| New idea | Where |
|---|---|
| **Mobile-first CSS** (phone first, `min-width` queries add desktop) | `style.css`, sections 1-11 vs 12 |
| **More than one page**, linked with a shared nav and `aria-current` | all 3 HTML files |
| **Tables** (`table`, `thead`, `tr`, `th`, `td`), scrolling safely on phones | `fixtures.html` |
| **Forms** (`label`/`for`/`id`, input types, `select`, `required`) | `join.html` |
| Flexbox row that stays a row on phones (stat strip) | `.stats` |

## The rule that fixes Project 1's problem
Build ONE section at a time, and after each one check BOTH views:
1. Press **F12**, then **Ctrl+Shift+M** (phone view). Pick a phone size such as 390px wide.
2. Write the **phone** CSS first (no media query). Check it.
3. Drag the window wider. Where it looks stretched or empty, add a rule inside `@media (min-width: 700px)`. Check both views again.
4. Only then start the next section.

## Suggested lesson order (4 sessions)
1. Plain HTML of `index.html` with no CSS. Then tokens, reset, header, hero. Phone first, then desktop.
2. Cards, match banner, footer. Show what `grid-template-columns: repeat(3, 1fr)` does inside the media query.
3. Copy the header and footer to `fixtures.html`. Build the tables. Break it: remove `.table-wrap` and look at the phone view.
4. Build `join.html`. Click a label and see the input focus. Break it: change a `for` so it no longer matches the `id`.

## Questions for the learner
- Why is the phone CSS outside any media query?
- What does "min-width: 700px" mean in plain words?
- Why does the table sit inside a `div` with `overflow-x: auto`?
- Why must a label's `for` match an input's `id`?
- Why did we not need a hamburger menu?

## Exercises
**Easy:** change `--lime` to another colour. Add a fourth fixture row. Change the team names.
**Medium:** add a fourth card (what happens to the 3-column grid?). Add a hover effect to `.card`. Add a `textarea` field "Why do you want to join?".
**Challenge:** add a 4th page `team.html` with a grid of player cards that is 2 columns on phone, 4 on desktop. Do the phone version first.

## Where this leads (before any JavaScript)
- **Project 3:** a multi-section portfolio or product-menu page with CSS-only hover effects and `<details>` accordions.
- **Project 4:** a full small business site mixing everything, built phone and desktop together from the start.
