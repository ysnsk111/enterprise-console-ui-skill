---
name: enterprise-console-ui
description: Use when designing, refactoring or reviewing consoles, admin panels, back offices, team workspaces, dashboards or SaaS settings pages. Aims for the rigorous, clear, scannable structure of cloud provider consoles instead of a patchwork of cards. Not for landing or marketing pages. Works alongside ui-aesthetics.
---

# Enterprise Console UI

Follow how consoles such as Google Cloud, Oracle and AWS are organized (see the Material, Redwood, Cloudscape and Carbon design systems). Borrow structure and interaction patterns, not their branding, icons or palettes.

## Working with ui-aesthetics
ui-aesthetics covers the general workflow, design tokens, interaction states, accessibility and delivery summary. This skill adds only console-specific structure and style.
- Use its priority order: user requirements > existing design system > visual references > product context > platform and accessibility > default guidance.
- For consoles, this skill is its "Corporate or enterprise" direction. Where default guidance differs, use this skill (for example, do not default to a warm beige background).

## Before building
1. Read the existing code: routes, data fields, roles and permissions, component library. Keep the existing library.
2. Write down who uses it, their 3 most frequent tasks, and the objects on screen (projects, tasks, members).
3. Assign each page a type. When changing information architecture or several pages, show a wireframe first; make small fixes directly.

Never invent data, metrics, charts or features the backend does not have.

## App shell
- Top bar: product name, organization/project switcher, global search (only if it works), help, account menu.
- Left navigation: grouped by object, current item clearly marked; collapses to a drawer on narrow screens.
- Content: breadcrumbs (two levels or more) → page title and one primary action → content.
- Left-align content. Tables use the full width; forms stay around 640px wide.

## Page types
| Type | Pattern |
|---|---|
| List | Toolbar (filter, search, bulk actions) + table + pagination |
| Detail | Title and status + key-value properties + tabbed sub-resources |
| Create/Edit | Single-column form in sections with Submit/Cancel at the bottom; drawer for short forms |
| Overview | Items needing action first, then recent resources; no stat tiles without real metrics |
| Settings | Sections by topic; destructive actions in a separate section at the end |

## Component rules
- Show multiple items of the same kind in a table, not a card grid.
- No cards by default. Separate areas with headings, spacing and 1px dividers. Never nest cards.
- One primary button per view.
- Infrequent actions such as inviting a member are a button that opens a drawer or subpage.
- Account details belong in the account menu, not the content area.
- Labels are always visible, never replaced by placeholders. Put errors under the field and say how to fix them.
- Confirm irreversible actions, naming the object and the consequence.

## Data states (in addition to ui-aesthetics interaction states)
- Loading: keep the layout stable.
- First-use empty: explain what belongs here and the next step (or whom to ask, if not permitted).
- No filter results: offer to clear filters.
- Error: what happened + retry.
- No permission: hide unusable entry points; explain on direct access. The server enforces permissions.

## Visual baseline (when the project has none)
- White or light neutral gray background and one blue accent. Red, amber and green only for status, paired with text or icons.
- Type: page title 20–24px, section title 16px, body 14px (16px for body and inputs on mobile).
- Spacing in multiples of 4/8; radius 4–8px; shadows only on overlays.
- System fonts; right-align numeric columns with tabular figures.
- Unless the user or brand asks: no gradients, glassmorphism, decorative eyebrow labels or decorative illustrations.
- Consistent terminology in the product's language. Buttons name the action: "Invite member", not "OK".

## Responsive and accessibility
- Check 390px, 768px and 1440px; set a correct viewport meta tag.
- On phones, turn tables into row lists or keep key columns only; no horizontal page scroll.
- Follow ui-aesthetics for accessibility. If used alone, meet WCAG 2.2 AA and aim for 44px touch targets.

## Before delivery
Screenshot and check if you can run the app; otherwise say it was not verified.
- [ ] The page's purpose and primary action are clear within 3 seconds
- [ ] No grid of equal cards, no large meaningless blank areas
- [ ] All five data states handled
- [ ] No features exposed without permission
- [ ] Usable at 390px
