# To-Do List Life Dashboard — Project Spec for Kiro

## Project Overview
Build a **To-Do List Life Dashboard**: a simple single-page web dashboard that helps users organize their day. It shows the current time/date with a greeting, a focus timer, a to-do list, and quick links to favorite websites.

## Technical Constraints (TC)
- **TC-1: Technology Stack**
  - HTML for structure
  - CSS for styling
  - Vanilla JavaScript only (no frameworks like React, Vue, etc.)
  - No backend server required
- **TC-2: Data Storage**
  - Use the browser's Local Storage API
  - All data must be stored client-side only
- **TC-3: Browser Compatibility**
  - Must work in modern browsers (Chrome, Firefox, Edge, Safari)
  - Should work as a standalone web app or browser extension

## Non-Functional Requirements (NFR)
- **NFR-1 Simplicity:** Clean, minimal interface. Easy to understand and use. No complex setup. No test setup required.
- **NFR-2 Performance:** Fast load time, responsive UI interactions, no noticeable lag when updating data.
- **NFR-3 Visual Design:** User-friendly aesthetic, clear visual hierarchy, readable typography.

## Folder Structure Rules
```
/
├── index.html
├── css/
│   └── style.css   (only ONE CSS file allowed)
├── js/
│   └── script.js   (only ONE JS file allowed)
└── .kiro/           (must be included when pushed to GitHub)
```

## Visual Design Spec (must match the reference example exactly)

**Overall background:** full-page diagonal gradient from deep blue/indigo (top-left) to purple/violet (bottom-right).

**Layout:** centered card container (~500–550px wide), containing:

1. **Top Card — Greeting (full width)**
   - White rounded-corner card
   - Centered text, stacked vertically:
     - Large, bold, light-blue/indigo monospace-style clock showing live time as `HH:MM:SS`
     - Below it, smaller gray text with the full date, e.g. `Tuesday, January 27, 2026`
     - Below that, bold black greeting text, e.g. `Good Morning` (changes based on time of day)

2. **Middle Row — two cards side by side (Focus Timer left, Tasks right)**
   - **Focus Timer Card (white, rounded corners)**
     - Heading: "Focus Timer" (bold, left-aligned)
     - Large centered timer display `25:00` in blue, monospace-style large font
     - Three pill-shaped buttons in a row below, centered: `Start` (filled blue), `Stop` (light gray), `Reset` (light gray)
   - **Tasks Card (white, rounded corners)**
     - Heading: "Tasks" (bold, left-aligned)
     - Input row: text input "Add a new task..." (left, flexible width) + blue "Add" button (right)
     - Task list below: each row = checkbox + task text (left) + red "Delete" button (right)

3. **Bottom Card — Quick Links (full width, below the two middle cards)**
   - White rounded-corner card
   - Heading: "Quick Links" (bold, left-aligned)
   - Input row: "Link name" text input + "URL" text input + blue "Add Link" button
   - Below: row of pill-shaped blue buttons, one per saved link (e.g. `Google ×`, `Gmail ×`, `Calendar ×`), each with a small "×" remove icon on the right side of the pill. Clicking the main button opens the link in a new tab; clicking "×" removes it.

**Color palette:**
- Page background: gradient `#4338CA` → `#7C3AED` (indigo to purple), diagonal
- Cards: white `#FFFFFF`, rounded corners (`border-radius: 12–16px`), subtle shadow
- Primary accent / buttons: blue `#4F6EF7` (or similar indigo-blue)
- Secondary buttons (Stop/Reset): light gray `#E5E7EB` with dark text
- Delete button: red `#EF4444` with white text
- Body text: dark gray/black for headings, medium gray for secondary text (date)
- Font: clean sans-serif (e.g., system-ui, "Segoe UI", "Inter")

**Spacing:** generous padding inside cards (~20–24px), consistent gap between cards (~16–20px), rounded corners throughout, soft drop shadows on all white cards.

**Responsiveness:** On narrow/mobile screens, the Focus Timer and Tasks cards stack vertically instead of side by side.

## Required Features (MVP)

### 1. Greeting
- Show current time (live, updating every second) and current date
- Show a greeting based on time of day (e.g., "Good Morning" before 12:00, "Good Afternoon" 12:00–17:59, "Good Evening" after 18:00)

### 2. Focus Timer
- 25-minute countdown timer
- Start, Stop, and Reset buttons
- Timer display updates live in `MM:SS` format

### 3. To-Do List
- Add new tasks
- Edit existing tasks
- Mark tasks as done (checkbox, with strikethrough or visual indicator when checked)
- Delete tasks
- Persist all tasks in Local Storage so they remain after page reload

### 4. Quick Links
- Add buttons that link to favorite websites (name + URL)
- Clicking a quick link button opens the website in a new tab
- Ability to remove a quick link
- Quick links must be saved in Local Storage

## Challenges (Choose 3 of the 5 below)
- Light / Dark mode toggle
- Custom name in greeting (e.g., "Good Morning, Alex")
- Change Pomodoro/focus timer duration (custom minutes input)
- Prevent duplicate tasks (don't allow adding the same task text twice)
- Sort tasks (e.g., by status, alphabetically, or by date added)

> Note for Kiro: Implement exactly 3 of the above 5 challenges, clearly noting in code comments which 3 were chosen.

## Git & Deployment Workflow
1. Use GitHub Desktop to commit and push the project.
2. Repository naming format: `CodingCamp-[batch date (ddmmmyy)]-[participantname]`
   - Example: `CodingCamp-1June26-yamaroni`
   - Batch date = first day of the course (not the day the assignment is finished)
3. Push the code to GitHub, including the `.kiro` folder.
4. Publish the website using GitHub Pages.

## Deliverables Checklist
- [ ] `index.html`, `css/style.css` (one file only), `js/script.js` (one file only)
- [ ] `.kiro` folder included in the repo
- [ ] Greeting with live time, date, and time-based message
- [ ] Working 25-minute Focus Timer (Start/Stop/Reset)
- [ ] To-Do List with Add/Edit/Done/Delete, persisted in Local Storage
- [ ] Quick Links with Add/Open/Remove, persisted in Local Storage
- [ ] Exactly 3 of the 5 challenge features implemented
- [ ] Visual design matches the reference layout and colors above
- [ ] Repo pushed to GitHub and published via GitHub Pages
