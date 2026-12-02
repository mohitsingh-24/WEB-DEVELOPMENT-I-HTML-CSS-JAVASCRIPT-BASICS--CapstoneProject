# LearnSphere — Online Learning Platform

**Web Dev I Lab Assignment 5: Capstone – Responsive Website Project**

## Project Theme
**Online Learning Platform** — A clean, responsive landing page built exclusively with **HTML5** and **CSS3** (no JavaScript) for a first-semester web development capstone project.

## Sections Implemented
1. **Header & Navigation (`<header>`, `<nav>`)**: Brand SVG logo, internal anchor links (`Courses`, `Testimonials`, `Pricing`, `Contact`), a `Start Free` call-to-action button, and an accessible `Skip to main content` link.
2. **Hero Banner (`<section class="hero">`)**: Headline, tagline, primary/secondary CTA buttons, platform highlights, custom SVG illustration, and a `@keyframes fadeSlideUp` entrance animation.
3. **Popular Courses (`#courses`)**:
   - **Category Sidebar (`<aside>`)**: Visual-only category filter links and a beginner highlight card.
   - **Course Grid (`<article>` cards)**: 6 responsive course cards with custom SVG banners, category badges, duration/level metadata, pricing, and `Enroll Now` buttons.
4. **Student Testimonials (`#testimonials`)**: 3 student review `<article>` cards with star ratings, quotes, and avatar initials.
5. **Pricing Plans (`#pricing`)**: 3-tier pricing grid (`Free Starter`, `Pro Learner` featured plan, and `Campus Team`) with feature checklists.
6. **Contact / Inquiry Form (`#contact`)**: Accessible HTML5 `<form>` with `<label>` elements, `required` validation, placeholders, a course `<select>` dropdown, and `<textarea>`.
7. **Footer (`<footer>`)**: Brand summary, quick links, SVG social icons, and copyright notice.

## Layout Techniques & Breakpoints
- **CSS Variables (`:root`)**: Centralized colors, fonts (`Plus Jakarta Sans` & `Inter`), spacing (`rem`), border radii, and shadows.
- **Flexbox**: Used for the header, navigation, course card footers, and footer layout.
- **CSS Grid**: Used for the hero layout, sidebar + courses layout, 3-column course/testimonial/pricing grids, and contact section.
- **Breakpoints**:
  - **Desktop (`> 1024px`)**: Full multi-column grids and sidebar + 3-column course grid.
  - **Tablet (`<= 1024px`)**: Sidebar stacks above a 2-column course grid.
  - **Mobile / Small Tablet (`<= 768px`)**: Stacked header/navigation and single-column grids across all sections.
  - **Small Mobile (`<= 480px`)**: Compact padding, stacked hero CTA buttons, and scaled typography.

## How to Open & View Locally
1. Open the project folder (`HTML CapstoneProject`).
2. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Firefox), or use VS Code's **Live Server** extension.
3. Resize the browser window or use DevTools (`F12` → Toggle Device Toolbar) to test desktop, tablet, and mobile responsiveness.

## GitHub Submission Checklist
- Repository name format: `WEB-DEVELOPMENT-I-HTML-CSS-JAVASCRIPT-BASICS--CapstoneProject`
