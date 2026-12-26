# MYC Tech Solutions website

The site for `https://myctech.co.tz`. Plain HTML, CSS and JavaScript: no framework, no build step, no backend. Edit a file, push it, and the site updates.

```
index.html          the home page
hr-portal/          the MYC HR Portal page (adverts link here)
privacy/            the privacy policy
css/styles.css      colours, fonts and layout (colours are at the top)
js/main.js          phone menu, scroll movement, footer year
assets/             images, fonts, favicon, link-preview image
CNAME               tells GitHub Pages the domain (myctech.co.tz)
```

To look at the site on your own computer, open a terminal in this folder, run the line below, then visit `http://localhost:8000`.

```bash
python3 -m http.server 8000
```

## Images

Every image slot shows a tinted box with its file name until the file exists. Save each image as WebP with exactly the name below and it appears; nothing in the code needs to change.

| File | Suggested size | Where it shows |
|---|---|---|
| `assets/hero-laptop.webp` | 1600 x 1000 | Hero, inside the browser frame |
| `assets/hero-phone.webp` | 600 x 1300 | Hero, inside the phone |
| `assets/service-1.webp` | 1200 x 900 | The first "What we build" card |
| `assets/work-hr.webp` | 2000 x 1125 | Selected work, first project (MYC HR Portal, full size) |
| `assets/work-erp.webp` | 2000 x 1125 | Selected work, second project (MYC ERP, smaller) |
| `assets/hr-dashboard.webp` | 1600 x 1000 | HR Portal page, inside the browser frame |
| `assets/hr-phone.webp` | 600 x 1300 | HR Portal page, inside the phone |
| `assets/hr-returns.webp` | about 1660 wide | HR Portal page, payroll returns |

- Use demo data only. No real staff names, client names, banks, mobile money brands or figures.
- MYC HR Portal is the main product: it leads the hero, the first service card and Selected work.
- Keep each file under about 80 KB so the whole page stays under 800 KB.
- Images fill their box from the top left and are cropped if the shape differs, so keep the important part of a screenshot towards the top left.
- The service cards put white text over the top of the image. A dark fade is applied automatically so the text stays readable.
- The other three service cards use an icon drawn in `index.html` (`<svg class="card__icon">`), so they need no image file. To use a screenshot on one instead, replace its `<svg>` with the `<div class="shot">` block from the first card and change the file name.

## Changing text

Open `index.html`. Each section starts with a comment such as `<!-- ============ Hero ============ -->`. Change the words between the tags and leave the tags alone.

- The page title and the description shown in search results and link previews are near the top, in `<title>`, `<meta name="description">` and the `og:` lines.
- The headline also appears in `assets/og-image.png`, the picture shown when the link is shared. If you change the headline, that picture needs remaking.

## Adding a page for another product

Copy the `hr-portal` folder, rename it, and change the words, images and the address in the `canonical` and `og:url` lines. Then link to it from the menu and footer. The header and footer are repeated in every page, so a change to one must be made in all of them.

## Privacy policy

`privacy/index.html` says the site sets no cookies and has no visitor tracking or forms. Before adding a Meta Pixel, Google Analytics, a contact form or a new service that handles personal information, update that page and its date.

## Adding a service card

In the "What we build" section, copy one whole `<li class="card ...">` block and change its title, line, chip text and picture or icon.

On desktop the cards sit in rows of two: one `card--wide` and one `card--narrow`. Add cards in pairs, or the last row will have a gap.

## Adding a project

In the "Selected work" section, copy one whole block from `<article class="project" data-reveal>` to its closing `</article>`, paste it after the last project, then change:

1. the image file name, in both the `shot__name` line and the `src` of the `<img>`
2. the `alt` text, which describes the image for people who cannot see it
3. the title in `<h3>`
4. the year and the category in the two `<span>` tags

The main product uses `<article class="project">` and shows at full size. For the others, use `<article class="project project--small">`.

Do not name a client without their written permission.

## Adding a question

In the FAQ section, copy one `<details class="faq__item">` block and change the question in `<summary>` and the answer in `<p>`.

## Changing colours or fonts

All colours are custom properties at the top of `css/styles.css`. Change a value there and it changes everywhere.

Fonts are self-hosted in `assets/fonts/`: Anton for headlines and Inter for everything else. Both are under the SIL Open Font License.

## Deploying to GitHub Pages

The domain's email runs on Zoho Mail. **Do not edit or delete any `MX` or `TXT` record at the registrar.** Deployment only adds web records.

1. Create a repository on GitHub and push this folder to its `main` branch. On the free plan the repository must be public.
2. In the repository, open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Under "Custom domain", enter `myctech.co.tz` and save. The `CNAME` file in this folder already holds the same value.
4. At the domain registrar, add the records GitHub lists for a custom domain: `A` records for the root domain and a `CNAME` record for `www` pointing to `<your-github-username>.github.io`. Take the exact `A` record values from GitHub's page "Managing a custom domain for your GitHub Pages site", not from memory.
5. Wait for DNS to update (this can take up to a day), then tick "Enforce HTTPS" in the Pages settings.
6. Check that `https://myctech.co.tz` and `https://www.myctech.co.tz` both load, and send and receive a test email to confirm email still works.

After that, every push to `main` updates the live site within a minute or two.

## Before going live

- [ ] FAQ answers read and approved by Charles
- [ ] Both contact routes tested on a real phone: WhatsApp opens a chat, the email link opens a draft
- [ ] Page checked at phone, tablet and desktop widths
