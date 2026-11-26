# Sidebar Tweaks

Sidebar visibility, behavior, and layout options for Thymer's collections sidebar.

Open **Plugin: Sidebar Tweaks** from the command palette, or click the sidebar icon in the status bar.

Replaces the older **Sidebar Empty Toggle** and **Sidebar Trash Hide** plugins (archived under `plugins/_archive/`). For movable theme-colored separators, see <a href="../sidebar-separators/" target="_blank" rel="noopener noreferrer">Sidebar Separators</a>.

Plugins are made with 🤍 for the Thymer community. Free to use, fork, and hack on for <a href="LICENSE" target="_blank" rel="noopener noreferrer">non-commercial use</a>.

Plug-ins take effort, hours, and credits to build. If you find them helpful for you and your workflows, a star ⭐ on the repo, a <a href="https://buymeacoffee.com/akaready" target="_blank" rel="noopener noreferrer">coffee</a> ☕, and a link back to <a href="https://akaready.com" target="_blank" rel="noopener noreferrer">@akaready</a> 🔗 all go a long way. Optional of course, but always appreciated.

Enjoy! 🙏

<p align="left">
  <a href="https://buymeacoffee.com/akaready" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="40" alt="Buy me a coffee">
  </a>
</p>

![Sidebar Tweaks plugin UI](./sidebar-tweaks.png)

&nbsp;

## 📦 Install

**Recommended:** In Thymer, open **Plugins → Add plugin → Install from URL**, paste `https://github.com/akaready/thymer-sidebar-tweaks`, then **Load Plugin** → **Install**. Updates appear under **Plugins → Check for updates**.

**Plugins Manager:** Use the [Thymer Plugins Manager](https://github.com/ahpatel/thymer-plugins-manager) and install via [this repo's URL](https://github.com/akaready/thymer-sidebar-tweaks) for automatic updates.

**Manual:** copy <a href="plugin.js" target="_blank" rel="noopener noreferrer"><code>plugin.js</code></a> and <a href="plugin.json" target="_blank" rel="noopener noreferrer"><code>plugin.json</code></a> from this repo into Thymer's plugin editor.


&nbsp;

## ✨ What It Does

### Show/hide items

Listed top → bottom as in the sidebar: collapse arrow, Search, Jump, Tasks, Today, dividers, Collections, collection option menus, Tags, Trash. Hiding Collections takes the records of any expanded collection with it.

### Behavior

- Click empty sidebar to collapse/expand (on by default)
- Pin Tags to bottom
- Show calendar — a calendar in the sidebar; click a day to open its Journal (see Credits)

#### Calendar styles

Two styles, chosen separately for **desktop** and **mobile**, because a 7×6 grid does not fit a mobile drawer sidebar:

- **Month** — the full grid. The desktop default.
- **Strip** — the same grid with the other weeks scrolled away: one row of days, a day at a time. The mobile default.

Same fonts, columns and spacing in both, so switching only changes how many weeks you can see.

- **Click the weekday letters** (MO TU WE…) to switch styles straight from the sidebar — it saves the choice for whichever device you are on.
- **Click the month name** to jump back to today, in either style and in the pop-out.
- The strip scrolls by wheel, trackpad, touch or dragging, and lands on a whole day once you stop. Today rests in the second slot, so yesterday stays in view.
- Scrolling past the end of a month stops there; one more deliberate nudge rolls into the next month, and the month name rolls over with it.
- Today is outlined; the day your Journal is currently showing stays filled.
- **Strip returns to today** (on by default) slides back to today after ten seconds of not scrolling — only while the current month is showing, and never after you have picked a day.

#### Collapsed sidebar

The calendar becomes a compact date block — month, weekday, day — taking exactly the room it had when expanded, so collapsing moves the sidebar sideways and not up. Click it and the full month eases out beside the rail, without expanding the sidebar; double-click to jump straight to today's Journal.

For the rest of the sidebar to hold still through a collapse, turn on **Collection row height** (Layout) — collapsed rows lose the hover buttons that set their height and shrink by ~8px otherwise.

#### Keyboard picker

Bind **Keyboard picker shortcut** and the combo drops a highlight on today: ←/→ move a day, ↑/↓ a week, and stepping past the edge of a month carries on into the next one. Enter opens that day's Journal just as a click would; Escape closes. Collapsed, it opens the pop-out and works the same way.

### Layout

Panel-animation toggle, plus optional tuned widths: collapsed sidebar, expanded sidebar, and right-click context menu.


&nbsp;

## 🙌 Credits

The **Show calendar** widget is by <a href="https://github.com/gitdaveuk" target="_blank" rel="noopener noreferrer">Dave (@gitdaveuk)</a>, integrated with credit and thanks from his <a href="https://github.com/gitdaveuk/thymer-sidebar-calendar" target="_blank" rel="noopener noreferrer">thymer-sidebar-calendar</a> plugin — check it out standalone if you just want the calendar. 🗓️ The Month style is Dave's, unchanged; the Strip style was added here.

&nbsp;

## 📊 Anonymous Usage Counter

This plugin pings a <a href="https://www.goatcounter.com/" target="_blank" rel="noopener noreferrer">privacy-respecting counter</a> on first install and once per day of active use. It exists so I can see which plugins are worth continuing to invest in — both "did anyone install it" and "is anyone still using it after a week." Combined with the coffee donations, this is what tells me whether to keep building. It tracks the plugin slug only, no other telemetry or user data, and you can see exactly what I see on the <a href="https://thymer-plugins.goatcounter.com" target="_blank" rel="noopener noreferrer">public dashboard</a>.

**Opt out:** Do Not Track, or `localStorage.setItem('tps-telemetry-opt-out','1')` in the console.
