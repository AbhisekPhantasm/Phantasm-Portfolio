# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: blog.spec.ts >> Blogs Page QA Traversal
- Location: tests\blog.spec.ts:19:5

# Error details

```
Error: page.waitForTimeout: Target page, context or browser has been closed
```

# Test source

```ts
  1   | import { test, expect } from '@playwright/test';
  2   | import { logAction } from './logger';
  3   | import * as fs from 'fs';
  4   | 
  5   | // Attach video to Allure report after each test
  6   | test.afterEach(async ({ page }, testInfo) => {
  7   |     const video = page.video();
  8   |     if (video) {
  9   |         const videoPath = await video.path().catch(() => null);
  10  |         if (videoPath && fs.existsSync(videoPath)) {
  11  |             await testInfo.attach('Test Recording', {
  12  |                 path: videoPath,
  13  |                 contentType: 'video/webm',
  14  |             });
  15  |         }
  16  |     }
  17  | });
  18  | 
  19  | test('Blogs Page QA Traversal', async ({ page }) => {
  20  |     test.setTimeout(5 * 60 * 1000);
  21  | 
  22  |     const blogUrl = 'https://phantasm.in/blog-packery-2/';
  23  |     const pageName = 'Blogs';
  24  | 
  25  |     // Auto-dismiss any dialogs instantly
  26  |     page.on('dialog', async dialog => {
  27  |         logAction(pageName, `Dialog accepted: ${dialog.message()}`);
  28  |         await dialog.accept().catch(() => { });
  29  |     });
  30  | 
  31  |     // ─────────────────────────────────────────────────
  32  |     // Step 1: Navigate to Homepage
  33  |     // ─────────────────────────────────────────────────
  34  |     logAction(pageName, 'Step 1: Navigating to Homepage');
  35  |     try {
  36  |         await page.goto('https://phantasm.in/', { waitUntil: 'domcontentloaded', timeout: 30000 });
  37  |         if (!page.isClosed()) {
  38  |             await page.waitForTimeout(2000);
  39  |             expect(page.url()).toContain('phantasm.in');
  40  |             const ss1 = await page.screenshot({ path: 'screenshots/blog-01-homepage.png', fullPage: true }).catch(() => null);
  41  |             if (ss1) await test.info().attach('Step 1 - Homepage', { body: ss1, contentType: 'image/png' });
  42  |             logAction(pageName, '✅ Homepage loaded successfully');
  43  |         }
  44  |     } catch (e) {
  45  |         logAction(pageName, `Homepage nav failed, proceeding to blog directly.`);
  46  |     }
  47  | 
  48  |     // ─────────────────────────────────────────────────
  49  |     // Step 2: Navigate to Blog Page via header nav
  50  |     // ─────────────────────────────────────────────────
  51  |     logAction(pageName, 'Step 2: Clicking Blog from header navigation');
  52  |     const navBlogLink = page.locator('header a[href*="blog-packery-2"], nav a[href*="blog-packery-2"]').first();
  53  |     await navBlogLink.click({ timeout: 8000, force: true }).catch(async () => {
  54  |         await page.goto(blogUrl, { waitUntil: 'domcontentloaded', timeout: 30000 });
  55  |     });
  56  |     await page.waitForLoadState('domcontentloaded');
  57  |     await page.waitForTimeout(2000);
  58  |     expect(page.url()).toContain('blog');
  59  | 
  60  |     const ss2 = await page.screenshot({ path: 'screenshots/blog-02-blog-listing.png', fullPage: true }).catch(() => null);
  61  |     if (ss2) await test.info().attach('Step 2 - Blog Listing Page', { body: ss2, contentType: 'image/png' });
  62  |     logAction(pageName, '✅ Blog page opened with list of blogs');
  63  | 
  64  |     // ─────────────────────────────────────────────────
  65  |     // Blog-wise Navigation (Steps 3–9): 7 blogs
  66  |     // Locator: "Read More" links on blog cards
  67  |     // ─────────────────────────────────────────────────
  68  |     const readMoreLocator = page.locator('a:has-text("Read More")');
  69  |     const blogCount = await readMoreLocator.count();
  70  |     logAction(pageName, `Found ${blogCount} blogs on page 1`);
  71  | 
  72  |     for (let i = 0; i < Math.min(blogCount, 7); i++) {
  73  |         const stepNum = i + 3;
  74  |         logAction(pageName, `Step ${stepNum}: Interacting with Blog ${i + 1}`);
  75  | 
  76  |         // Re-query Read More links after each navigation back
  77  |         const readMoreLinks = page.locator('a:has-text("Read More")');
  78  |         const readMoreBtn = readMoreLinks.nth(i);
  79  | 
  80  |         // Hover on the blog card
  81  |         await readMoreBtn.scrollIntoViewIfNeeded().catch(() => { });
  82  |         await readMoreBtn.hover({ timeout: 5000 }).catch(() => { });
  83  |         await page.waitForTimeout(500);
  84  | 
  85  |         // Click Read More (with href fallback)
  86  |         const blogHref = await readMoreBtn.getAttribute('href').catch(() => null);
  87  |         await readMoreBtn.click({ timeout: 5000, force: true }).catch(async () => {
  88  |             if (blogHref) await page.goto(blogHref, { waitUntil: 'domcontentloaded', timeout: 30000 });
  89  |         });
  90  |         await page.waitForLoadState('domcontentloaded').catch(() => { });
> 91  |         await page.waitForTimeout(2000);
      |                    ^ Error: page.waitForTimeout: Target page, context or browser has been closed
  92  | 
  93  |         // Screenshot of the blog detail page
  94  |         const ssName = `blog-0${stepNum}-blog-${i + 1}-detail`;
  95  |         const ss = await page.screenshot({ path: `screenshots/${ssName}.png`, fullPage: true }).catch(() => null);
  96  |         if (ss) await test.info().attach(`Step ${stepNum} - Blog ${i + 1} Detail`, { body: ss, contentType: 'image/png' });
  97  |         logAction(pageName, `✅ Blog ${i + 1} opened: ${page.url()}`);
  98  | 
  99  |         // Navigate back to blog listing
  100 |         await page.goto(blogUrl, { waitUntil: 'domcontentloaded', timeout: 30000 });
  101 |         await page.waitForTimeout(1500);
  102 |         logAction(pageName, `✅ Navigated back to Blog listing`);
  103 |     }
  104 | 
  105 |     // ─────────────────────────────────────────────────
  106 |     // Step 10: Pagination - Next Page
  107 |     // ─────────────────────────────────────────────────
  108 |     logAction(pageName, 'Step 10: Clicking Next Page (Pagination)');
  109 |     const nextPageLink = page.locator('a.page-numbers:has-text("2"), .elementor-pagination a:has-text("2"), a[href*="blog-packery-2/page/2"]').first();
  110 |     const nextVisible = await nextPageLink.isVisible().catch(() => false);
  111 | 
  112 |     if (nextVisible) {
  113 |         await nextPageLink.scrollIntoViewIfNeeded().catch(() => { });
  114 |         await nextPageLink.click({ timeout: 5000, force: true }).catch(async () => {
  115 |             await page.goto('https://phantasm.in/blog-packery-2/page/2/', { waitUntil: 'domcontentloaded', timeout: 30000 });
  116 |         });
  117 |     } else {
  118 |         await page.goto('https://phantasm.in/blog-packery-2/page/2/', { waitUntil: 'domcontentloaded', timeout: 30000 });
  119 |     }
  120 | 
  121 |     await page.waitForLoadState('domcontentloaded').catch(() => { });
  122 |     await page.waitForTimeout(2000);
  123 | 
  124 |     // Screenshot of page 2
  125 |     const ssPage2 = await page.screenshot({ path: 'screenshots/blog-10-page2.png', fullPage: true }).catch(() => null);
  126 |     if (ssPage2) await test.info().attach('Step 10 - Next Page (Page 2)', { body: ssPage2, contentType: 'image/png' });
  127 |     logAction(pageName, `✅ Next page loaded: ${page.url()}`);
  128 | 
  129 |     // Scroll to bottom of page 2
  130 |     await page.evaluate('window.scrollTo({ top: document.body.scrollHeight, behavior: "smooth" })');
  131 |     await page.waitForTimeout(2000);
  132 |     const ssPage2Bottom = await page.screenshot({ path: 'screenshots/blog-10-page2-bottom.png', fullPage: true }).catch(() => null);
  133 |     if (ssPage2Bottom) await test.info().attach('Step 10 - Page 2 Scrolled', { body: ssPage2Bottom, contentType: 'image/png' });
  134 | 
  135 |     // ─────────────────────────────────────────────────
  136 |     // Step 11: Final Validation
  137 |     // ─────────────────────────────────────────────────
  138 |     logAction(pageName, 'Step 11: Final Validation - Blog section fully functional ✅');
  139 |     expect(page.url()).toContain('blog-packery-2');
  140 | });
```