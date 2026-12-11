# Ledger: Live dictation remake

Task: bring live dictation back on the Parakeet engine + improve perceived
performance (grilling started 2026-12-11). Shipped as v0.6.0 (2026-12-11).
Base: parakeet-backend == main (tip 18d73dc, v0.5.0 released, clean tree).
Predecessor task ledger: docs/ledgers/parakeet-backend.md (closed/released).

Status: v0.6.1 SHIPPED (2026-12-11; annotated tag pushed with main).
The batch it carries: #16 (quiet-input gain), #19 (composer load-window/
switch edges), #29 (composer auto-scroll), #30 (no-space join), #31 (a
switch ends the recording), #32/#33 (toast truncation + audit), #34
(hold-notice keybind separator) - all hand-checked and closed - plus
#28 CLOSED on field evidence (user: frequent before the v0.6.1 bundle,
zero recurrence since; honest note: no direct deadlock fix shipped -
the #16 gate fix + the instant-recovery machinery cover the observed
shapes; the diagnostics stay in the bundle as a canary). Active queue:
empty. Design-phase rounds, facts, spec
publication, to-tickets, all fix/retest records and the release entry:
ARCHIVED unchanged -> archive/live-dictation-remake-history.md (ticket
execution records: archive/live-dictation-remake-tickets.md; diagnosis +
v0.6.1 close-out session: archive/live-dictation-remake-2026-12-11.md).

## Queue (closed at the v0.6.1 ship)

- #28 (the hitch, v0.6.1): fix gated on a real occurrence's renderer.log.
  Diagnostics shipped (ae18df3 gate transitions; 2f0a313 the follow log
  family): a rising `tick rejected` consecutive count = growth-rule
  deadlock; zero [dictation] lines + pill warning = gate freeze.
  Tonight's runs showed only transient churn (consecutive 1) + gate
  transitions. If it freezes: read the newest
  %APPDATA%\ai.opencode.desktop\logs\<UTC>\renderer.log.
  CLOSED at ship (user field evidence, 2026-12-11): frequent before
  the v0.6.1 bundle, zero recurrence since across instrumented runs
  (max consecutive-1 reject, gate opens/closes cleanly). Diagnostics
  stay in the bundle as a tripwire - a recurrence would run the same
  renderer.log drill and land a targeted fix.
- #30 (no-space join): user decision "fix it" (2026-12-11) - triaged
  (decisions comment posted: one space at the baseline seam unless
  whitespace already; punctuation does NOT suppress; empty baseline no
  leading space; one pure seam, red-green; cursor placement unchanged)
  and DONE (code) + VERIFIED: commit ec8926a (agent-delegated,
  coordinator-verified - diff read site-by-site, notes read, 106/106
  re-run, hook green, tree clean). Pure seam joinWithSpace;
  assembleDraft joins via it; the runUtterance first placement + the
  finish() empty-record delivery take the verified post-insert fixup
  (linear landings only - spatial/race never, cursor placement
  unchanged; the #19 load window reads "" -> no write -> S2 safe).
  Deferred with reasoning (coordinator-approved): adjacent-cursor
  keep-filling (no caret API; growth rules own mid-flow spacing; the
  deliberate mid-word continuation is the only raw-joining mid-flow
  suffix) + the non-live final insert (settled behavior). Hand-check
  PASSED (user, 2026-12-11): all three seam variants render spaced -
  plain, whitespace-ending (no double), punctuation-ending (space not
  suppressed); the capital "H" in "Hello" = engine utterance
  capitalization, not the fix. #30 CLOSED (comment posted, label
  removed); ec8926a + d2bc4fe pushed. Agent record:
  notes\issue30-no-space-join.md.
- recordKeys() micro-fix: DONE + VERIFIED + CLOSED: commit 4449042
  (agent-delegated, coordinator-verified - diff + notes read, 104/104
  re-run, hook green, tree clean). join("") -> join(" + "): the hold
  notice reads "Hold Ctrl + D while you talk". No SDK formatter exists
  (Keybinds = parts arrays + matches(); the host convention is keycap
  chips, no text separator) and a timeboxed asar probe found no host
  text join, so the spec default " + " (Windows convention) stands.
  #34 CLOSED (comment posted, ready-for-agent removed). Hand-check
  optional: the notice fires only on a fast PTT tap (release during
  the async start), never from the palette path. Context: the pill's
  keys hint was dropped deliberately Dec 7 (fb35219); the keybind
  still shows in the settings page + command palette (host chips).
- #29 optional focused retest: offered, user skipped (issue closed; the
  focused path is unit-tested + shares the field-proven bottom math).

## Close-out record (2026-12-11 evening)

- Combined hand-check PASSED + batch pushed + #31/#32/#33 CLOSED
  (~23:35, coordinator): the user's ONE restart covered #31 steps 1-3
  - #32 wording + #33's main path - verdict "Yes, it looked good."
    PUSH: 5125eb6..45cac8f (7 commits: a9bdeba #31, bfdf951 #32,
    bf5b982 #33 + the 4 ledger records); origin current, tree clean. All
    three issues CLOSED with hand-check comments, routing labels
    removed. User asked where Ctrl+D went ("no longer shows anywhere...
    since we've removed that from the composer pill") - traced: memory
    RIGHT, and it was deliberate: fb35219 (Dec 7, "recording pill reads
    Listening m:ss") dropped the keys hint "per the settled lane design"
    (pill used to read "Dictating m:ss - <keys> or Enter to stop";
    upstream anomalyco/opencode#68797 referenced). The keybind still
    shows in TWO places: the Dictation settings page (SettingsView keys
    prop, host-formatted parts) + the command palette (bind mod+d,
    editable). Only raw form left: the PTT hold toast - recordKeys()
    join("") renders "CtrlD" ("Hold CtrlD while you talk"); one-line
    micro-fix offered, user decision pending. Queue: #28 (gated on a
    real freeze's renderer.log), #30 (no-space join, needs-triage);
    tracker otherwise clear for this lane.

## RELEASED v0.6.1 (2026-12-11)

- Version bump (package.json + lock) + this ledger close-out.
  Annotated tag v0.6.1 pushed with main; no GitHub release (v0.6.0
  convention). Batch: #16, #19, #29, #30, #31, #32, #33, #34 - all
  hand-checked by the user, all closed - plus #28 closed on field
  evidence (see queue record above). Suite 106/106 at ship, tree
  clean. Tracker clear for the lane; the #28 diagnostics stay armed
  as a canary.
