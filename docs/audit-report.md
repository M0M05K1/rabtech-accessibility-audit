# Accessibility Baseline Audit: jamb.gov.ng

**Auditor:** M0M05K1
**Date:** 22 December 2026
**Site audited:** https://jamb.gov.ng/ (homepage)
**Worksheet:** [accessibility-audit.csv](accessibility-audit.csv)

## 1. Summary

I audited the homepage of the Joint Admissions and Matriculation Board (JAMB) website using Lighthouse and a keyboard-only navigation pass. I documented five issues, covering accessibility, code quality and security configuration. The most urgent is that four JavaScript libraries are blocked by the site's own Content Security Policy, which can break interactive features such as the carousels for every user.

## 2. Method

1. **Lighthouse (Chrome DevTools):** run in an Incognito window so extensions would not affect results. Mode: Navigation. Device: Desktop. Categories: Performance, Accessibility, Best Practices, SEO.
2. **Keyboard-only pass:** navigated the homepage using only `Tab`, `Shift + Tab`, `Enter` and the arrow keys, checking focus visibility, focus order, menu operation and carousel controls.
3. **Evidence:** screenshots saved in the `screenshots/` folder and referenced by file name in the worksheet.

## 3. Lighthouse scores (Desktop)

| Category | Score |
|---|---|
| Performance | 59 |
| Accessibility | 87 |
| Best Practices | 92 |
| SEO | 92 |

Evidence: `screenshots/lighthouse-desktop-scores.png`

Note: scores vary between runs. An earlier run gave 57 / 89 / 92 / 100. The second run is used throughout this report so that all evidence matches. The SEO drop was caused by a `robots.txt` fetch timeout, which looks like a network glitch, so it is not counted as an issue.

## 4. Findings

Issues are listed in recommended remediation order.

| Priority | ID | Issue | Standard | Severity |
|---|---|---|---|---|
| 1 | WEB-005 | Scripts blocked by Content Security Policy | Architecture / code quality | High |
| 2 | WEB-001 | Carousel arrow buttons have no accessible name | WCAG 4.1.2 | High |
| 3 | WEB-002 | Low colour contrast on section labels | WCAG 1.4.3 | High |
| 4 | WEB-003 | Footer heading levels skipped | WCAG 2.4.6 | Medium |
| 5 | WEB-004 | Pagination dots too small and too close together | WCAG 2.5.8 | Medium |

### WEB-001: Carousel arrow buttons have no accessible name
- **Where:** `button.carousel-control-prev` and `button.carousel-control-next`.
- **Evidence:** `screenshots/WEB-001-buttons.png`
- **Impact:** screen readers announce only "button", so users cannot tell the controls move the slideshow.
- **Fix:** add `aria-label="Previous slide"` and `aria-label="Next slide"`.

### WEB-002: Low colour contrast on section labels
- **Where:** `span.hx-eyebrow` labels such as "STEP-BY-STEP" and "STAY INFORMED".
- **Evidence:** `screenshots/WEB-002-contrast.png`
- **Impact:** people with low vision, or anyone reading in bright light, struggle to read the labels. WCAG requires 4.5:1 for normal text.
- **Fix:** darken the label text colour or lighten its background until it passes 4.5:1.

### WEB-003: Footer heading levels skipped
- **Where:** `h5.footer-title` ("Quick Links").
- **Evidence:** `screenshots/WEB-003-headings.png`
- **Impact:** screen reader users who navigate by headings get a confusing page structure.
- **Fix:** use the correct next heading level and keep the look with CSS.

### WEB-004: Pagination dots too small and too close together
- **Where:** `span.swiper-pagination-bullet` under the carousel.
- **Evidence:** `screenshots/WEB-004-touch-targets.png`
- **Impact:** people with motor impairments, or anyone tapping on a phone, can easily hit the wrong dot.
- **Fix:** make each target at least 24 by 24 CSS pixels, or increase the spacing.

### WEB-005: Scripts blocked by Content Security Policy
- **Where:** homepage script loading.
- **Evidence:** `screenshots/WEB-005-lighthouse-console.png`, `screenshots/WEB-005-console-errors.png`
- **What happens:** the console reports that jQuery (googleapis.com) and Bootstrap, Swiper and Lightbox (cdnjs.cloudflare.com) violate the page's `script-src` policy, and the browser blocks them.
- **Impact:** interactive features such as the carousel and image viewer may not work properly for any user, including keyboard and screen reader users.
- **Fix:** serve the libraries from an allowed source (the site itself or `cdn.jsdelivr.net`), or add the needed domains to `script-src` without loosening the policy more than necessary.

## 5. Keyboard-only pass: additional observations

These were found manually and are not separate worksheet rows.

- **No skip link seen.** The first `Tab` stop was the "About" menu link, so keyboard users must tab through the whole menu on every page (relates to WCAG 2.4.1 Bypass Blocks).
- **Weak focus visibility on carousel controls.** The previous and next arrows were hard to identify when focused.
- **Long, unclear focus path in the "Our management" carousel.** Focus moved through the pagination dots one at a time before reaching the arrows. It was not a true keyboard trap, because focus did eventually move on, but it was disorienting without a clear focus indicator (relates to WCAG 2.4.3 Focus Order).

## 6. Limitations

- Only the homepage was audited, on Desktop, in a single session.
- Lighthouse and a short manual pass catch only part of the possible issues. No screen reader testing was done.
- The cause of the carousel behaviour is an inference from the console errors and has not been confirmed in the site's source code.
