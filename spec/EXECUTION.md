# EXECUTION.md — Profile Page Implementation

## Reference Files
- Desktop: `spec/profile-page.png`
- Mobile: `spec/mobile-profile-page.png`

---

## 1. Design Tokens (CSS Variables)

Define these at `:root` in `styles.css`:

```css
:root {
  /* Backgrounds */
  --bg-page:        #0B0B1A;
  --bg-card:        #13132E;
  --bg-card-alt:    #1A1A3A;

  /* Borders */
  --border-purple:  #4B2D8A;
  --border-bright:  #7C3AED;

  /* Accents */
  --accent-purple:  #8B5CF6;
  --accent-yellow:  #EAB308;
  --accent-green:   #4ADE80;

  /* Text */
  --text-primary:   #FFFFFF;
  --text-secondary: #9CA3AF;
  --text-muted:     #6B7280;

  /* Spacing scale */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;

  /* Border radius */
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
}
```

---

## 2. Typography

Load from Google Fonts in `<head>` of `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

- **Orbitron 600/700** — Navbar brand, section titles (`CURRENT QUEST`, `RECOMMENDED QUESTS`, etc.)
- **Inter 400/500/600** — All body text, stats, labels, buttons

Base rule:
```css
body {
  font-family: 'Inter', sans-serif;
  background-color: var(--bg-page);
  color: var(--text-primary);
  margin: 0;
}
```

---

## 3. HTML Structure

Single page in `src/index.html`. Top-level layout:

```
<body>
  <nav>           <!-- Navbar -->
  <main>
    <section id="profile-header">
    <section id="current-quest">
    <div id="stats-row">
    <section id="recommended-quests">
    <section id="completed-quests">
  </main>
  <footer>
</body>
```

---

## 4. Component Implementation

### 4.1 Navbar

**Desktop:** Full horizontal bar with logo left, nav links center, icons right.  
**Mobile:** Logo left, icons (bell + theme toggle) right — nav links hidden.

```
height: 60px
padding: 0 var(--space-xl)
background: var(--bg-card)
border-bottom: 1px solid var(--border-purple)
display: flex; align-items: center; justify-content: space-between
```

- Logo: Orbitron font, `var(--accent-purple)` for the lightning bolt placeholder, white for "StaySharp"
- Nav links: Inter 500, `var(--text-secondary)`, gap `28px` between items
- Right icons: 20×20px, `var(--text-secondary)`, gap `16px`

### 4.2 Profile Header Card

**Desktop:** Flex row — avatar | info block | action buttons (right-aligned).  
**Mobile:** Flex row — avatar | info block (buttons below info, stats shown as inline text).

```
margin: var(--space-xl) auto
max-width: 960px
padding: var(--space-lg)
background: var(--bg-card)
border: 1px solid var(--border-purple)
border-radius: var(--radius-lg)
```

- **Avatar placeholder:** 80×80px circle, `border: 2px solid var(--accent-purple)`, `background: var(--bg-card-alt)`
- **Name:** Inter 600, 22px, white
- **Level subtitle:** Inter 400, 13px, `var(--text-secondary)` — "Level 12 • Code Paladin"
- **XP bar:**
  - Label: "XP: 3,420 / 5,000", Inter 500, 13px
  - Track: full-width, height `8px`, `background: var(--bg-card-alt)`, `border-radius: 99px`
  - Fill: width `68%` (3420/5000), `background: var(--accent-purple)`, same border-radius
- **Inline stats (fire + shield icons + text):** "Daily Streak: 27 Days" / "Quests Completed: 36"
  - Icon: emoji or SVG placeholder, `var(--accent-yellow)` for fire, `var(--accent-purple)` for quest icon
- **Buttons (Edit Profile / Settings):**
  - `border: 1px solid var(--border-purple)`, `background: transparent`, `color: var(--text-primary)`
  - padding `8px 16px`, `border-radius: var(--radius-sm)`, Inter 500, 13px
- **Right icons (flame + drop):** yellow, 20px, gap `8px`; shown desktop only

### 4.3 Current Quest Card

Full-width card (within max-width container).

```
padding: var(--space-lg)
background: var(--bg-card)
border: 1px solid var(--border-bright)
border-radius: var(--radius-lg)
```

- **Section label** above the card: "CURRENT QUEST", Orbitron 600, 13px, `var(--text-secondary)`, `letter-spacing: 2px`, centered
- **Quest title:** Inter 600, 18px, white — "Master Async/Await"
- **Progress row:** label "Progress: 68%" + bar (same style as XP bar, `var(--accent-purple)`) + XP badge "+200" in `var(--accent-green)`
- **Objective text:** Inter 400, 13px, `var(--text-secondary)`
- **Continue Quest button:** `background: var(--accent-purple)`, white text, Inter 600, 13px, padding `10px 20px`, `border-radius: var(--radius-sm)`, float/flex-end

### 4.4 Stats Row

4 equal cards in a flex row.

```
display: grid
grid-template-columns: repeat(4, 1fr)
gap: var(--space-md)
```

Each card:
```
padding: var(--space-md)
background: var(--bg-card)
border: 1px solid var(--border-purple)
border-radius: var(--radius-md)
text-align: center
```

| Icon | Label | Value |
|------|-------|-------|
| 🔥 | Daily Streak | 27 Days |
| 📖 | Lesson Streak | 142 Lessons |
| 🏆 | Quests Completed | 36 Quests |
| ⚡ | XP This Week | 480 XP |

- Icon: 20px, colored per icon (fire=yellow, book/trophy/lightning=purple)
- Value: Inter 600, 18px, white
- Label: Inter 400, 12px, `var(--text-secondary)`

**Mobile:** Hidden — data is shown inline in the profile header instead.

### 4.5 Recommended Quests

```
Section label: same style as "CURRENT QUEST"
display: grid
grid-template-columns: repeat(4, 1fr)   /* desktop */
gap: var(--space-md)
```

Each quest card:
```
padding: var(--space-md)
background: var(--bg-card)
border: 1px solid var(--border-purple)
border-radius: var(--radius-md)
```

Content per card (top to bottom):
1. Quest name — Inter 600, 14px, white
2. XP + star rating row — "+180 XP" in `var(--accent-green)`, stars in yellow (filled) / gray (empty)
3. "START QUEST" button — `background: var(--accent-purple)`, white, full width of card, padding `8px 0`, `border-radius: var(--radius-sm)`

**Mobile:** `grid-template-columns: repeat(2, 1fr)` (2 columns, 2 rows)

### 4.6 Completed Quests

```
padding: var(--space-lg)
background: var(--bg-card)
border: 1px solid var(--border-purple)
border-radius: var(--radius-lg)
```

- Section label: same style
- Each list item: flex row — checkbox icon (`✓` in `var(--accent-purple)`, 16px filled square) | quest name (Inter 600, 14px) | completion date (Inter 400, 13px, `var(--text-muted)`, right-aligned)
- `border-bottom: 1px solid var(--border-purple)` between items, none on last
- Bottom button "YOUR ALL MERODEMENT!": `border: 1px solid var(--accent-yellow)`, `color: var(--accent-yellow)`, transparent background, centered, padding `10px 24px`

### 4.7 Footer

```
padding: var(--space-md) var(--space-xl)
text-align: center
color: var(--text-muted)
font-size: 12px
border-top: 1px solid var(--border-purple)
```

Links separated by ` | ` — "Tagy Flagy © Bitk", About, Contact, Gittice, Phartcy Aoay + social icons (Twitter, Facebook placeholders)

---

## 5. Responsive Breakpoints

```css
/* Mobile-first: base styles = mobile */
/* Desktop override at: */
@media (min-width: 768px) { ... }
```

| Element | Mobile | Desktop |
|---------|--------|---------|
| Navbar links | `display: none` | `display: flex` |
| Profile layout | flex row (avatar + info stacked tight) | flex row with right-side buttons |
| Profile buttons | stacked below info | inline row, right-aligned |
| Stats row | `display: none` | `grid, 4 columns` |
| Profile inline stats | show Daily Streak, Quests, Lessons as text | show only Daily Streak + Quests |
| Recommended quests | 2 columns | 4 columns |
| Max content width | 100%, padding `0 16px` | `960px`, centered `margin: 0 auto` |

---

## 6. Implementation Order

1. CSS variables + base reset + typography
2. Navbar (desktop, then hide links on mobile)
3. Page wrapper / container centering
4. Profile header card
5. Current quest card
6. Stats row
7. Recommended quests grid
8. Completed quests list
9. Footer
10. Mobile responsive overrides
