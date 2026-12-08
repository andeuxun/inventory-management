---
name: saas-sidebar-redesign
description: Redesign the Catalyst Components inventory app (client/ Vue 3 + Vite) into a modern SaaS-style interface - replace the top nav bar in App.vue with a fixed vertical sidebar on the left, introduce a consistent spacing and design-token system, and polish the shell (FilterBar, LanguageSwitcher, ProfileMenu, page headers, cards, tables). Use this skill whenever the user asks to modernize, restyle, polish, "make it look professional", move navigation to a sidebar or side menu, fix cramped or inconsistent spacing, or make the app look like Linear, Stripe, Vercel or another SaaS dashboard - even if they don't say "sidebar" or "redesign".
---

# SaaS sidebar redesign for the inventory app

This skill turns the app's horizontal top bar into a SaaS-style shell: a fixed left sidebar holding the brand, the six page links and the user controls, and a content area whose spacing comes from one shared scale. It is a visual redesign. Every feature, route, translation and event must keep working exactly as before, because the user is asking for a new look, not new behaviour, and a pretty shell that breaks the Tasks modal or the Japanese locale is a regression.

## The app you are working on

Read these before changing anything, so your changes fit what is there:

- `client/src/App.vue` - the shell. It renders `<header class="top-nav">` with the logo (`t('nav.companyName')`, `t('nav.subtitle')`), six `router-link`s, `<LanguageSwitcher />` and `<ProfileMenu>`, then `<FilterBar />`, then `<main class="main-content"><router-view /></main>`, then `ProfileDetailsModal` and `TasksModal`. Its unscoped `<style>` block is the app's global stylesheet (`.page-header`, `.stats-grid`, `.stat-card`, `.card`, tables, `.badge`, `.loading`, `.error`), which every view relies on.
- `client/src/components/FilterBar.vue` - four selects bound to `useFilters`. It is `position: sticky; top: 70px`, a magic number that only works because the old header is 70px tall.
- `client/src/components/ProfileMenu.vue` and `LanguageSwitcher.vue` - dropdowns positioned `top: calc(100% + 0.5rem); right: 0`, which assumes they sit at the top right of the screen.
- `client/src/main.js` - the routes: `/`, `/inventory`, `/orders`, `/spending`, `/demand`, `/reports`.
- `client/src/locales/en.js` and `ja.js` - nav labels live under `nav`. "Reports" is hardcoded in English in App.vue and has no key.
- Root `CLAUDE.md` - house rules: slate/gray palette (`#0f172a`, `#64748b`, `#e2e8f0`), green/blue/yellow/red for status, custom SVG, no emojis, unique `v-for` keys, Composition API, and comment non-obvious logic.

## Delegation

The project's CLAUDE.md requires any creation or significant change to a `.vue` file to go through the `vue-expert` subagent. If that agent is available, plan the redesign yourself using this skill, then hand vue-expert a brief containing the target layout, the token list and the pitfalls below, and verify its work afterwards. If it isn't available (for example, you are already a subagent), do the work yourself.

## Target layout

```
+-----------+-------------------------------------------+
| Brand     | FilterBar (sticky, top: 0)                |
|           +-------------------------------------------+
| Overview  |                                           |
| Inventory |  Page header                              |
| Orders    |  Content (views, max-width ~1400px)       |
| Finance   |                                           |
| Demand    |                                           |
| Reports   |                                           |
|           |                                           |
| --------- |                                           |
| Language  |                                           |
| Profile   |                                           |
+-----------+-------------------------------------------+
```

- **Sidebar**: an `<aside>` containing a `<nav aria-label="...">`, fixed to the left, full viewport height, about 240px wide, white or very light slate with a 1px right border. Brand block at the top (company name with the subtitle on a smaller second line, since the old inline divider doesn't work in a narrow column). Nav links in a vertical list. LanguageSwitcher and ProfileMenu pinned at the bottom.
- **Nav items**: each link gets a simple inline SVG icon (16-20px, `stroke="currentColor"`, `aria-hidden="true"`) and its label. Write the SVGs by hand. Don't add an icon library, because the project avoids new dependencies and uses custom SVG everywhere. No emojis. The active item gets a tinted background (`#eff6ff`-ish) and the primary blue text, and hover gets a neutral slate tint. Keep using `router-link` and set the active state the way the app already does (`$route.path === '/x'`) or with `exact-active-class`; either is fine as long as `/` isn't active on every page.
- **Content column**: offset by the sidebar width (`margin-left` or a CSS grid shell), with the FilterBar sticky at the top of this column and `<main>` below it. Keep a sensible max-width on the content so wide monitors don't produce 2000px-wide tables.
- **Responsive**: at tablet width (about 1024px and below) collapse the sidebar to an icon rail of about 72px with labels hidden (keep `title` or an accessible label on each link). At phone width (about 768px and below) hide the sidebar off-canvas and show a slim top bar with the brand and a menu button that toggles it, with an overlay to close it. Closing on route change is a nice touch. The toggle state is UI-only: keep it in a `ref` in App.vue, not in `useFilters`.

## Design tokens and spacing

Inconsistent spacing is the second thing the user asked to fix, and it comes from every rule picking its own rem value (0.313rem, 0.625rem, 0.875rem, 1.25rem...). Define tokens once as CSS custom properties on `:root` in App.vue's global style block, then use them in the shell and the global classes:

```css
:root {
  /* Spacing: a 4px-based scale. Use these instead of ad hoc rem values. */
  --space-1: 0.25rem;  --space-2: 0.5rem;  --space-3: 0.75rem;
  --space-4: 1rem;     --space-5: 1.25rem; --space-6: 1.5rem;
  --space-8: 2rem;     --space-10: 2.5rem;

  --color-text: #0f172a;  --color-text-muted: #64748b;
  --color-border: #e2e8f0; --color-surface: #ffffff; --color-bg: #f8fafc;
  --color-primary: #2563eb; --color-primary-soft: #eff6ff;

  --radius-sm: 6px; --radius-md: 8px; --radius-lg: 12px;
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.06);
  --sidebar-width: 240px; --sidebar-width-collapsed: 72px;
}
```

Then rework the global classes so pages line up: one page padding (for example `var(--space-8)` on desktop, `var(--space-4)` on phones), one gap between cards and grid items, one card padding, consistent card radius and border, and a page header with a clear title/subtitle rhythm. Status colours for badges and stat cards stay as they are in meaning (green/blue/yellow/red); you may soften their shades.

Scope this pass to App.vue and the shell components (FilterBar, ProfileMenu, LanguageSwitcher). Views mostly inherit the global classes, so they improve automatically. Only touch a view's scoped styles when it is visibly broken by the new layout (for example something that depended on the old header height or a 1600px container), or when it makes the page scroll sideways at phone width. Rewriting all 7 views is out of scope unless the user asks, because it multiplies the risk of breaking working pages for little visual gain.

One view is known to overflow on phones: `Dashboard.vue`'s chart cards (`.chart-card`, `.order-health-container`, `.order-health-metrics`) are laid out side by side with fixed minimum widths, so the Overview page is about 870px wide on a 390px screen even after the shell is fixed. Make those grids collapse to one column and let their contents shrink (`minmax(0, 1fr)`, `min-width: 0`, wrapping flex rows) below about 768px. Wide data tables are fine as long as they scroll inside their own `.table-container` rather than widening the page.

## Pitfalls that break this app specifically

These are the things a quick redesign gets wrong here. Check each one:

1. **FilterBar `top: 70px`.** With no top header the FilterBar must stick at `top: 0` on desktop. On phones, where the slim top bar exists, it must stick below that bar. Also drop or reduce its own `max-width: 1600px` container so it aligns with the content column.
2. **Dropdowns in the sidebar footer.** ProfileMenu and LanguageSwitcher open downward and right-aligned. At the bottom of a left sidebar that pushes the menu off the bottom of the screen or off the left edge. Make them open upward (`bottom: calc(100% + var(--space-2)); top: auto`) and left-aligned (`left: 0; right: auto`) when they're in the sidebar, with a z-index above the content. In the collapsed icon rail, make sure the open menu isn't clipped by the rail's width or `overflow` setting.
3. **Keep every binding.** ProfileMenu still emits `show-profile-details` and `show-tasks`; App.vue still listens and still opens ProfileDetailsModal and TasksModal. Don't touch the task loading/add/delete/toggle logic in App.vue's script.
4. **Translations.** All nav labels must go through `t()`. Add a `nav.reports` key to both `en.js` ("Reports") and `ja.js` ("レポート") and use it, instead of keeping the hardcoded English string. Japanese labels can be longer or shorter, so don't size nav items to fit the English text.
5. **Z-index stacking.** Modals must still appear above the sidebar and the FilterBar. The sidebar should sit above content but below modals and open dropdowns.
6. **No horizontal scroll.** Fixed sidebar plus `width: 100%` content is the classic cause. Use `margin-left` with `width: auto`, or a grid, and check at 1440px, 1024px and 390px. In the browser, compare `document.documentElement.scrollWidth` with `innerWidth` on every route; if it is wider, find the element whose right edge passes the viewport and fix that, rather than hiding the overflow on `body`.
7. **Hidden buttons still count.** The off-canvas sidebar's own close button has a non-zero size even while the drawer is off screen, so a test that clicks "the first menu-ish button" can click it instead of the open button. Give the open and close buttons distinct classes and labels, and target them explicitly when verifying.

## Steps

1. Read the files listed above. Note the current class names other files depend on (`.page-header`, `.card`, `.stats-grid` and so on) so you keep them.
2. Restructure App.vue's template: `<aside class="sidebar">` (brand, nav, footer with LanguageSwitcher and ProfileMenu), a mobile top bar with the menu button, and a `.app-content` column holding `<FilterBar />` and `<main class="main-content">`. Keep the two modals at the root.
3. Add the tokens to `:root` and update App.vue's global styles to use them, including the sidebar, responsive breakpoints and the polished global classes.
4. Fix FilterBar, ProfileMenu and LanguageSwitcher for the new positions (pitfalls 1 and 2). Restyle them with the tokens so they match the shell.
5. Add `nav.reports` to both locale files.
6. Add short comments where the reason isn't obvious: why the dropdowns open upward, why FilterBar's sticky offset changes at the mobile breakpoint, why `margin-left` rather than `width: 100%`.
7. Verify (next section).

## Verification

Do all of these and report the results honestly, including anything that failed:

- `cd client && npm run build` succeeds with no errors.
- `git diff --stat` shows changes only under `client/` and no change to `client/package.json` dependencies.
- No emoji characters in any file you changed.
- In a browser (use the Playwright MCP tools, as the project's CLAUDE.md requires, against `http://localhost:3000` with the backend running on 8001): visit all six routes at 1440x900 and take screenshots; resize to 1024 and 390 and check the rail and the off-canvas menu; open the profile menu and the language menu from the sidebar and check they are fully on screen; open the Tasks modal; switch to Japanese and check the nav labels change; check the console for errors (404s from `/api/tasks` already happen before your change, since the backend has no tasks route, so don't treat those as yours).

If you can't run a browser, say so in your summary and list which checks you did instead.

## Summary to give the user

Finish with a short summary: what changed in the layout, the token system you introduced, the files you touched, the verification results (with screenshot paths if you took any), and anything you deliberately left alone, such as the views' own scoped styles.
