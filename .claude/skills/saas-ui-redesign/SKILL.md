---
name: saas-ui-redesign
description: Redesigns a Vue 3 application's UI into a modern SaaS-style interface with a vertical navigation sidebar on the left instead of a top nav bar, consistent spacing, and a polished professional look. Use this skill when the user asks to redesign the UI, convert to a sidebar layout, modernize the interface, or make the app look like a SaaS product.
---

# SaaS UI Redesign Skill

Redesign this Vue 3 application into a modern SaaS-style interface. Replace the top navigation bar with a vertical sidebar and apply a polished, professional design system.

## Step 1 — Understand the current layout

Read `client/src/App.vue` to identify:
- All navigation links and their routes
- Global CSS classes and design tokens (colors, spacing, typography)
- Layout structure (header, main content area)
- Any modals, overlays, or fixed elements
- The FilterBar component placement

Also read `client/src/main.js` to get the full route list.

## Step 2 — Plan the new layout

The new layout must follow this structure:

```
┌─────────────┬──────────────────────────────────────────┐
│             │  Page Title + FilterBar (sticky top bar) │
│   Sidebar   ├──────────────────────────────────────────┤
│  (fixed,    │                                          │
│  left,      │   <router-view />  (main content)        │
│  full-height│                                          │
│  240px)     │                                          │
└─────────────┴──────────────────────────────────────────┘
```

**Sidebar specs:**
- Width: 240px, fixed, full viewport height
- Background: #0f172a (dark slate)
- Text: #94a3b8 default, #f1f5f9 active/hover
- Logo/brand at top with company name and subtitle
- Nav links with left-side active indicator bar (3px, #3b82f6)
- Active link background: rgba(59, 130, 246, 0.1)
- Bottom section: language switcher + profile menu
- No collapse needed (keep it simple)

**Top bar (inside main area, sticky):**
- Height: 56px
- Background: white, bottom border #e2e8f0
- Contains: page title (derived from current route) + FilterBar
- Stays within the main content area (not full-width)

**Main content:**
- Left margin: 240px (sidebar width)
- Top padding accounts for sticky top bar
- Max-width: none (use full remaining width)
- Background: #f8fafc

## Step 3 — Design tokens to use

```css
/* Sidebar */
--sidebar-bg: #0f172a;
--sidebar-width: 240px;
--sidebar-text: #94a3b8;
--sidebar-text-active: #f1f5f9;
--sidebar-accent: #3b82f6;
--sidebar-hover-bg: rgba(255, 255, 255, 0.05);
--sidebar-active-bg: rgba(59, 130, 246, 0.12);

/* Main area */
--topbar-height: 56px;
--topbar-bg: #ffffff;
--content-bg: #f8fafc;
--content-padding: 1.5rem 2rem;

/* Typography */
--font-size-nav: 0.875rem;
--font-weight-nav: 500;
--font-size-logo: 1rem;
--font-weight-logo: 700;
```

## Step 4 — Nav link icon mapping

Add a simple text icon or SVG indicator before each nav label. Use these Unicode characters as lightweight icons (no icon library needed):

| Route | Label | Icon |
|-------|-------|------|
| / | Overview | ◈ |
| /inventory | Inventory | ▦ |
| /orders | Orders | ☰ |
| /spending | Finance | ◎ |
| /demand | Demand Forecast | ↗ |
| /reports | Reports | ≡ |
| /restocking | Restocking | ⟳ |

If the app has different routes, map them appropriately.

## Step 5 — Delegate to vue-expert

**MANDATORY: Use the vue-expert subagent** to rewrite `client/src/App.vue`.

Provide the agent with:
1. The full current contents of App.vue
2. The full route list from main.js
3. All the specs above
4. The instruction to keep ALL existing logic (tasks, auth, i18n, modals) intact — only change the layout and styles
5. The instruction to keep `<FilterBar />` rendered but move it into the top bar area inside the main content region
6. Keep `<ProfileMenu>` and `<LanguageSwitcher>` in the sidebar bottom area
7. Keep all modal components (`<ProfileDetailsModal>`, `<TasksModal>`) unchanged

Key implementation notes for vue-expert:
- The `.app` wrapper becomes a flex row: `display: flex; min-height: 100vh`
- Sidebar is `position: fixed; left: 0; top: 0; height: 100vh; width: 240px; z-index: 100`
- Main content wrapper has `margin-left: 240px; flex: 1; display: flex; flex-direction: column`
- Top bar inside main: `position: sticky; top: 0; z-index: 50; background: white`
- The top bar should show the current page name on the left and FilterBar on the right (or below on narrow screens)
- `router-view` sits below the top bar in a padded content area
- Nav links: each is a `<router-link>` with class `nav-item`, active class `nav-item-active`
- Update global CSS classes to match the new layout (keep `.card`, `.badge`, `.stat-card`, `.table` etc. unchanged)

## Step 6 — Verify

After vue-expert completes:
1. Confirm `App.vue` has the sidebar structure
2. Check that `<FilterBar />` is still rendered
3. Check that profile/tasks modals are still present
4. Remind the user to hard-refresh the browser (`Ctrl+Shift+R`) to see the changes

## Quality bar

The finished result should resemble modern SaaS products like Linear, Vercel Dashboard, or Retool:
- Clean, dark sidebar with clear active state
- Light, airy main content area
- Consistent 8px spacing grid
- No clutter — every element has breathing room
- Professional typography hierarchy
