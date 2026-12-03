# Hylle - Online shop (Noroff Exam Project 1)

**Hylle** ("shelf" in Norwegian) is a ficitonal Scandinavian online shop selling a curated range of everyday products. The shop is responsive built with **HTML, CSS and vanilla JavaScript** based on the Noroff API v2: (https://docs.noroff.dev/docs/v2/basic/online-shop#the-online-shop-model) .

> This is a student project. No real purchases are made.

## Links

|                                 |                                                                                                                                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Live site on GitHub Pages       | https://hanaamedyan.github.io/Project_Exam1_Hana/                                                                                                                                                                                                       |
| Figma - Style Guide             | https://www.figma.com/proto/7V622LtrS4UvPpoBaIdwIc/Project-Exam--online-web-shop----Hana?node-id=77-1056&p=f&viewport=520%2C271%2C0.81&t=825O7LFPfF2Vgf5Q-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=77%3A1056&page-id=4%3A130     |
| Figma - Wireframe (Desktop)     | https://www.figma.com/proto/7V622LtrS4UvPpoBaIdwIc/Project-Exam--online-web-shop----Hana?node-id=273-3792&p=f&viewport=73%2C-1%2C0.3&t=pKIQA5BJ91iLUh4Q-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=273%3A3792&page-id=4%3A3        |
| Figma - Wireframe (Mobile)      | https://www.figma.com/proto/7V622LtrS4UvPpoBaIdwIc/Project-Exam--online-web-shop----Hana?node-id=191-1430&p=f&viewport=110%2C-2560%2C0.74&t=85XIIgamc83NMmwF-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=191%3A1430&page-id=4%3A2 |
| Project Board (GitHub Projects) | https://github.com/users/Hanaamedyan/projects/3                                                                                                                                                                                                         |
| Repository                      | https://github.com/Hanaamedyan/Project_Exam1_Hana                                                                                                                                                                                                       |

## Features

- **Product feed:** a looping banner carousel with 3 products, it also has (prev/next buttons, dots, arrow keys) and a responsive grid of 12 products
- **Product page:** images, titles, descriptions, price and discount, ratings, reviews and tags, plus a **share** button
- **Register and log in:** validates forms, with the access token saved in `localStorage``
- **Cart:** (for logged-in users): add, change quantity, remove, clear all and see total amount
- **Checkout:** delivery address form and payment method choice, then the success page
- Loading indicators, success and error messages, accessible markup (WCAG) and SEO meta tags

## Tech stack

- HTML5, CSS (custom properties, no frameworks) and vanilla JavaScript
- Noroff API v2: `GET /online-shop`, `GET /online-shop/<id>`, `POST /auth/register`, `POST /auth/login`
- Figma (design), GitHub Projects (planning), GitHub Pages (hosting)

## Project structure

```
/index.html                Product feed
/product/index.html        Specific product
/account/login.html        Log in
/account/register.html     Register
/cart/index.html           Cart
/checkout/index.html       Checkout
/success/index.html        Order confirmation
/assets/                   Logo, favicon
/css/
    main.css               Imports the files below
    variables.css          Design tokens from the Figma style guide
    base.css               Reset and base elements
    layout.css             Container, header, footer, grid and page layouts
    components.css         Buttons, forms, cards, alerts, loader, carousel, stepper...
    pages.css              Page-specific styles
/js/
    api/                   contants.js, client.js (fetch wrapper), products.js, auth.js
    utils/                 storage, cart, format, validation, url, guard, dom helpers
    ui/                    header, carousel, productCard, rating, loader, messages
    pages/                 One script per page (feed, product, loging, register, cart, checkout, success)
```

## Run locally

The JavaScript uses ES modules, so the site must be served over `https://` and not opened as a file.

1. Clone the repo: `https://github.com/Hanaamedyan/Project_Exam1_Hana``
2. Open the folder in VS Code
3. Right-click `index.html`and choose the option **Open with Live Server**

## Test account

Registration for this fictional online shop needs a `@stud.noroff.no` email. The name may only contain letters, numbers and underscore `_`, and the password must be at least 8 characters.

## Testing

- **W3C Markup Validator:** All of the 7 pages has been tested with no errors or warnings
- **WAVE:** No errors or warnings. The remaining "redunant link" alerts are intentional (the product card image link is hidden from keyboard and screen readers)
- **Lighthouse:** Tested for mobile and desktop - Accessibility, Best Practices and SEO over 90
- **Manual:** Full purchase flow, Chrome and Safari, plus an iPhone

## Credits

- Product data and images: Noroff API
- Fonts: [Manrope] - (https://fonts.google.com/specimen/Manrope) and [Inter] - (https://fonts.google.com/specimen/Inter) (Google Fonts)
- AI use is documented in [AI_LOG.md] (./AI_LOG.md)
