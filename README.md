<img width="2560" height="1080" alt="Screenshot 2026-11-26 103118" src="https://github.com/user-attachments/assets/f93da440-e9c5-4a56-ad2e-c0774bb74abb" />


MATRIX DASHBOARD 

INSTALL
Back up your current dashboard folder. Extract these complete replacements into
that folder, overwriting index.html, stylesheet.css, and script.js together.
Keep your existing MP3.mp3 in the same folder. Audio is not included in this ZIP.
Open index.html or reload the existing page. Ctrl+Shift+R forces a fresh reload.
Do not append prior patches or merge old scripts into these replacement files.

INCLUDED CHANGES
1. Balanced hacker assignment: pending AND current coding jobs count toward each
   hacker's load. Choose a least-loaded hacker, with random selection on ties.
   Rework goes to a different hacker. Keywords describe the fake problem but do
   not restrict which hacker receives the task.
2. Oracle handles THREE independent inspections simultaneously. Each has its own
   operation ID, status, progress bar, fake code activity, and random duration.
   Three equal inspection panes fill her available panel height. Additional
   completed coding jobs wait FIFO for an available inspector.
3. Zion's fake file-processing window appears directly BELOW ZION FILE CONTROL
   and ABOVE the file cards. It reacts to the latest approved operation, then
   returns to idle. File cards are capacity-limited with an overall file count.
4. Non-commercial fan-project notice is in Settings. No custom MP3 file selector
   is included. Existing background music, Mute, and volume slider remain.
   Volume displays a percentage and reaches 100%. Cancel restores prior volume.
5. Oracle and Architect share the center column equally with a 14px gap.
   The outer five-column ratios, 100px gaps, padding, and column-height rule are
   preserved from your original layout. The old 365px center gap is removed.
6. Cards move with animation-frame translate3d updates, not coarse top jumps.
   Existing cyan/white colors and transparent card surfaces are retained.

SIMULATED FLOW
Architect thinks and assigns a short OP identifier. A white blinking packet
travels into Operations at the lower-right side. The card rises as work proceeds,
exchanges packets with the Operator, and returns as completed code before
traveling from Operations to Oracle. A tracking card stays in Operations during
hacker work. Each hacker handles one coding job at a time; three can work at once.
Coding and each Oracle inspection take a random 5–15 seconds.
Completed results enter at the top, descend, then branch left for Architect
rework or right for fake Zion files. Outcomes are simulated: 75% pass probability
with guaranteed approval on attempt three. Rework retains the OP identifier.
No actual AI call, code execution, filesystem write, or fake-file download occurs.

CONTAINMENT AND CONTROLS
No visible scrollbars. Chat history and typing input scroll internally without
visible bars. Up to 300 chat entries are retained. Long descriptions use ellipsis
and title tooltips. Work waits for space before flow-panel admission.
Enter sends; Shift+Enter inserts a newline. Pause freezes work, inspection,
packets, and simulation code activity; Matrix rain and music continue.
Model controls remain disabled because execution is deliberately simulated.
Data is held in memory for the session, not persisted after reload.
Extremely small browser windows can still restrict space because your outer
layout is preserved rather than redesigned or automatically resized.

MATRIX RAIN
The original algorithm, character set, timing (85ms), 14px columns, drawing colors,
font, reset logic, initial canvas sizing, and canvas styling are preserved.
No new rain behavior, resize handler, pause logic, or palette was introduced.

VERIFICATION
JavaScript syntax passed Node checking.
Complete generated files tested in headless Chromium at 1366x768 and 1920x1080.
- Three simultaneous Oracle inspections observed with independent progress.
- Nine rapid assignments split 3/3/3 among Neo, Trinity, and Morpheus.
- All nine approved tasks reached Zion in the success-flow test.
- Oracle halves equal Architect halves; activity code fitted without overflow
  at 1366x768. Zion window is below the title and above the file list.
- Forced failure test produced two reworks and third-attempt approval.
- Long chat input did not change the Architect panel's dimensions.
- Pause froze card state; volume reached 100%; Cancel restored 25%.
- No MP3 file picker, and exactly one fan-project notice.
- Normal-speed card motion moved upward in all 19 sampled frame intervals.
- No runtime JavaScript errors in these regression tests.
Workflow tests accelerated the test-browser clock and controlled random outcomes;
the delivered script retains normal 5–15 second durations and random outcomes.
Your MP3 was not supplied, so actual ambience playback was not verified.
