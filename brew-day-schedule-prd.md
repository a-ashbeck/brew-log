# Product Requirements Document: Interactive Brew Day Schedule Dashboard

**Author:** Alan Washbeck & Claude
**Date:** April 6, 2026
**Version:** 1.0
**Status:** Draft

---

## 1. Overview

### 1.1 Product Summary

The Interactive Brew Day Schedule Dashboard is a self-contained, single-file HTML application that helps homebrewers plan, execute, and log their brew days. The user enters recipe parameters (grain bill, hop schedule, mash profile, etc.) into a customizable template, and the app generates a fully timed brew day schedule. During the brew, the dashboard provides live countdown timers with audio alerts, a visual timeline showing progress through each phase, and a logging panel for recording actual measurements against planned targets. At the end of the session, it produces a summary comparing planned vs. actual performance, exportable for long-term brew logging.

### 1.2 Problem Statement

Brew days involve dozens of time-sensitive, overlapping steps — heating strike water, mashing at specific temperatures, sparging, timed hop additions during the boil, chilling, and pitching yeast. Brewers currently juggle phone timers, handwritten notes, recipe printouts, and memory to stay on track. Missed hop additions, overshot mash temps, and forgotten gravity readings are common. There's no single tool that combines scheduling, live timers, and structured logging in a lightweight, offline-capable format.

### 1.3 Goals

- Reduce brew day errors (missed timers, forgotten steps, unrecorded measurements)
- Provide a single-screen command center for the entire brew day
- Enable structured data capture for post-brew analysis and recipe iteration
- Work on any device (phone, tablet, laptop) without installation or network dependency
- Be fast to set up — a brewer should go from opening the file to a running schedule in under 5 minutes

### 1.4 Non-Goals

- Recipe formulation or style calculation (IBU, SRM, ABV estimation) — this is a scheduling and logging tool, not a recipe calculator
- Persistent storage across sessions — each brew day is self-contained; export handles long-term storage
- Multi-user collaboration or cloud sync
- Integration with brewing hardware (temperature probes, refractometers, etc.)
- Inventory or ingredient management

---

## 2. Target Users

### 2.1 Primary Persona: The Organized Homebrewer

An intermediate-to-advanced homebrewer (all-grain or extract+specialty grain) who brews 1–4 times per month, wants to improve consistency and repeatability, and values structured data about their process. They already have a recipe in mind (from a recipe app, a book, or their own formulation) and want a tool to execute it precisely.

### 2.2 Secondary Persona: The Competition Brewer

A homebrewer targeting BJCP competition entries who needs tight process control. They care deeply about hitting target temps, gravities, and volumes at every stage. The planned-vs-actual logging is their primary draw — it helps them identify process variables that affect final beer quality.

### 2.3 Usage Context

- Used on brew day, typically in a garage, kitchen, or outdoor brew station
- Device is often wet, hands are often occupied — **touch-friendly, large-tap-target UI is essential**
- Screen may be in direct sunlight or dimly lit — **high contrast and legibility matter**
- Brew days last 4–7 hours — the app must be stable for extended sessions without refresh
- Often used on a phone propped up near the brew kettle, or a tablet on a shelf

---

## 3. Functional Requirements

### 3.1 Recipe Setup Panel

The entry point of the application. The user configures their brew day parameters before starting the schedule.

#### 3.1.1 Batch Configuration

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| Batch name | Text | (empty) | Free text, used in export headers |
| Brew date | Date | Today | Auto-populated |
| Batch size (target) | Number (gal/L) | 5 gal | Unit toggle: gallons / liters |
| Brewing method | Select | All-Grain | Options: All-Grain, BIAB, Extract, Partial Mash |

#### 3.1.2 Mash Configuration

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| Strike water volume | Number (gal/L) | (calculated or manual) | Optional auto-calc based on grain weight |
| Strike water temp | Number (°F/°C) | 164°F | Unit toggle |
| Mash steps | Repeatable group | 1 step | Each step: name, target temp, duration (min) |
| Mash-out | Toggle + temp + duration | Off | Optional mash-out step |
| Sparge method | Select | Batch | Options: Batch, Fly, No Sparge (BIAB) |
| Sparge water volume | Number | (manual) | Hidden if No Sparge |
| Sparge water temp | Number | 170°F | Hidden if No Sparge |

**Mash steps** should support multi-step mashes (e.g., protein rest at 122°F for 20 min → saccharification at 152°F for 60 min → mash-out at 168°F for 10 min). Each step is a row with: step name (text), target temperature (number), and duration in minutes (number). Users can add/remove steps dynamically.

#### 3.1.3 Boil Configuration

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| Boil duration | Number (min) | 60 | Common values: 30, 60, 90, 120 |
| Hop additions | Repeatable group | 1 addition | Each: name, amount, unit (oz/g), time (min from end) |
| Other boil additions | Repeatable group | 0 | Each: name, amount, time (min from end) — for Irish moss, nutrients, spices, etc. |
| Whirlpool / hop stand | Toggle + duration + temp | Off | Optional post-boil rest |

**Hop additions** use the standard convention of "minutes remaining in boil" (e.g., a 60-minute addition goes in at the start of a 60-minute boil; a 5-minute addition goes in with 5 minutes left). The schedule engine must convert these to absolute timestamps relative to boil start.

#### 3.1.4 Fermentation & Post-Boil

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| Target OG | Number (SG) | 1.050 | Specific gravity format (1.XXX) |
| Chill method | Select | Immersion | Options: Immersion Chiller, Plate Chiller, Ice Bath, No-Chill |
| Target pitch temp | Number (°F/°C) | 66°F | Yeast pitch temperature |
| Yeast strain | Text | (empty) | Free text for reference |
| Fermentation temp | Number (°F/°C) | 66°F | For reference/logging |

#### 3.1.5 Custom Steps

Users should be able to add freeform custom steps at any phase (pre-mash, during mash, during boil, post-boil). Each custom step has: a name, a phase it belongs to, a time offset (from phase start or end), and a duration.

#### 3.1.6 Setup UX Requirements

- All fields should have sensible defaults so a simple brew can be set up quickly
- "Quick setup" presets for common configurations: Standard All-Grain (single infusion, 60 min boil), BIAB (no sparge, 60 min boil), Extract (no mash, 60 min boil)
- Form validation: no negative times, temps in plausible ranges, at least one mash step if all-grain
- A prominent "Generate Schedule" button that transitions to the active brew day view
- The setup panel should be collapsible/hideable once the schedule is generated, but editable if the user needs to make last-minute changes before starting timers

---

### 3.2 Visual Timeline

A persistent, scrollable visual representation of the entire brew day showing all steps from start to finish.

#### 3.2.1 Layout

- **Vertical timeline** (top = start, bottom = finish), optimized for mobile scrolling
- Each step is a block/card on the timeline, sized proportionally to its duration
- Steps are grouped and color-coded by phase:
  - **Prep** (heating strike water): Blue-gray
  - **Mash** (all mash steps): Amber/gold
  - **Sparge**: Light amber
  - **Boil**: Red/orange
  - **Chill**: Cool blue
  - **Pitch & Cleanup**: Green
- Hop additions and other boil additions appear as marker pins along the boil block, positioned at the correct time offset
- A **"you are here" indicator** (highlighted bar or pulsing dot) shows the current position in the schedule based on elapsed time
- Total estimated brew day duration displayed at the top

#### 3.2.2 Step Cards

Each step card on the timeline shows:

- Step name (e.g., "Mash Step 1: Saccharification")
- Target temperature (if applicable)
- Duration
- Countdown (if active) or time until start (if upcoming)
- Status indicator: upcoming (dimmed), active (highlighted + animated border), completed (checkmark), skipped (strikethrough)

#### 3.2.3 Interaction

- Tapping/clicking a step card expands it to show full details and the logging form for that step
- Completed steps collapse but remain visible with a summary of actuals logged
- The timeline auto-scrolls to keep the active step visible, but the user can freely scroll to review past or future steps
- Pinch-to-zoom or a zoom slider to adjust the timeline scale (useful for long brew days)

#### 3.2.4 Responsive Behavior

- On mobile (< 768px): Full-width vertical timeline, step cards stack
- On tablet (768–1024px): Timeline on the left (40%), detail/logging panel on the right (60%)
- On desktop (> 1024px): Timeline on the left (30%), detail/logging panel in the center (40%), summary panel on the right (30%)

---

### 3.3 Live Countdown Timers

Real-time countdown timers that track the active step and alert the brewer when action is needed.

#### 3.3.1 Timer Display

- **Primary timer**: Large, prominent display showing the countdown for the currently active step (e.g., "Mash Rest: 42:17 remaining")
- **Next-up preview**: Below the primary timer, show the next 1–2 upcoming steps and their estimated start times
- The primary timer should be visible at all times — sticky/fixed position at the top of the viewport on mobile, persistent in the header area on desktop
- Timer format: `MM:SS` for steps under 1 hour, `H:MM:SS` for longer steps
- Color transitions: green (> 50% remaining) → yellow (< 25% remaining) → red (< 2 minutes remaining) → flashing (time's up)

#### 3.3.2 Timer Controls

- **Start/Pause**: Toggle button on the active timer. Pausing freezes all timers and the schedule. A visible "PAUSED" state indicator prevents confusion.
- **Skip Step**: Advance to the next step immediately. Requires a confirmation tap (to prevent accidental skips). The skipped step is logged with actual duration and a "skipped" flag.
- **Add Time**: +1 min, +5 min buttons on the active timer for when things run long (e.g., slow sparge, mash needs more time)
- **Reset Step**: Reset the current step's timer to its original duration. Confirmation required.

#### 3.3.3 Audio & Visual Alerts

- **Step completion alert**: Audio chime + screen flash when a step's timer reaches zero
- **Hop addition alerts**: Distinct audio tone (different from step completion) that fires when it's time to add hops during the boil. Should fire 30 seconds before the addition time as a heads-up, then again at the exact time.
- **Pre-alerts**: Optional 5-minute and 1-minute warnings before step completion (configurable in settings)
- Audio should use the Web Audio API with a simple synthesized tone — no external audio files needed
- A **mute toggle** in the header for environments where audio isn't wanted (with a visual-only flash mode as fallback)
- Alerts should work even if the phone screen is dimmed (use `Notification` API where available, fall back to audio-only)

#### 3.3.4 Multi-Timer Awareness

Some brew day steps overlap (e.g., heating sparge water while mashing). The timer system must handle:

- Concurrent steps: Show the primary timer for the "main" step (mash) but display a secondary badge or mini-timer for background tasks (heating sparge water)
- The schedule engine determines which steps can overlap based on phase logic (see §4.2)

---

### 3.4 Actuals Logging Panel

A structured data-entry interface for recording what actually happened at each step, enabling post-brew comparison with the plan.

#### 3.4.1 Logging Fields by Phase

**Pre-Mash:**

| Measurement | Type | Unit | Notes |
|-------------|------|------|-------|
| Actual strike water volume | Number | gal/L | |
| Actual strike water temp | Number | °F/°C | |

**Mash (per step):**

| Measurement | Type | Unit | Notes |
|-------------|------|------|-------|
| Actual mash temp (start) | Number | °F/°C | Temp after dough-in |
| Actual mash temp (end) | Number | °F/°C | Temp at end of rest |
| Actual step duration | Auto-filled | min | From timer, editable |
| pH reading | Number | pH | Optional |
| Notes | Text | — | Free text |

**Pre-Boil:**

| Measurement | Type | Unit | Notes |
|-------------|------|------|-------|
| Pre-boil volume | Number | gal/L | |
| Pre-boil gravity | Number | SG | |

**Boil:**

| Measurement | Type | Unit | Notes |
|-------------|------|------|-------|
| Actual boil duration | Auto-filled | min | From timer |
| Hop addition confirmations | Checkbox per addition | — | Tap to confirm each addition was made |
| Notes | Text | — | Free text (e.g., "vigorous boil", "added 0.5 gal water") |

**Post-Boil / Chill:**

| Measurement | Type | Unit | Notes |
|-------------|------|------|-------|
| Post-boil volume | Number | gal/L | |
| Original gravity (OG) | Number | SG | **Key metric** |
| Actual pitch temp | Number | °F/°C | |
| Volume into fermenter | Number | gal/L | |
| Notes | Text | — | |

#### 3.4.2 Logging UX

- Logging fields appear contextually — only the fields relevant to the current or selected step are shown
- **Large input fields and buttons** — designed for use with wet/gloved hands on a touchscreen
- Number inputs use `inputmode="decimal"` for mobile numeric keyboards
- Tap-to-log: common values (e.g., "152°F", "1.050") can be tapped from quick-select chips based on the planned values (±common offsets)
- Auto-save: all entries are stored in the in-memory state immediately on input (no explicit save button needed)
- Logged values appear inline on the timeline step cards as they're entered

#### 3.4.3 Planned vs. Actual Display

- Each logged value is displayed alongside the planned value with a delta indicator
- Color coding: green if within acceptable range, yellow if slightly off, red if significantly off
- Acceptable ranges (configurable, with defaults):
  - Temperature: ±2°F (green), ±5°F (yellow), > ±5°F (red)
  - Gravity: ±0.002 (green), ±0.005 (yellow), > ±0.005 (red)
  - Volume: ±0.25 gal (green), ±0.5 gal (yellow), > ±0.5 gal (red)
  - Time: ±2 min (green), ±5 min (yellow), > ±5 min (red)

---

### 3.5 Summary & Export

A post-brew-day summary view and data export functionality.

#### 3.5.1 Summary View

Displayed when the user taps "End Brew Day" (available after the pitch step is completed/skipped). Contains:

- **Header**: Batch name, brew date, total brew day duration (wall clock)
- **KPI cards** (at a glance):
  - OG: Planned vs. Actual (with delta and efficiency estimate if pre-boil gravity was logged)
  - Total time: Planned vs. Actual
  - Mash temp accuracy: Average deviation across mash steps
  - Hop addition accuracy: X of Y additions confirmed on time
- **Phase-by-phase breakdown**: A table or card layout showing each step with planned vs. actual values side by side
- **Notes compilation**: All free-text notes concatenated chronologically
- **"What went well / What to improve" prompt**: Two optional text fields for the brewer's subjective assessment

#### 3.5.2 Export Options

- **Print view**: A clean, printer-friendly CSS layout triggered by a "Print Summary" button (uses `@media print` styles)
- **JSON export**: Download a structured JSON file containing all recipe parameters, schedule, and logged actuals. File named `{batch-name}-{date}.json` (e.g., `west-coast-ipa-2026-04-06.json`)
- **Markdown export**: Download a human-readable `.md` file formatted as a brew log entry, suitable for pasting into a notes app or brewing journal
- **Copy to clipboard**: One-tap copy of the markdown summary

#### 3.5.3 JSON Schema (Export)

```json
{
  "version": "1.0",
  "batchName": "string",
  "brewDate": "YYYY-MM-DD",
  "brewMethod": "string",
  "targetBatchSize": { "value": 0, "unit": "gal" },
  "mash": {
    "steps": [
      {
        "name": "string",
        "targetTemp": { "value": 0, "unit": "F" },
        "targetDuration": 0,
        "actualTempStart": null,
        "actualTempEnd": null,
        "actualDuration": null,
        "pH": null,
        "notes": ""
      }
    ],
    "spargeMethod": "string",
    "spargeVolume": { "value": 0, "unit": "gal" },
    "spargeTemp": { "value": 0, "unit": "F" }
  },
  "boil": {
    "targetDuration": 0,
    "actualDuration": null,
    "hopAdditions": [
      {
        "name": "string",
        "amount": { "value": 0, "unit": "oz" },
        "timeFromEnd": 0,
        "confirmed": false,
        "actualTime": null
      }
    ],
    "otherAdditions": []
  },
  "measurements": {
    "strikeWaterVolume": { "planned": null, "actual": null },
    "strikeWaterTemp": { "planned": null, "actual": null },
    "preBoilVolume": { "planned": null, "actual": null },
    "preBoilGravity": { "planned": null, "actual": null },
    "og": { "planned": null, "actual": null },
    "pitchTemp": { "planned": null, "actual": null },
    "volumeIntoFermenter": { "planned": null, "actual": null }
  },
  "timeline": [
    {
      "stepId": "string",
      "name": "string",
      "phase": "string",
      "plannedStart": 0,
      "plannedDuration": 0,
      "actualStart": null,
      "actualDuration": null,
      "status": "completed|skipped",
      "notes": ""
    }
  ],
  "summary": {
    "totalPlannedDuration": 0,
    "totalActualDuration": null,
    "wentWell": "",
    "toImprove": ""
  }
}
```

---

## 4. Schedule Engine (Business Logic)

### 4.1 Schedule Generation

When the user clicks "Generate Schedule," the engine builds an ordered list of steps with computed start times and durations. The algorithm:

1. **Step 0 — Heat Strike Water**: Duration estimated at 20 minutes (user-configurable). Start time = T+0.
2. **Step 1..N — Mash Steps**: Sequential. First mash step starts at T + strike water heat time. Each subsequent step starts when the previous ends. Durations from user input.
3. **Step N+1 — Sparge** (if applicable): Starts after last mash step. Duration configurable (default: 15 min for batch, 30 min for fly, 0 for BIAB/no sparge).
4. **Background: Heat Sparge Water**: Parallel step that starts during the mash (timed so water is ready by sparge start). Duration estimated at 20 min. If mash duration ≥ 20 min, starts at (sparge start - 20 min). Otherwise, starts at mash start.
5. **Step N+2 — Heat to Boil**: Starts after sparge. Duration estimated at 15 minutes (configurable).
6. **Step N+3 — Boil**: Duration from user input. Hop additions are sub-events within the boil, positioned at `(boil duration - addition time from end)` minutes after boil start.
7. **Step N+4 — Whirlpool/Hop Stand** (if enabled): Starts after boil. Duration from user input.
8. **Step N+5 — Chill**: Starts after boil (or whirlpool). Duration estimated at 20 minutes (configurable).
9. **Step N+6 — Transfer & Pitch**: Starts after chill. Duration estimated at 10 minutes.
10. **Step N+7 — Cleanup**: Starts after pitch. Duration estimated at 30 minutes.

Custom steps are inserted at their configured phase and offset.

### 4.2 Parallel Step Handling

Some steps can run concurrently. The engine tags each step with a `parallel` flag and a `track` identifier:

- **Main track**: The primary sequential steps (mash → sparge → boil → chill → pitch → cleanup)
- **Background track**: Steps that run alongside the main track (e.g., heating sparge water during mash)

The timeline visualization renders parallel steps side by side. The timer system tracks both tracks but gives primary display to the main track.

### 4.3 Timer State Machine

Each step has a state:

```
UPCOMING → ACTIVE → COMPLETED
              ↓
           PAUSED → ACTIVE
              ↓
           SKIPPED
```

Transitions:

- `UPCOMING → ACTIVE`: Triggered when the previous step completes (auto-advance), or manually by the user
- `ACTIVE → PAUSED`: User taps Pause
- `PAUSED → ACTIVE`: User taps Resume
- `ACTIVE → COMPLETED`: Timer reaches zero (auto) or user taps "Complete Step" (manual)
- `ACTIVE → SKIPPED` / `UPCOMING → SKIPPED`: User taps Skip + confirms

### 4.4 Auto-Advance vs. Manual Advance

The default behavior is **semi-auto**: when a step's timer expires, the alert fires and the step is marked completed, but the next step requires a user tap to start. This gives the brewer a moment to log actuals and confirm readiness.

An optional "full auto-advance" setting starts the next step immediately on timer expiration (useful for the boil phase where hop additions need precise timing).

---

## 5. Non-Functional Requirements

### 5.1 Performance

- Initial page load and render: < 1 second on a modern phone
- Timer accuracy: Drift < 1 second per hour (use `performance.now()` or periodic correction against `Date.now()`)
- Smooth scrolling and transitions: 60 fps on a mid-range phone (2022 or newer)
- No memory leaks over a 7-hour session — all state in a single JS object, no growing arrays or listeners

### 5.2 Reliability

- The app must not crash or lose state if the user switches away from the browser tab and returns
- Timers should continue counting while the tab is backgrounded (use `requestAnimationFrame` + `Date.now()` correction on visibility change, not `setInterval` alone)
- If the browser is force-quit and reopened, the user loses their session (acceptable given non-goal of persistence) — but a "session in progress" warning on setup reminds them

### 5.3 Accessibility

- WCAG 2.1 AA compliance for color contrast (minimum 4.5:1 for body text, 3:1 for large text)
- All interactive elements keyboard-navigable (Tab order, Enter/Space to activate)
- Screen reader support: ARIA labels on timer displays, role="timer" on countdown elements, live region announcements for alerts
- No information conveyed by color alone — always pair with text/icon

### 5.4 Offline Capability

- The entire app is a single HTML file with zero external dependencies at runtime (all CSS and JS inline)
- External CDN resources (Chart.js) are bundled inline or the app degrades gracefully without them
- No network requests after initial load

### 5.5 Browser Support

- Chrome/Edge 90+, Safari 15+, Firefox 90+ (desktop and mobile)
- iOS Safari and Android Chrome are the primary mobile targets
- No reliance on APIs unavailable in mobile browsers (e.g., `Notification` API is a progressive enhancement, not a requirement)

### 5.6 File Size

- Target: < 200 KB total (HTML + inline CSS + inline JS)
- If Chart.js is included inline, the budget increases to < 400 KB
- If the timeline can be rendered with CSS + vanilla JS (no charting library), prefer that approach

---

## 6. UI/UX Design Specifications

### 6.1 Design Principles

1. **Glanceability**: The brewer should be able to glance at the screen from across the brew station and know what step they're on and how much time is left
2. **Wet-hand usability**: All tap targets minimum 48x48px, generous spacing, no precision interactions (no drag-and-drop, no small toggles)
3. **Progressive disclosure**: Show only what's needed now — setup shows setup, active brew shows timers and current step, summary shows results
4. **Calm urgency**: The UI is calm and clean most of the time, but draws attention assertively when action is needed (color change, animation, audio)

### 6.2 Color Palette

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Background | Light gray | `#f5f0eb` | Page background — warm, not sterile |
| Cards | White | `#ffffff` | Step cards, panels |
| Header/footer | Dark charcoal | `#2c2c2c` | Top bar, footer |
| Prep phase | Blue-gray | `#6b8fa3` | Timeline blocks, badges |
| Mash phase | Amber | `#d4a24e` | Timeline blocks, badges |
| Sparge phase | Light amber | `#e8c97a` | Timeline blocks, badges |
| Boil phase | Burnt orange | `#c45d2c` | Timeline blocks, badges |
| Chill phase | Cool blue | `#4a90b8` | Timeline blocks, badges |
| Pitch phase | Green | `#5a9e6f` | Timeline blocks, badges |
| Active step | Bright highlight | `#f0c040` | Border glow, pulsing indicator |
| On-track | Green | `#2d8a4e` | Delta indicators, confirmations |
| Warning | Yellow | `#d4a017` | Delta warnings, time running low |
| Alert/off-track | Red | `#c0392b` | Delta alerts, timer expired |
| Text primary | Near-black | `#1a1a1a` | Body text, values |
| Text secondary | Medium gray | `#6b6b6b` | Labels, secondary info |

### 6.3 Typography

- **Primary font**: System font stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`) — no external font loading
- **Timer display**: Monospace (`'SF Mono', 'Fira Code', 'Courier New', monospace`) for stable-width countdown digits
- **Sizes**: Timer: 48px (mobile) / 56px (desktop). Step names: 18px. Body: 15px. Labels: 12px.

### 6.4 Layout Modes

**Mode 1 — Setup** (before schedule is generated):
A vertically scrolling form with grouped sections (batch config, mash, boil, fermentation). Presets at the top. "Generate Schedule" CTA at the bottom, sticky on mobile.

**Mode 2 — Active Brew** (schedule running):
Three areas — sticky timer header, scrollable timeline, and contextual logging panel. On mobile, the logging panel slides up from the bottom as a sheet when a step is tapped.

**Mode 3 — Summary** (brew day ended):
KPI cards at top, phase-by-phase table, notes, export buttons. Clean, printable layout.

### 6.5 Animations & Transitions

- Active step card: subtle pulsing border glow (CSS `@keyframes`, not JS-driven)
- Timer color transitions: smooth CSS transition over 1 second
- Step completion: brief checkmark animation (CSS only)
- Panel transitions (setup → active → summary): fade + slide, 300ms
- **No animations that block interaction** — all decorative, all cancellable

---

## 7. Settings & Configuration

A collapsible settings panel (gear icon in header) with:

| Setting | Type | Default | Notes |
|---------|------|---------|-------|
| Unit system | Toggle | Imperial (°F, gal, oz) | Imperial / Metric (°C, L, g) |
| Auto-advance timers | Toggle | Off (semi-auto) | On = next step starts automatically |
| Pre-alert: 5 min warning | Toggle | On | Audio alert 5 min before step end |
| Pre-alert: 1 min warning | Toggle | On | Audio alert 1 min before step end |
| Audio enabled | Toggle | On | Master mute |
| Alert volume | Slider | 80% | |
| Heat strike water time | Number (min) | 20 | Default step duration |
| Heat to boil time | Number (min) | 15 | Default step duration |
| Chill time | Number (min) | 20 | Default step duration |
| Cleanup time | Number (min) | 30 | Default step duration |
| Temp tolerance (green) | Number (°F/°C) | ±2°F | Planned-vs-actual threshold |
| Gravity tolerance (green) | Number (SG) | ±0.002 | Planned-vs-actual threshold |

Settings are held in memory for the current session. No persistence across sessions.

---

## 8. Edge Cases & Error Handling

### 8.1 Timer Edge Cases

- **Browser tab backgrounded**: On `visibilitychange` event, recalculate elapsed time from `Date.now()` rather than relying on interval ticks. Timers catch up instantly on tab return.
- **Phone goes to sleep**: Same approach — `Date.now()` correction on wake. If a step's timer expired while sleeping, show a "timer expired X minutes ago" alert on wake.
- **User pauses for an extended period** (e.g., 30+ minutes): Show total paused time in the summary. Paused time does not count toward step actuals.
- **Overlapping alerts**: If multiple alerts fire simultaneously (e.g., hop addition and step completion), queue them with a 2-second gap between audio cues.

### 8.2 Input Validation

- Temperatures must be in plausible ranges: 32–212°F / 0–100°C for water temps
- Gravity must be in range 1.000–1.200
- Negative durations are rejected
- Hop addition times cannot exceed boil duration
- At least one mash step is required for All-Grain and BIAB methods
- Empty batch name defaults to "Untitled Brew — {date}"

### 8.3 Schedule Edge Cases

- **BIAB method**: No sparge step, no "heat sparge water" background step
- **Extract method**: No mash steps, no sparge — schedule starts with "steep specialty grains" (optional) then boil
- **No-chill method**: Chill step is replaced with "Transfer to no-chill vessel" (shorter duration)
- **Very short boil** (< 15 min): Warn the user but allow it
- **Zero hop additions**: Valid (e.g., gruit or fruit beers) — boil block has no sub-event markers

---

## 9. Future Enhancements (Out of Scope for v1)

These are documented for future consideration but explicitly excluded from the initial build:

1. **Recipe import**: Parse BeerXML or BeerJSON files to auto-populate the setup form
2. **Brew history**: Store past brew sessions and compare across batches
3. **Efficiency calculator**: Compute brewhouse efficiency from pre-boil volume + gravity
4. **Water chemistry integration**: Track water additions (gypsum, calcium chloride, etc.) as custom steps with measurements
5. **Multi-brewer mode**: Assign steps to different people on brew day
6. **PWA wrapper**: Service worker + manifest for installability and offline guarantee
7. **Temperature alerts from connected probes**: Bluetooth thermometer integration
8. **Recipe scaling**: Adjust all volumes and weights based on a target batch size change

---

## 10. Technical Architecture

### 10.1 File Structure

Single file: `brew-day-schedule.html`

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Brew Day Schedule</title>
  <style>
    /* All CSS (~5–8 KB) */
  </style>
</head>
<body>
  <!-- Setup Panel -->
  <!-- Active Brew Panel (hidden until schedule generated) -->
  <!-- Summary Panel (hidden until brew day ended) -->

  <script>
    /* All JavaScript (~15–25 KB) */
    /* Modules (as IIFEs or classes): */
    /*   - ScheduleEngine: generates step list from recipe params */
    /*   - TimerManager: manages countdown state, audio alerts */
    /*   - TimelineRenderer: builds and updates the visual timeline */
    /*   - LoggingManager: handles actuals data entry and comparison */
    /*   - ExportManager: generates JSON, Markdown, print view */
    /*   - AudioEngine: Web Audio API tone synthesis */
    /*   - App: top-level state and view orchestration */
  </script>
</body>
</html>
```

### 10.2 State Management

A single `AppState` object holds all application state:

```javascript
const state = {
  mode: 'setup' | 'active' | 'summary',
  recipe: { /* all setup form values */ },
  schedule: [ /* generated step objects */ ],
  timers: {
    activeStepId: null,
    isPaused: false,
    stepStartTime: null,    // Date.now() when step started
    pausedElapsed: 0,       // accumulated pause time
  },
  actuals: { /* logged measurements keyed by step ID */ },
  settings: { /* user preferences */ },
};
```

All UI updates are driven by reading from this state object. No direct DOM manipulation of data — always re-render from state (or use targeted updates for performance).

### 10.3 Key Libraries

- **Chart.js**: Only if needed for the summary view (planned-vs-actual bar chart). The timeline itself should be rendered with CSS + HTML (no canvas).
- **Web Audio API**: For alert tones — synthesized in-browser, no audio file dependencies.
- No other external dependencies.

### 10.4 Audio Alert Implementation

```javascript
function playTone(frequency, duration, type = 'sine') {
  const ctx = new (window.AudioContext || window.webkitAudioContext)();
  const osc = ctx.createOscillator();
  const gain = ctx.createGain();
  osc.type = type;
  osc.frequency.value = frequency;
  gain.gain.value = state.settings.alertVolume;
  osc.connect(gain);
  gain.connect(ctx.destination);
  osc.start();
  gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
  osc.stop(ctx.currentTime + duration);
}

// Alert types:
// Step complete: 880Hz, 0.3s, repeated 3x with 0.2s gap
// Hop addition: 660Hz + 880Hz chord, 0.5s
// Warning (5 min): 440Hz, 0.2s, single beep
// Warning (1 min): 440Hz, 0.2s, double beep
```

---

## 11. Testing Strategy

### 11.1 Manual Testing Checklist

- [ ] Setup form: all fields render, defaults are correct, validation catches bad input
- [ ] Schedule generation: all brew methods produce correct step sequences
- [ ] Timer accuracy: run a 60-minute mash timer and verify < 1s drift
- [ ] Tab backgrounding: background the tab for 5 minutes, return, verify timers corrected
- [ ] Audio alerts: all alert types play at correct times, mute toggle works
- [ ] Logging: all fields accept input, planned-vs-actual deltas display correctly, color coding is accurate
- [ ] Export: JSON parses correctly, Markdown is well-formatted, print view is clean
- [ ] Responsive: test on iPhone SE (small), iPhone 14 (medium), iPad (tablet), desktop
- [ ] Accessibility: tab through all interactive elements, verify screen reader announces timer updates
- [ ] Edge cases: BIAB (no sparge), extract (no mash), zero hop additions, 90-minute boil

### 11.2 Simulated Brew Day Test

Run through an entire simulated brew day with accelerated timers (1 second = 1 minute) to verify:

- All steps advance in the correct order
- Hop addition alerts fire at the right times
- Parallel steps (heat sparge water) behave correctly
- Summary accurately reflects all logged data
- Export contains all entered data

---

## 12. Success Criteria

The v1 is successful if:

1. A brewer can go from opening the file to a running schedule in under 5 minutes
2. All timed steps fire alerts within 2 seconds of the planned time
3. The planned-vs-actual summary captures all key brew day metrics
4. The app runs stably for a full 6-hour brew session without refresh
5. The exported JSON can be round-tripped (imported by a future v2) without data loss
6. The UI is usable on a phone held at arm's length with wet hands

---

## 13. Open Questions

1. **Should the timeline use absolute clock times or relative offsets?** (e.g., "Start mash at 9:15 AM" vs. "Start mash at T+20 min"). Recommendation: show both — relative for planning, absolute for the active brew based on actual start time.
2. **Should we include a water volume calculator?** (strike water = grain weight × ratio). It's simple but useful. Could be a stretch goal for v1.
3. **Preset library**: Should v1 ship with any built-in recipe presets, or is the quick-setup method preset sufficient?
4. **Dark mode**: Should the app support a dark mode toggle? Could be valuable for early-morning brew starts or evening sessions. Low effort if planned from the start (CSS custom properties already in use).

---

*This PRD is a living document. Update it as decisions are made on open questions and as user feedback is collected from early brew day tests.*
