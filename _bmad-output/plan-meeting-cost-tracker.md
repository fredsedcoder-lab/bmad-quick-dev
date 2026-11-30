---
title: 'Meeting Cost Tracker Web Page'
type: feature
ticket: ''
created: '2026-11-30'
status: built
baseline_revision: 'initial'
route: full
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Meeting participants often don't realize how much time (and money) they're spending in a meeting. It's hard to stay focused on efficiency when costs are invisible.

**Approach:** Build a fun, real-time web page that calculates and displays the cumulative cost of a meeting in real-time, based on attendee count and hourly rate. Users can start/stop the timer and watch the cost ticker up dramatically.

## Boundaries & Constraints

**Always:** 
- Display updates at least once per second (or more frequently for drama)
- Support entering hourly rate and attendee count before starting
- Show cost in a large, attention-grabbing format
- Must work in modern browsers (no backend required)

**Never:** 
- Save meeting history or persist data (stateless)
- Require authentication or external APIs
- Build a mobile app (web page only)
- Integrate with calendar systems

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Start meeting | Enter hourly rate ($100) and attendees (5) | Timer starts, cost begins incrementing (displays $0.01, $0.02, etc.) | Warn if inputs are missing or invalid |
| Pause meeting | Click pause while timer running | Timer pauses, cost display freezes | Resume button appears instead of pause |
| Resume after pause | Click resume | Timer resumes from where it paused | Cost continues incrementing |
| Zero attendees | Enter $100/hr with 0 attendees | Shows $0.00/sec cost, timer still runs but increments are zero | Validation warning: "Need at least 1 attendee" |
| Invalid input | Enter non-numeric values | Reject input, show error message | Display inline error near input field |

</frozen-after-approval>

## Code Map

- `index.html` -- Single-file web app: HTML structure, inline CSS styling, embedded JavaScript logic
  - Cost calculation engine (cost per second = hourly_rate / 3600 * attendees)
  - Timer management (start, pause, resume, stop)
  - Real-time DOM updates (display cost, elapsed time)
  - Input validation (hourly rate, attendee count)

## Tasks & Acceptance

**Execution:**
- [x] `index.html` -- Create single-file web app with HTML structure, styled UI, and JavaScript logic for meeting cost calculation and real-time display -- Keeps implementation contained and easily shareable
- [x] Meeting timer and cost calculation -- Implement start/pause/resume/reset functionality with accurate per-second cost tracking -- Core functionality that drives the user experience
- [x] Real-time display updates -- Update cost ticker and elapsed time at least once per second with smooth, attention-grabbing formatting -- Delivers the "fun" factor (seeing costs climb)
- [x] Input validation and UX polish -- Validate hourly rate and attendee count, show helpful error messages, disable controls when meeting is running -- Prevents misuse and improves usability

**Acceptance Criteria:**
- Given user enters hourly rate (e.g., $100) and attendees (e.g., 5), when they click "Start Meeting", then cost updates visibly every second (e.g., $0.1389/sec → $0.2778/sec → $0.4167/sec)
- Given meeting is running, when user clicks "Pause", then timer stops and cost freezes; when they click "Resume", cost continues incrementing from where it paused
- Given user enters invalid inputs (negative numbers, non-numeric values, zero attendees), then UI shows validation error and prevents starting the meeting
- Given a meeting running for 1 hour at $100/hr with 5 attendees, then total cost shown is exactly $500.00 (or close due to rounding)

## Design Notes

The page should feel energetic and attention-grabbing — big, bold numbers that visibly tick upward, perhaps with color changes or pulsing effects as the cost climbs. Consider:
- Large display font for the cost (48px+)
- Bright or alarming color (red, orange) for the cost to emphasize spending
- Input fields above the display (hourly rate, attendees)
- Control buttons: Start, Pause, Resume, Reset (some hidden/shown based on state)
- Elapsed time displayed alongside cost for context
- Light, fun styling (not corporate/serious) — maybe a gradient background or emoji accents

No animations needed beyond the number updates, but CSS transitions on color/opacity changes can add polish.

## Verification

**Manual checks:**
- Open `index.html` in a browser and verify the form accepts hourly rate and attendee count
- Start a meeting and watch the cost ticker update at least once per second
- Pause and resume to confirm timer freezes/resumes correctly
- Test with edge cases: 0 attendees (should warn), very high rates, decimal rates
- Verify the math: $100/hr ÷ 3600 sec × 5 attendees = $0.1389/sec (or ~$8.33/min, ~$500/hour total for all attendees)
- Reset the timer and confirm it clears and returns to initial state
