# Rofunwa The Baker (WEDE5020 POE)

Website for Rofunwa The Baker, a small bakery selling bread, pastries and cakes.

## Pages
index.html, about.html, products.html, enquiry.html, contact.html

## Part 2: Designing the visuals, CSS styling and responsive design

### External stylesheet
All pages link to `css/styles.css`. The file is split into six commented sections: reset, base style, typography, layout, visual styles and responsive design.

### Base style
- A CSS reset removes browser default margins and sets `box-sizing: border-box`.
- Colours, spacing and radius are stored as CSS variables in `:root`, so the colour scheme is changed in one place.
- Georgia is used for headings and Segoe UI for body text. Base font size is 1rem with a 1.6 line height.

### Typography
Heading sizes follow a 1.25 scale (1.25rem, 1.95rem, 2.44rem). `font-family`, `font-size`, `font-weight`, `line-height` and `letter-spacing` are used. Paragraphs are limited to 65 characters wide for readability.

### Layout
- Flexbox: header, navigation and footer.
- CSS Grid: hero section, product cards, about page, and the contact page using `grid-template-areas`.

### Visual styles
`color`, `background-color`, `border` and `box-shadow` style the cards and buttons. The pseudo-classes `:hover`, `:focus` and `:active` are used on links, buttons, cards and form fields.

### Responsive design
| Breakpoint | Width | Changes |
|---|---|---|
| Desktop | above 62em (992px) | 3-column cards, 2-column hero and about |
| Tablet | 62em and below | 2-column cards, single-column about page, smaller headings |
| Mobile | 40em (640px) and below | single column everywhere, stacked navigation, smaller headings |

- Relative units: `rem` and `em` for fonts, spacing and breakpoints, `%` and `vw` for widths.
- Responsive images: the home page uses the `picture` element with different hero images per screen size. Product images use `srcset` and `sizes`.
- Developer tools: the site was tested in Chrome/Edge DevTools device mode.

### Screenshot evidence
Add your own screenshots here (take them with DevTools device mode, then upload to a `screenshots` folder):
- Desktop (1440px): `screenshots/desktop.png`
- Tablet (iPad, 820px): `screenshots/tablet.png`
- Mobile (iPhone, 390px): `screenshots/mobile.png`

## Changelog
| Date | File | Change | Reason |
|---|---|---|---|
| (date) | css/styles.css | Created the external stylesheet and linked it on every page | Part 2 requirement |
| (date) | all pages | Added responsive layout, breakpoints and responsive images | Part 2 requirement |
| (date) | (file) | (Describe each change you made after Part 1 feedback) | (Lecturer's feedback point) |

## References
- MDN Web Docs (2024) CSS: Cascading Style Sheets. Available at: https://developer.mozilla.org/en-US/docs/Web/CSS
- MDN Web Docs (2024) Responsive images. Available at: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_images
- W3C (2024) Web Content Accessibility Guidelines. Available at: https://www.w3.org/WAI/standards-guidelines/wcag/
