# Apple Screen Sharing 003.889: unconfirmed findings

This page lists the observations about Apple's Screen Sharing that a remeasurement could
not confirm. The remeasurement ran on 2026-12-28, on an Apple Virtualization guest running
macOS 26.7.1 (25G241). A physical Mac mini running macOS 27.3.1 (26C91) took part where a
second Mac was needed.

The confirmed findings are in [apple-vnc-889.md](apple-vnc-889.md), each dated. Each entry
here says what was claimed or seen, what the remeasurement found, and what would settle it.
Figures that depend only on content, the machine or the network are not listed.

## Not reproduced

These claims were in apple-vnc-889.md. The remeasurement did not see them.

- **A status message in the cleartext window.** Earlier (2026-09-21): the Mac could send a
  `MiscStatus` between `SetEncryption` and the rekey, notably after a server restart with
  stale clipboard state. 2026-12-28: no message arrived before the rekey in nine daemon
  restarts, across three orders of the opening messages.
- **The pointer stops while the desktop paints.** Earlier: without re-arming after a layout,
  only the pointer stops. 2026-12-28: without a re-arm, everything stops, and only the
  every-two-seconds status message keeps coming. That is now a confirmed finding. The
  pointer-only form was not seen, with or without incremental polling.
- **The Mac reads nothing while it writes.** Earlier: a client draining a large repaint
  slowly left its own messages unread. On a physical Mac playing a video, input went unread
  for tens of seconds and then arrived all at once. 2026-12-28, on the
  guest: input was never more than 0.17 s behind. The receive queue was empty in 1,534
  samples. Behind a 300 kbit/s page, nothing was left unread either. The original ran on a
  physical Mac and was not repeated there. In the High Performance form, the gateway now
  passes the stream untouched, so a CPU cap may not throttle what it reads.
- **A shrinking display often costs the connection.** Earlier: the agent's crash during a
  shrink often dropped the connection. 2026-12-28: the crash came 12 times in 12 with the
  screen moving, and the connection survived all 12. The crash itself is confirmed.
- **Two offers close together abort the window server.** Earlier: two media offers 0 to 1 s
  apart could make the window server abort and log the user out. 2026-12-28: both offers
  were answered each time, 4 runs in 4, with no abort.
- **The Mac answers an offer twice.** 2026-12-28: one answer per offer, 7 offers in 7.
- **A login pushes a whole screen unasked.** 2026-12-28: no pixel update came at any of six
  logins.
- **Adaptive's refinement as top-down strips on a slow link.** Earlier: at 500 kbit/s, the
  refinement came as one-tile-high strips from the top down. 2026-12-28: it waited for the
  motion to stop and came as two large rectangles. Also not seen: a cheaper picture at
  500 kbit/s.
- **A full-screen animation reaches the High Performance target.** 2026-12-28: video spent
  the whole target. Full-screen page animations spent a small part of it.
- **A working stream reports as a receiver behind a still screen.** 2026-12-28: the video
  leg sent only sender reports, never a receiver report. That held with one tile and with
  four strips, and with acknowledged strips silent for 30 s.
- **Safari reads the sound's configuration in its own way.** Earlier, Safari 26.6 refused
  a bare AudioSpecificConfig, fell back to AAC-LC and logged `'bada'` packets. 2026-12-28,
  Safari 27.0: it decodes the bare configuration and refuses the ES_Descriptor, as Chrome
  does. The Safari 26.6 behaviour can't be checked on a current Safari.
- **The guest's sound fails after a minute.** Earlier: a looping tone at a 2x display went
  distorted, then silent, under zDesk and under Apple's viewer (2026-09-25). 2026-12-28: a
  probe received 105 s of tone, clean. Apple's viewer was not rechecked.
- **Display selection takes 2–3 s.** 2026-12-28: answered in milliseconds to a fraction of
  a second. That is now the confirmed finding.

## Seen, not established

These were seen on 2026-12-28 but rest on a single setup, a few runs or an inference.

- **The rate isn't lowered while the reported delay falls.**
  - The setup: the Mac's UDP was shaped to 30 Mbit/s, and a gateway session ran through
    it.
  - What happened: the target went back to its top and stayed there. The Mac then sent
    keyframes several times a second, and no picture reached the page for 12 s.
  - With synthetic reports, any steady delay walked the target down to the floor. A high
    delay that slowly fell did not, and that slow fall is what zDesk's estimator reports
    when the queue is full.
  - The rule "lowered only while the delay holds or grows" is inferred from these runs.
- **The audio-video service ends itself after an abrupt close.** Ten seconds after a probe
  closed the stream abruptly, the service ended itself, twice. In 30 sessions that closed
  the screen-sharing connection first, it didn't. It also ended itself once, about 24 s
  after a gateway session closed. Whether the gateway's own close sets it off was not
  tested.
- **An unasked second message 1.** After the answer, a second message 1 sometimes came,
  and the stream restarted. That was 1 session in 7, and 3 in about 38. It couldn't be
  produced on demand.
- **Two message 1s for one resize under Apple's viewer.** Two resizes took 3.0 s and
  brought two message 1s and two answers. The drags weren't in a set sequence.
- **When a hidden viewer gets the change.** Once shown again, the viewer got the change made
  while it was hidden after 8.0, 2.0 and 39.2 s, in three rounds. The doc had 2–7 s. The
  spread may follow the Mac's schedule for pushing an owed change on a still screen (1.5, 4,
  20 and 59.5 s). That it comes seconds later, not at once, is confirmed.
- **Combined Display at mixed densities keeps a factor of 1.0.** The Mac mini's 1920-point
  screen can't show 2720 points at actual size, so Apple's viewer fitted them (0.706). A
  wider screen is needed to check the 1.0. The Retina-viewer half was not run.

## Not rechecked

These keep the date they were first checked. Each needed something the remeasurement didn't
have: a physical Mac's screen, an AirPlay receiver, a second account, eyes at the screen, a
Windows touchpad or the Mac mini's console.

| Claim | First checked | What a recheck needs |
|---|---|---|
| A physical display armed at 1,000,000 needs the pushes (2–9 updates/s, one-second silences) | 2026-10-02, physical Mac | a Mac with a real panel |
| H.264 with an odd-sized side | physical Mac | a physical Mac |
| A recorded session's strip bitrate | physical Mac | a physical Mac |
| A High Performance session plays nothing to an AirPlay receiver | 2026-09-25, physical Mac | an AirPlay receiver |
| Remote Management's "All users" rejects valid credentials | 2026-09-19 | turning Remote Management on |
| A layout at a fast user switch | 2026-09-24/25, the guest | a second account |
| Apple's viewer shows no camera pointer during the screenshot picker | 2026-10-03, macOS 26 | eyes on Apple's viewer |
| Fingers held still mid-swipe: Apple's viewer holds the back arrow, zDesk lets it slide back | 2026-12-07 | a trackpad and eyes |
| Zoomed text and the Dock at fractional ratios | 2026-08-23 | eyes |
| A reconnect turns Dynamic resolution back on | by 2026-09-23 | the System Settings toggle and eyes |
| After a headless login the layout comes twice | 2026-12-20 | the Mac mini's console |
| A login at the headless Mac mini after FileVault is unlocked | 2026-12-12 | the Mac mini's console |
| A Windows precision touchpad's swipe moves on both axes | 2026-12-06 | a Windows precision touchpad |
| Chrome's back arrow stays up through coasting | 2026-12-07 | eyes |
| Slow double-clicks, single clicks and a triple click behave as in Apple's viewer | earlier hand QA | Apple's viewer and eyes |

## Awaiting the code check

These measurements are being checked against the disassembly of the build that was
measured. Each moves to apple-vnc-889.md if the code confirms it, or stays here with what the
code says.

(To be filled in from the check's verdicts.)
