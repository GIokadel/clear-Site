---
name: clean-html-template
description: >-
  Sanitize and prepare an HTML site template for deployment. Replaces phone
  numbers, addresses, emails, and site names with placeholders. Fixes
  navigation, removes external links, configures forms, and adds footer
  rights. Use when the user asks to clean, sanitize, or prepare an HTML
  template, or mentions /clean-html-template.
---

# Clean HTML Template

Sanitize a downloaded or purchased HTML template so it is ready for deployment with placeholder data and correct internal structure.

## Workflow

Copy this checklist and track progress:

```
Task Progress:
- [ ] Step 1: Read the target HTML file
- [ ] Step 2: Replace contact information placeholders
- [ ] Step 3: Fix navigation menu to match page sections
- [ ] Step 4: Remove external links
- [ ] Step 5: Fix empty anchor links
- [ ] Step 6: Create or configure contact form
- [ ] Step 7: Add footer rights
- [ ] Step 8: Final validation
```

---

## Step 1: Read the target HTML file

Read the entire HTML file the user provides. Identify:

- All phone numbers (any format: `+1 234 567 890`, `(123) 456-7890`, etc.)
- All email addresses
- All physical/street addresses
- The site/brand name (appears in `<title>`, navbar brand, footer, headings, etc.)
- All `<section>` or major block elements with their `id` attributes
- All `<a>` tags and their `href` values
- All `<form>` elements
- All `<button>` elements
- Footer content

---

## Step 2: Replace contact information placeholders

Perform the following replacements throughout the entire file:

| Original content | Replacement |
|---|---|
| Any phone number | `+nomer@k` |
| Any physical/street address | `@dresok` |
| Any email address | `site@support.com` |
| Site/brand/company name | `site` |
| `<title>` inner text | `site` |

**Rules:**
- Catch ALL phone number formats: international (`+XXX...`), parenthesized area codes, dashed, dotted, spaced
- Catch ALL email patterns: `mailto:` hrefs and visible text
- Replace the brand/company name everywhere it appears: navbar, headings, footer, copyright, meta tags, alt attributes
- For `<title>`, set it to exactly: `<title>site</title>`
- **Replace ALL logos** (SVG inline logos, `<img>` logo images, icon fonts used as logos) with plain text `site`. The site must not contain any graphical logo — only the word `site` as text. Replace the logo element (e.g., `<svg>`, `<img>`) with a simple text link: `<a href="index.html">site</a>`, keeping the parent wrapper's CSS classes intact. Do this in the header, footer, mobile nav, and anywhere else a logo appears.
- **Remove ALL partner/client logo sections entirely.** Any section that displays a row/grid/ticker of partner logos, client logos, brand logos, or "trusted by" / "our partners" / "our clients" blocks must be completely deleted from the HTML (the entire `<section>` or wrapper `<div>`). These contain third-party brand assets from the original template that cannot be reused. This includes: partner tickers, logo carousels, "trusted by" grids, client logo bars, and any similar block whose sole purpose is to show external company logos.

---

## Step 3: Fix navigation menu to match page sections

1. Scan the HTML for all major content blocks/sections (look for `<section>`, `<div>` with meaningful `id`, or large structural blocks)
2. Assign a clear `id` to each section if it does not already have one. Use lowercase, hyphenated names (e.g., `home`, `about`, `services`, `projects`, `contact`)
3. Rebuild the navigation `<ul>`/`<li>` menu so that:
   - There is exactly **one menu item per major section**
   - Each `<a>` in the menu has `href="#section-id"` pointing to the corresponding section
   - Menu labels are short, clear English words matching the section purpose (e.g., Home, About, Services, Projects, Contact)

**Example** for a page with 5 sections:

```html
<ul>
  <li><a href="#home">Home</a></li>
  <li><a href="#about">About</a></li>
  <li><a href="#services">Services</a></li>
  <li><a href="#projects">Projects</a></li>
  <li><a href="#contact">Contact</a></li>
</ul>
```

Keep all existing CSS classes on the `<ul>`, `<li>`, and `<a>` elements.

**CSS selector compatibility:**
- After rebuilding the nav, check the site's CSS file for selectors targeting the original nav element types (e.g., `.menu-item > button`, `.menu-item > a`).
- If the original nav used `<button>` elements and the CSS targets `> button`, add matching selectors for `> a` in the CSS so the new `<a>` links inherit the same styles (padding, font, border-radius, hover states, etc.).
- Do this for both desktop nav and mobile nav selectors.

**Footer navigation:**
- When the footer has its own navigation (separate from the header nav), also update its links to point to page sections
- **Preserve the original number of column wrapper elements** (e.g., `div` containers) to match the CSS grid/flex layout. Distribute the new links across the same number of wrappers. If the CSS has `grid-template-columns: repeat(3, 1fr)`, keep 3 wrapper divs.
- Keep footer nav `<p>` title elements and their CSS classes intact

---

## Step 4: Remove external links

Remove or neutralize every `<a>` tag whose `href` points to an external domain.

**External link** = any `href` starting with `http://` or `https://` that goes to a different site.

**How to handle:**
- If the `<a>` wraps important visible content (text, image), keep the content but remove the `<a>` tag wrapper (unwrap it)
- If the `<a>` is purely a link with no essential content, remove it entirely
- Do NOT remove internal anchors (`#section`), relative paths, or `mailto:` links

---

## Step 5: Fix empty anchor links

Find every `<a href="#">` in the file and replace `#` with a meaningful internal anchor.

**Rules:**
- Point each empty link to the most contextually appropriate section `id` on the page
- For links in the header/nav area, point to corresponding sections
- For links in a "services" block, point to `#services`; for "about" blocks, point to `#about`, etc.
- For generic CTA buttons ("Learn More", "Get Started", "Read More"), point to the most relevant section

**Exceptions — do NOT modify these links:**
- `<a href="Cookie-Policy.html">` — keep as is
- `<a href="Privacy-Policy.html">` — keep as is
- `<a href="Terms-and-conditions.html">` — keep as is
- `<a href="Terms-of-use.html">` — keep as is

These policy page links must remain unchanged regardless of their text content.

---

## Step 6: Create or configure contact form

### If a `<form>` already exists
Set every `<form>` element to:

```html
<form action="contact-form.php" method="post">
```

Remove any other `action` or `method` attributes and replace them with the above.

### If NO `<form>` exists — create one

The page must have a contact form. Build it in the contact/CTA section of the page by following these steps:

1. **Analyze the site's design system** — read the CSS file to identify:
   - CSS custom properties (colors, fonts, border-radius, spacing)
   - Button styles (classes like `.btn`, `.btn--cta`, padding, border-radius)
   - Container/card styles (background, border-radius, padding)
   - Responsive breakpoints used in the template

2. **Place the form in the contact/CTA section.** Keep the section heading and any descriptive text.
   - **If the section has an image/illustration — KEEP IT.** Place the form inside the content column (e.g., below the heading) and leave the image in its own column/figure. Do NOT remove or replace images.
   - If the section has no image, the form can take the full width or replace a CTA button area.

3. **Form fields** — include at minimum:
   - Name (`<input type="text" name="name" required>`)
   - Email (`<input type="email" name="email" required>`)
   - Phone (`<input type="tel" name="phone">`)
   - Message (`<textarea name="message" required>`)
   - Submit button using the site's existing button classes

4. **Form attributes** — always set:

```html
<form action="contact-form.php" method="post">
```

5. **CSS for form inputs** — add styles to the site's CSS file that match the existing design:
   - Use the site's CSS variables for colors, fonts, border-radius
   - Inputs: full width, padded, rounded border matching site style, focus state using the site's accent color
   - Textarea: resizable vertically, min-height ~100px
   - Submit button: full width, centered, using the site's existing `.btn` classes
   - Responsive: adjust padding/font-size at the same breakpoints the site uses

Example CSS pattern (adapt to match each site's variables):

```css
.contact-form { display: flex; flex-direction: column; gap: 12px; }
.contact-form__input {
  width: 100%;
  padding: 14px 18px;
  font-family: var(--ff-body);
  font-size: 14px;
  color: var(--color-primary);
  background: var(--color-white);
  border: 1px solid var(--color-gray-200);
  border-radius: 12px;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}
.contact-form__input:focus {
  border-color: var(--accent-color);
  box-shadow: 0 0 0 3px rgba(accent, 0.1);
}
.contact-form__textarea { resize: vertical; min-height: 100px; }
.contact-form__submit { width: 100%; justify-content: center; }
```

### Buttons
Set every `<button>` element to have `type="submit"`:

```html
<button type="submit" ...>
```

Also find any `<input type="button">` or `<input>` without a type inside forms and change them to `type="submit"`.

---

## Step 7: Add footer rights

### Remove animation classes from footer
Remove JS animation/reveal classes from the `<footer>` element itself. These classes (e.g., `js-reveal`, `js-animate`, `wow`, `aos-init`, `scroll-reveal`, `gsap-hidden`, `sr-only-anim`) cause the footer to be initially hidden via `opacity: 0` and rely on scroll-triggered JS to reveal it. For the last element on a page this often fails because:
- Multiple GSAP `from()` tweens can conflict and lock the footer invisible
- Smooth-scroll libraries (Lenis, Locomotive) may miscalculate scroll bounds
- The ScrollTrigger threshold may never be reached

**Only strip these classes from the `<footer>` tag itself** — do not alter classes on inner footer children or other page sections.

### Copyright line
Add or replace the copyright/rights block in the `<footer>` with:

```html
<p>&copy; 2025 site. All rights reserved.</p>
```

If a similar copyright line already exists, replace it. If none exists, add it at the bottom of the `<footer>`.

Use the current year at the time of execution.

### Policy links (mandatory)
The footer **must** contain links to all 4 policy pages. Add them in the footer bottom area (near the copyright line), using whatever CSS class already exists for footer links (e.g., a privacy link class). If the footer already has some policy links, keep them and add any missing ones.

Required links:

```html
<a href="Cookie-Policy.html">Cookie Policy</a>
<a href="Privacy-Policy.html">Privacy Policy</a>
<a href="Terms-and-conditions.html">Terms and Conditions</a>
<a href="Terms-of-use.html">Terms of Use</a>
```

**Rules:**
- Keep the exact `href` values above — do not modify filenames
- Use English labels as shown
- Place them together in the footer bottom/copyright area
- Remove any unrelated "credits" or third-party attribution links that were in the same area

---

## Step 8: Final validation

After all changes, verify:

1. **No phone numbers remain** other than `+nomer@k`
2. **No real email addresses remain** other than `site@support.com`
3. **No real addresses remain** other than `@dresok`
4. **No external links** (`http://` or `https://` to other domains) remain in `<a>` tags
5. **No empty anchors** (`href="#"`) remain (except the 4 policy page links listed above)
6. **Navigation menu** has one item per section with correct anchor links
7. **Contact form** exists on the page with fields: name, email, phone, message, submit button
8. **All forms** have `action="contact-form.php" method="post"`
9. **All buttons** have `type="submit"`
10. **Footer** contains the copyright line
11. **Footer** contains all 4 policy links (`Cookie-Policy.html`, `Privacy-Policy.html`, `Terms-and-conditions.html`, `Terms-of-use.html`)
12. **Footer** has no JS animation classes (`js-reveal`, `wow`, `aos-init`, etc.) on the `<footer>` tag
13. **Footer nav** preserves the original number of column wrappers (matches CSS grid)
14. **`<title>`** is set to `site`
15. **No graphical logos** remain — all logos (SVG, `<img>`, icon fonts) replaced with plain text `site`
16. **No partner/client logo sections** remain — all "trusted by", partner grids, logo tickers, and client logo blocks are fully removed from HTML

If any check fails, fix it before finishing.
