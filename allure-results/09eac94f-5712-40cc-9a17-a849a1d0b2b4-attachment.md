# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: home.spec.ts >> Phantasm Home Page Full Test
- Location: tests\home.spec.ts:3:5

# Error details

```
Error: page.screenshot: Target page, context or browser has been closed
Call log:
  - taking page screenshot

```

# Test source

```ts
  1   | import { test, expect } from '@playwright/test';
  2   | 
  3   | test('Phantasm Home Page Full Test', async ({ page }) => {
  4   |   // Helper for consistent screenshots with aggressive loading waits
  5   |   const takeScreenshot = async (name: string) => {
  6   |     // Wait for the page to be fully loaded (using user's preferred shorter timeouts)
  7   |     await page.waitForLoadState('load', { timeout: 3000 }).catch(() => { });
  8   |     await page.waitForLoadState('domcontentloaded', { timeout: 1000 }).catch(() => { });
  9   | 
  10  |     // Custom check to wait for any visible loaders/spinners to disappear
  11  |     await page.evaluate(async () => {
  12  |       const isVisible = (el: HTMLElement) => !!(el.offsetWidth || el.offsetHeight || el.getClientRects().length);
  13  |       const startTime = Date.now();
  14  |       // Wait up to 2 seconds for loaders to vanish
  15  |       while (Date.now() - startTime < 2000) {
  16  |         const loaders = Array.from(document.querySelectorAll('*')).filter(el => {
  17  |           const cls = typeof (el as any).className === 'string' ? (el as any).className : '';
  18  |           return (cls.toLowerCase().includes('loader') || cls.toLowerCase().includes('spinner') || cls.toLowerCase().includes('preloader')) && isVisible(el as HTMLElement);
  19  |         });
  20  |         if (loaders.length === 0) break;
  21  |         await new Promise(r => setTimeout(r, 500));
  22  |       }
  23  |     });
  24  | 
  25  |     // Final settle wait for animations
  26  |     await page.waitForTimeout(300);
  27  | 
  28  |     // Attempt to close annoying third-party popups like Facebook login wall before screenshot
  29  |     if (page.url().includes('facebook.com')) {
  30  |       const fbClose = page.locator('[aria-label="Close"], [aria-label="close"]').first();
  31  |       if (await fbClose.count() > 0) {
  32  |         await fbClose.click().catch(() => { });
  33  |         await page.waitForTimeout(500);
  34  |       }
  35  |     }
  36  | 
> 37  |     await page.screenshot({ path: `test-results/${name}.png`, fullPage: false });
      |                ^ Error: page.screenshot: Target page, context or browser has been closed
  38  |   };
  39  | 
  40  |   // Helper to go back home reliably
  41  |   const goToHome = async () => {
  42  |     await page.goto('https://phantasm.in');
  43  |     await page.waitForLoadState('load', { timeout: 3000 }).catch(() => { });
  44  |     await page.waitForLoadState('domcontentloaded', { timeout: 1000 }).catch(() => { });
  45  |     await page.waitForTimeout(300);
  46  |   };
  47  | 
  48  |   // ─── Navigate & verify URL ───────────────────────────────────────────────
  49  |   await page.goto('https://phantasm.in');
  50  |   await expect(page).toHaveURL(/phantasm\.in/);
  51  |   await takeScreenshot('home-01-landing');
  52  | 
  53  |   // ─── Header: About Us ────────────────────────────────────────────────────
  54  |   const aboutUsNav = page.locator('nav a, header a').filter({ hasText: /^About Us$/i }).first();
  55  |   await aboutUsNav.click();
  56  |   await takeScreenshot('home-02-about-us-nav');
  57  |   await goToHome();
  58  | 
  59  |   // ─── Header: Services hover ───────────────────────────────────────────────
  60  |   const servicesNav = page.locator('nav a, header a').filter({ hasText: /^Services$/i }).first();
  61  |   await servicesNav.hover();
  62  |   await page.waitForTimeout(300);
  63  | 
  64  |   await expect(page.locator('text=Web Development').first()).toBeVisible();
  65  |   await expect(page.locator('text=App Development').first()).toBeVisible();
  66  |   await expect(page.locator('text=Graphic Designing').first()).toBeVisible();
  67  |   await expect(page.locator('text=Video Editing').first()).toBeVisible();
  68  |   await expect(page.locator('text=Digital Marketing').first()).toBeVisible();
  69  |   await expect(page.locator('text=SEO').first()).toBeVisible();
  70  |   await takeScreenshot('home-03-services-hover');
  71  | 
  72  |   await servicesNav.click();
  73  |   await takeScreenshot('home-04-services-page');
  74  |   await goToHome();
  75  | 
  76  |   // ─── Header: Case Studies ────────────────────────────────────────────────
  77  |   const caseStudiesNav = page.locator('nav a, header a').filter({ hasText: /^Case Studies$/i }).first();
  78  |   await caseStudiesNav.click();
  79  |   await takeScreenshot('home-05-case-studies');
  80  |   await goToHome();
  81  | 
  82  |   // ─── Header: Blogs ───────────────────────────────────────────────────────
  83  |   const blogsNav = page.locator('nav a, header a').filter({ hasText: /^Blogs$/i }).first();
  84  |   await blogsNav.click();
  85  |   await takeScreenshot('home-06-blogs');
  86  |   await goToHome();
  87  | 
  88  |   // ─── Header: Careers ─────────────────────────────────────────────────────
  89  |   const careersNav = page.locator('nav a, header a').filter({ hasText: /^Careers$/i }).first();
  90  |   await careersNav.click();
  91  |   await takeScreenshot('home-07-careers');
  92  |   await goToHome();
  93  | 
  94  |   // ─── Header: Contact Us ──────────────────────────────────────────────────
  95  |   const contactUsNav = page.getByRole('link', { name: 'CONTACT US' }).first();
  96  |   await contactUsNav.click();
  97  |   await takeScreenshot('home-08-contact-us');
  98  |   await goToHome();
  99  | 
  100 |   // ─── Header: Search Icon ─────────────────────────────────────────────────
  101 |   const searchIcon = page.locator('.wpda-search_icon').first();
  102 |   await searchIcon.click();
  103 |   await takeScreenshot('home-09-search-icon');
  104 |   await goToHome();
  105 | 
  106 |   // ─── Header: Sidebar / Hamburger Icon ────────────────────────────────────
  107 |   const sidebarIcon = page.locator('.burger_sidebar_icon').first();
  108 |   await sidebarIcon.click();
  109 |   await takeScreenshot('home-10-sidebar-icon');
  110 |   await goToHome();
  111 | 
  112 |   // ─── Scroll: Contact Today Button ────────────────────────────────────────
  113 |   const contactToday = page.locator('a, button').filter({ hasText: /Contact Today/i }).first();
  114 |   await contactToday.scrollIntoViewIfNeeded();
  115 |   await page.waitForTimeout(200);
  116 |   await contactToday.click();
  117 |   await takeScreenshot('home-11-contact-today');
  118 |   await goToHome();
  119 | 
  120 |   // ─── Cards Section: Our Services card ───────────────────────────────────
  121 |   await page.evaluate(() => window.scrollBy(0, 500));
  122 |   await page.waitForTimeout(200);
  123 | 
  124 |   // Target the card link inside h3, explicitly excluding nav/header context
  125 |   const ourServicesCard = page.locator('h3 a[href*="/services/"]').first();
  126 |   await ourServicesCard.scrollIntoViewIfNeeded();
  127 |   await ourServicesCard.click();
  128 |   await takeScreenshot('home-12-our-services-card');
  129 |   await goToHome();
  130 | 
  131 |   // ─── Cards Section: Case Studies card ───────────────────────────────────
  132 |   await page.evaluate(() => window.scrollBy(0, 500));
  133 |   await page.waitForTimeout(200);
  134 | 
  135 |   const caseStudiesCard = page.locator('h3 a[href*="/case-studies/"]').first();
  136 |   await caseStudiesCard.scrollIntoViewIfNeeded();
  137 |   await caseStudiesCard.click();
```