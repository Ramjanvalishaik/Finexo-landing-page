# Finexo-landing page

A static, responsive marketing website template for a financial or cryptocurrency-focused company.

## Overview

This project contains a multi-page HTML website built with Bootstrap 4 and custom CSS. It includes pages for home, about, services, team, and why-us sections. The design is intended for showcasing a finance or crypto service, with animated sliders, testimonial carousel, team profiles, and a contact/info footer.

## Files and Structure

- `index.html` - Main homepage with hero slider, services, about section, why-us features, team, client testimonials, and footer.
- `about.html` - About page template for company information.
- `service.html` - Services page template to describe available offerings.
- `team.html` - Team page template with team member profiles.
- `why.html` - Why Us page template to explain advantages and differentiators.

- `css/bootstrap.css` - Bootstrap framework styles.
- `css/font-awesome.min.css` - Font Awesome icon set.
- `css/style.css` - Custom site styles.
- `css/responsive.css` - Responsive layout adjustments.
- `css/style.scss` - Sass source file for custom styles.

- `js/jquery-3.4.1.min.js` - jQuery library.
- `js/bootstrap.js` - Bootstrap JavaScript.
- `js/custom.js` - Custom JavaScript for the homepage functionality.

- `images/` - Assets used by the template, such as icons, hero images, team photos, and client graphics.
- `fonts/` - Font assets used by the template.

## Dependencies

This project is built with static frontend assets and depends on:

- Bootstrap 4 CSS and JS
- jQuery 3.4.1
- Font Awesome icons
- Owl Carousel 2 (loaded from CDN)
- Google Maps JavaScript API (for the optional map integration)

## How to Run Locally

1. Open the project folder in your code editor.
2. Open `index.html` in a browser directly.
3. For best results, use a local web server if your browser blocks local file requests for scripts or fonts.

### Optional local server examples

- VS Code Live Server extension
- Python 3:
  ```powershell
  python -m http.server 8000
  ```
- Node.js `http-server`:
  ```powershell
  npx http-server .
  ```

Then browse to `http://localhost:8000`.

## Customization

To adapt this template for your own site:

- Edit the page titles, text, and links in the HTML files.
- Replace template images in the `images/` folder.
- Update colors, spacing, and typography in `css/style.css`.
- Adjust responsive behavior in `css/responsive.css`.
- Modify `js/custom.js` if you need a different carousel or footer behavior.

## Notes

- This project is a static frontend template and does not include backend logic.
- The login link in the navigation is currently a placeholder.
- The email subscription form is not connected to a backend service.
- The Google Maps API key is present in `index.html`; replace it with your own key before production use.

## Recommended Improvements

- Add real content and remove placeholder Lorem Ipsum text.
- Hook the contact/subscription form to a backend or email service.
- Replace the example Google Maps API key with a secure one.
- Optimize images for production performance.

---

Enjoy customizing your Finexo website template!
