# Ledger: Live dictation remake

Task: bring live dictation back on the Parakeet engine + improve perceived
performance (grilling started 2026-12-11). Shipped as v0.6.0 (2026-12-11).
Base: parakeet-backend == main (tip 18d73dc, v0.5.0 released, clean tree).
Predecessor task ledger: docs/ledgers/parakeet-backend.md (closed/released).

Status: v0.6.0 RELEASED (merge ee79a4e, tag pushed); ticket chain closed
(#7-#12, #20-#23, #25). Active: #28 (the hitch, v0.6.1 - the fix is gated
on renderer.log evidence from a real occurrence) + the diagnosis session
below. Design-phase rounds, facts, spec publication, to-tickets, all
fix/retest records and the release entry: ARCHIVED unchanged ->
archive/live-dictation-remake-history.md (ticket execution records:
archive/live-dictation-remake-tickets.md).

## Diagnosis session: #16/#19/#28/#29 (2026-12-11, post-v0.6.0, agent)

Notes: %TEMP%\opencode\opencode-dictation-notes\diagnose-4-issues.md
(probes: issue28-probe\, issue16-probe\, issue19-probe\; agent notes:
issue19-host-composer.md, issue29-composer-scroll.md).

- #28: TWO silent-freeze mechanisms proven reachable at the pure seam:
  the growth-rule deadlock (short head + >=2 stable revisions, LCS
  coverage < 0.75, rejects climb forever - synthetic B2/E shapes) and a
  gate freeze (soft speech below the SOUND_LEVEL RMS never sends a tick;
  invisible to the shipped diagnostics). User's field answer (pill stayed
  GREEN during a hitch) re-ranks: deadlock prime, gate freeze down (the
  heard indicator shares the threshold). Diagnostics extended (ae18df3):
  gate-closed/reopened transitions log once with the tail RMS (tailRms
  seam, suite 82/82). Evidence status: all of today's sessions ran the
  PRE-diagnostics bundle - zero [dictation] lines exist yet. Fix stays
  gated on a real occurrence's renderer.log.
- #19: host contract CONFIRMED from the unminified asar source: the
  composer handle reroutes at every call (dispatched queued writes stay
  bound); pre-load writes queue in call order; a queued setText REPLACES
  the stored draft; load FAILURE drops queued writes; no loaded-signal.
  Harness (15/15 as designed) reproduces: S1/S2 load-window data loss
  (transcript dropped / stored draft replaced), S3 false edit, S5/S5'
  false race stop (queued insert), S6 cancel-into-new-session on
  coincidence. Fix composition VERIFIED: F1 re-baseline on late arrival
  (tick + delivery), F2 insert-rule delivery when nothing placed, F3
  identity guard in cancel; S5' decided: race + nothing recorded ->
  deliver via insert. Scheduled (ready-for-agent).
- #16: drop band measured: peak <= 0.010 trailing words DROP raw in the
  harsh context (context-dependent - the symptom itself). Fixed x8 gain
  KEEPS 0.008-0.010 and fixes the final-pass trim (cut 2.47s -> 0.55s,
  heard); whole-buffer normalisation FAILS (attenuates the tail in loud
  buffers); invariance identical, churn unchanged, noise clean at x8/x100.
  Architecture: tap and recorder are SEPARATE streams - gain must cover
  both (one WebAudio gain node before tap + analyser + MediaStream-
  Destination). User OK'd proceeding. Residuals: 0.007 floor, clipping
  caveat (hand-check), #12 copy's sensitivity floor shifts ~8x.
- #29: the host NEVER scrolls on programmatic writes (store-driven
  render path has no scroll calls); its paste handler carries the
  sanctioned reveal pattern (rAF + caret rect + scrollTop += overflow).
  Decision: plugin-side DOM follow (copy the pattern, unpin/re-pin on
  user scroll intent, null guards) + upstream lane request. Scheduled
  (ready-for-agent).
- Observations: no-space concatenation (baseline + words join raw,
  "my unsent prompthello there") filed as a new issue (needs-triage);
  stale debugging.md settings-bullets fixed (stylesheet injection gone
  since fea223f; src has zero element-level DOM access today).
