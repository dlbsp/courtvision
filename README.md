# 🏀 CourtVision — Interactive Basketball Playbook & Whiteboard

**CourtVision** is a lightweight, zero-dependency, browser-based basketball coaching whiteboard and animated playbook designer built inside a single HTML file. Draw plays, choreograph multi-step player movements and ball passes, group plays into series/sets, and export clean, print-ready play cards—all offline in your browser.

---

## ✨ Key Features

* **Interactive Half-Court & Full-Court Canvas**
  * Instant toggle between **Half Court** and **Full Court** views with realistic NCAA/FIBA-style markings, restricted area arcs, 3-point lines, and bench overlays.
  * Smooth drag-and-drop positioning for **5 Offense Players**, **5 Defense Players**, and the **Basketball**.
  * **Customizable Player Labels & Roster (`Settings`):** Switch offensive player tokens between **Numbers (`1–5`)**, **Positions (`PG–C`)**, or a **Custom Roster** (e.g., player names or jersey numbers), plus toggle generic `X` vs. numbered `X1–X5` defender labels.

* **Multi-Step Play Choreography & Animation**
  * Break any play down into sequential **Steps** (e.g., *1. Entry Pass → 2. Pin Down → 3. Corner Skip*).
  * Add per-step coaching notes that display dynamically during playback.
  * Smooth animated playback with **Play / Pause**, **Step Forward / Back**, **Loop**, and adjustable **Animation Speed** (`0.5x` to `2.0x`).

* **Tactical Drawing Tools**
  * **Select / Move:** Reposition players and the ball per step.
  * **Cut / Run:** Solid directional movement arrows.
  * **Dribble:** Wavy dribble-drive paths.
  * **Pass:** Dashed pass trajectories.
  * **Screen:** Perpendicular screen/pick bars.
  * **Zone / Highlight:** Shaded tactical regions.
  * **Freehand & Text Callouts:** Annotate reads, options, and spacing cues directly on the floor, with full **Undo**, **Clear Drawings**, and **Flip Horizontal** mirror support.

* **Playbook Management & Series Grouping (`My Plays`)**
  * **Save & Save As:** Save edits directly to the active play or duplicate variations using **Save As** (e.g., *"Horns Flare"* → *"Horns Flare - Backdoor Counter"*).
  * **Series / Set Organization:** Group related plays into collapsible sets (e.g., *Horns Series*, *BLOB*, *Zone Offense*).
  * **Search & Filter:** Quickly find plays using the live search bar, set filter pills, and **Collapse/Expand Sets** toggle.
  * **In-Play Series Switcher:** Jump seamlessly between variations within the same series right from the main workspace header without opening the modal.

* **Print-Ready Play Cards & Play Sheets (`Card`)**
  * Generate multi-step visual play sheets with step diagrams, movement vectors, and coaching notes.
  * Choose **2-Across, 3-Across, or 4-Across** step layouts.
  * Toggle between **Dark Card** (screen/social sharing) and **White Print Sheet** (ink-saving black-and-white court lines).
  * Download as a high-resolution **PNG image** or use **Print Sheet** to print clean, multi-page play packets directly from your browser.

* **JSON Backup & Sharing**
  * Export your entire custom playbook to a `.json` file for backup or sharing with assistant coaches, and import playbooks anytime.

---

## 🚀 Quick Start

1. **Open the App:** Double-click `index.html` in any modern web browser (Chrome, Safari, Edge, Firefox)—no installation, server, or internet connection required.
2. **Load or Build a Play:**
   * Open **My Plays** to explore built-in sample plays or click **+ New Play** to start from a clean formation.
   * Drag players into their starting spots for **Step 1**, add movement arrows, and write coaching notes.
3. **Add Steps & Animate:** Click **+ Add Step** to build the next phase of the action, then press **Play** (or `Spacebar`) to watch the play run.
4. **Save & Export:** Click **Save** to store your play locally in your browser, or open **Card** to export a PNG or print a play sheet.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause animation |
| `←` / `→` | Previous / Next step |
| `1` – `7` | Switch active drawing tool |
| `Ctrl/Cmd + Z` | Undo last drawing annotation |

---

## 📁 Project Structure

```text
courtvision/
├── index.html   # Complete standalone application (HTML, CSS, and Canvas engine)
└── README.md    # Documentation & usage guide
```

---

## 💾 Data & Privacy

All plays and roster settings are saved locally in your browser via `localStorage`. Nothing is uploaded to external servers—use the **Export JSON** feature in **My Plays** to back up or transfer your playbook between devices.