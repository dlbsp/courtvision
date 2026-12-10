# CourtVision — NFHS Half-Court Play Designer

**CourtVision** is a mobile-first, installable Progressive Web App (PWA) built for youth basketball coaching. It uses a **Tap-Player-First** workflow so coaches can sketch, animate, organize, and share half-court plays quickly from a phone, tablet, or desktop browser.

- **Live App:** `https://dlbsp.github.io/courtvision/`
- **Format:** Single-file HTML, CSS, and JavaScript application (`index.html`) with inline PWA manifest, dynamically generated PNG icons, and offline service worker support.

---

## Core Coaching Features

- **Proportional NFHS Court & Orientation Control:** Renders a proportional high-school half-court with out-of-bounds inbound aprons and supports flipping the basket orientation (Top/Bottom) and toggling defensive players or court elements in **Settings (⚙️)**.
- **Tap-Player-First Play Building:**
  - **Setup Pos:** Drag offensive players (and out-of-bounds inbounders) into starting alignments.
  - **Action Paths:** Tap a player to choose actions (such as Dribble, Pass, Cut, Move, or Screen), tap a destination, and bend quadratic Bezier curve handles to shape paths cleanly.
  - **Multi-Step Timeline:** Add or delete steps, step forward/backward (`<` / `>`), play/pause animations, loop sequences, and adjust playback speed (`1.0x`, etc.).
  - **Undo / Clear & Path Toggle:** Quickly step back edits, clear a play, or toggle path visibility.
- **Play Options, "Save As," and "Set" Grouping:**
  - **Save vs. Save As:** **Save** updates the active play; **Save As** (or **+ Option** in **My Plays**) clones the play so you can keep a base alignment/option intact while branching read-and-react options (e.g., *Tiger - Option 1*, *Tiger - Option 2*).
  - **Series / Set Organization:** Tag plays with a **Set** name (or use shared naming prefixes) to group related options together inside **My Plays**.
  - **In-Play Series Switcher:** Flip directly between plays in the same set without going back to the play list.
- **Play Cards & Playbook Sharing:**
  - **Card Export:** Export a play diagram as a PNG image for quick sharing with coaches, players, or parents.
  - **Export / Import Playbook:** Export your saved playbook as a `.json` file or copyable text code, and import playbooks on another device.

---

## Installing on Phones & Computers

### iPhone / iPad (Safari)
1. Open `https://dlbsp.github.io/courtvision/` in **Safari**.
2. Tap the **Share** button (square with an up arrow).
3. Tap **Add to Home Screen**, then tap **Add**.

### Android (Chrome)
1. Open `https://dlbsp.github.io/courtvision/` in **Chrome**.
2. Tap the **⋮** menu (or open **Settings (⚙️)** inside the app and tap **Install App Now**).
3. Select **Install app** or **Add to Home screen**.

### Desktop (Chrome / Edge)
1. Open `https://dlbsp.github.io/courtvision/`.
2. Click the **Install** icon in the address bar (or use the browser menu to install/create a shortcut).

---

## How Data & Updates Work

- **Local Device Storage (`localStorage`):** Saved plays, sets, and settings are stored locally in each user's browser on their own device. Players or teammates experimenting on their own devices will not overwrite your master playbook.
- **Distributing Plays to the Team:** Create and refine your plays, export the playbook from **Settings (⚙️)** or **My Plays**, send the file/code to your team, and have them import it into their app.
- **Pushing App Updates (GitHub Pages):**
  1. Replace `index.html` in the repository folder with the updated build.
  2. Commit and push to `main` via **GitHub Desktop**.
  3. GitHub Pages publishes the update automatically (usually within a minute). Existing `localStorage` plays on installed devices remain intact across code updates.

---

## Troubleshooting & Notes

- **404 on GitHub Pages:** Confirm `index.html` is at the root of the repository (not nested inside a duplicate subfolder) and **Settings → Pages** is set to deploy from the `main` branch at `/ (root)`.
- **Touch Offset on Mobile:** If taps feel slightly shifted while drawing or selecting on a phone or tablet, adjust the **Finger Offset** setting inside **Settings (⚙️)**.