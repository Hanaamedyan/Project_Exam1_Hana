# AI log

This log documents all AI assistance I received during Exam Project 1, as required by the assignment's AI policy. I have grouped it by categories, so it is clear and easy to understand.

**Tool:** Claude (Anthropic)
**Period:** Late October to 1st of December 2026

---

## Summary

| Policy category                             | Did I use AI for this?                                                                     |
| ------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Brainstorming project structure or userflow | Yes, for planning, some of the GitHub issues structure, and design references              |
| Explaining JavaScript concepts              | Yes, throughout the project                                                                |
| Placeholder text and content                | Yes, for interface text (footer, messages, meta descriptions). No optional pages were made |
| Debugging by describing errors              | Yes, very often                                                                            |

---

## 1. Brainstorming project structure and user flow

### Planning

| What I asked                                                                                                             | What I got                                                                                                          | How I used it                                                                            |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Help understanding the exam brief and making a week plan (I pasted the course overview and the full brief)               | A summary of the most important pages, the deliverables and a suggested order of how I should work                  | I used it to plan my weeks and to know what to build first                               |
| "Is Hylle a right name for the products from the Noroff API?"                                                            | An explanation that the API do sell different everyday products, so a general name does fit better than a niche one | Kept the name Hylle for this project                                                     |
| "Give me examples of useful tasks for this project and give me a short description for each one, for my GitHub Projects" | A list of issues with short descriptions, with dates                                                                | Created the issues on the board, set the dates and sizes and adjusted them along the way |
| "What do I do in this task?" for some of the issues                                                                      | What the task meant and what I should have done when moving it to "done"                                            | Used it to break some of the issues into steps                                           |

### Project structure

| What I asked                                                                                   | What I got                                                                                                             | How I used it                                                          |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| "How should the folder structure look like to match the brief?"                                | One folder per page (`product/`, `account/`, `cart/`, `checkout/`, `success/`) so the URLs match the brief             | Ended up using this structure                                          |
| How to organise the JavaScript                                                                 | Four folders: `api`, `utils`, `ui` and `pages`                                                                         | Kept each file small, with one job per file                            |
| "How should I organise the CSS for this project?"                                              | Five files (variables, base, layout, components, pages) imported by one `main.css`                                     | Kept all colors and spacing as variables matching my Figma style guide |
| How links can work both on Live server and on GitHub Pages (where the site is in a sub-folder) | The idea of a `data-root` attribute on `<body>` (`./` or `../`) to build relative links                                | Used this on every page                                                |
| How to name the `localStorage` keys                                                            | A shared prefix (`hylle_token`, `hylle_cart`, `hylle_last_order`) so they will not crash with other sites on localhost | Used these names                                                       |
| Git workflow: "branch per issue or per PR?", "should I write a description for every task?"    | One branch per issue, PR with `Closes #N`                                                                              | Used this for every issue                                              |

## User flow

| What I asked                                                                      | What I got                                                                                                                               | How I used it                                                                 |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| "What should the full purchase flow be like?"                                     | Feed -> product -> add to cart -> cart -> checkout -> success                                                                            | Built the pages in this order                                                 |
| "What should happen when a user who is not logged in opens the cart or checkout?" | Send them to the login page, and then send them back to the page they came from after logging in                                         | Built this redirect into my login page                                        |
| What a logged-out user should see on the product page                             | A "Log in to buy" button instead of an "Add to cart" button                                                                              | Designed it in Figma and built it                                             |
| Feedback after adding an item to the cart                                         | A toast message, updated cart count in the header                                                                                        | My own idea: change the "Add to cart" button to "Added to cart" for 2 seconds |
| "What should happen after the user checks out?"                                   | Save the order, empty the cart, and then show the order on the success page                                                              | Built the success page around this                                            |
| Empty, loading and error states                                                   | Show a loader while fetching, a clear message if the API fails, and then an empty-cart message with a button that links back to the shop | Added these to my pages and Figma design                                      |

## Design

| What I asked                                                                                                               | What I got                                                         | How I used it                                             |
| -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------- |
| "Could you give me style guide references based on a Scandi style?"                                                        | A color palette, fonts and logo suggestions                        | Built my own style guide and designed each frame in Figma |
| Figma help: number variables, scoping, text styles, effect styles, "I can't find typography", line height                  | Step by step explanations                                          | Set up my variables and styles                            |
| "None of my plugins spin, do I have to make one from scratch?"                                                             | How to draw an arc with a stroke and animate it with Smart Animate | Made my own loading spinner component                     |
| "Should I use Iphone 16 for the frame?", "Do I design all pages for desktop too?", overlays for toasts and the mobile menu | Advice on frame sizes and prototyping                              | Designed and prototypes mobile and desktop                |

## 2. Explaining JavaScript and CSS concepts

| Concept                       | What I asked                                                                                                                | How I used it                                          |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | --- |
| ES modules                    | Why `import` needs `type="module"` and the `.js` ending, and why the site must run on Live server and not as a file         | All JS files                                           |
| Promises and `async/await`    | What a promise is and why `fetch` returns one, and how `await` waits for it                                                 | Every API call                                         |
| `try/catch` and custom errors | How to catch errors from the API and show a message instead of crashing                                                     | The API client and every page that fetches             |
| `localStorage` and JSON       | Why data must be turned into a string with `JSON.stringify` and back with `JSON.parse`                                      | Login token, cart, last order                          |
| Closures                      | How a function can remember a variable from where it was created (e.g. a timer variable shared by a button's click handler) | The "Add to cart" button reset, the carousel           |
| Scope and `let` vs `const`    | Why my button never reset when a variable was not declared                                                                  | Add to cart button                                     |
| Events vs `CustomEvent`       | How one part of the website can tell another part that something did change, even without them knowing each other           | The `cart:updated` event that updates the header count |
| Event delegation              | Listening on one parent element instead of every single button by using `data-` attributes                                  | Cart quantity and remove buttons                       |
| The remainder operator `%`    | How it makes a carousel loop from the last slide to back to the first                                                       | Carousel                                               |
| `URLSearchParams`             | How to read `?id=` from the URL                                                                                             | Product Page                                           |
| Web Share API                 | `navigator.share`, and why it only works on some devices and why `AbortError` happens when you cancel                       | Share button                                           |
| `setTimeout`                  | Delaying an action e.g. resetting a button or removing a toast                                                              | Add to cart, toasts, simulated checkout                |
| DOM methods                   | `createElement`, `textContent` vs `innerHTML` (and why `textContent` is safer), `replaceChildren`                           | Rendering content                                      |     |
| Form validation               | Checking values, regular expressions for email and name, showing errors on blur and on input                                | Register, login and checkout                           |
| Accessibility attributes      | `aria-live`, `aria-invalid`, `aria-describedby`, `aria-current`, `inert`, visually hidden text                              | Forms, carousel, cart total and nav                    |
| CSS                           | Custom properties, specificity, `color-mix()`, `appearance: none`, grid vs flex, `line-clamp`, `prefers-reduced-motion`     | All CSS                                                |
| SEO                           | Meta descriptions, Open Graph tags, and what `robots.txt` are                                                               | All pages                                              |
| Validators                    | What the W3C "Info: trailing slash" note means, and what WAVE's "redundant link" and "possible heading" alerts mean         | Testing                                                |

## 3. Debugging by describing errors

I shared error messages and snippets of my code when I was troubleshooting. The AI helped me identify the root cause or typo, and I wrote and tested the fixes myself.

### Header and layout

| Problem I described                              | Cause found and fixed                                                                                                                          |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| The cart count in the header did not update      | My typos: `getUse` instead of `getUser`, `setFooteryear` instead of `setFooterYear`, and listening for `cart:update` instead of `cart:updated` |
| Nav links were underlined and too close together | I had forgotten to add the `.nav_link`rule                                                                                                     |
| The burger menu showed on desktop                | A CSS problem, fixed with a more specific selector                                                                                             |
| The breadcrumb showed list numbers               | Missing `list-style:none`                                                                                                                      |
| Screen readers did not hear the cart count       | The `aria-label` did not include the number                                                                                                    |

### HTML structure

| Problem I described                          | Cause found and fixed                                                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| index.html did not load correctly            | The viewport written as `width-device-width, initial-scale-1`                                                             |
| Images did not show                          | Asset file names had spaces                                                                                               |
| Product page was blank                       | I had loaded `feed.js` instead of `product.js`, and wrote `id="Main"` instead of `main`                                   |
| Page broke after VS Code suggested an import | VS Code had automatically added a React import. I removed it and turned off auto-import, since frameworks are not allowed |
| W3C error: `details` not allowed inside `h1` | Had turned the word "details" into a `<details>` tag                                                                      |

### Carousel and product page

| Problem I described                              | Cause found and fixed                                                                    |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Carousel did not move                            | The function closed too early, `getTo` instead of `goTo`, `producy` instead of `product` |
| Carousel text was not styled and too long        | `.carouse_text` instead of `.carousel_text`, and added `line-clamp`                      |
| Description and tags missing on the product page | I had missed those lines                                                                 |
| Reviews heading not linked correctly             | A trailing space in `"reviews-heading"`                                                  |
| Shared link from Mac broke the product id        | The shared text was glued onto the URL, so I share only the title and URL                |
| Add to cart button never changed back            | The timer variable was not declared                                                      |
| Sale price was not red                           | `price__now-sale` (one dash) instead of `price__now--sale`, found with DevTools          |
| Toast showed as plain text at the bottom         | The toast CSS was missing from my stylesheet                                             |

### Forms

| Problem I described                        | Cause found and fixed                                                                                                               |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Register request rejected by the API       | `"Content_Type"` instead of `"Content-Type"`, so the API was not able to read the body, and the request was sent to the wrong route |
| Register validation always failed          | `return ":"` instead of `return ""`                                                                                                 |
| Wrong fields turned red/green              | I added and removed `is-invalid` in the wrong places in `setFieldError`                                                             |
| Could not read the password field          | `form.nextElementSibling.password` instead of `form.elements.password`                                                              |
| Browser suggested wrong password           | `autocomplete="password"` instead of `new-password`                                                                                 |
| Login redirected to `/account/index.html`  | Wrong `data-root` value on the login page                                                                                           |
| Success message had white background       | The `--c-success-tint` variable was missing                                                                                         |
| Fields turned green after a wrong password | On a 401 I now remove the green state, clear password and focus it                                                                  |
| Checkout fields did not turn red           | Worked through a checklist of possible causes and found my mistake                                                                  |
| Country dropdown arrow was cramped         | Added `appearance:none`                                                                                                             |
| W3C errors on the country `select`         | Several options had `selected` and the first option needed an empty value                                                           |

### Cart and success page

| Problem I described                                      | Cause found and fixed                                                                                    |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Quantity buttons did nothing                             | `"decrese"` instead of `"decrease"` and `id.Number.isFinite` instead of `id, Number.isFinite`            |
| Success page did not load                                | Imports missing the `.js` ending                                                                         |
| Success page looked very crowded and the CSS did nothing | `succes` instead of `success`, `calc(var(---space-3) * -1)`, and `.order__items` missing `display: grid` |
| WAVE "possible heading" alerts                           | Changed decorative/summary `p` elements to `div`                                                         |

## 4. Placeholder text and content

| What I asked                                                                                          | What I got        | How I used it                                   |
| ----------------------------------------------------------------------------------------------------- | ----------------- | ----------------------------------------------- |
| Interface text and content (footer text, success and error messages, empty states, meta descriptions) | Suggested wording | Used it in my pages and changed it where needed |

I used AI to draft initial placeholder wording for microcopy (labels, empty states), and rewrote and adapted it to fit my brand voice. I did not create any optional pages like Terms and Conditions, so no AI text was used for those.

---

## Reflection on AI use

AI was most useful as a tutor. It helped me break the brief into small tasks, explained concepts I did not know, and helped me find my own mistakes. The most important thing I learned is that when working with code, understanding it and its purpose, is the most important factor. Many bugs were my own typos, and I had to learn DevTools better to find them.
