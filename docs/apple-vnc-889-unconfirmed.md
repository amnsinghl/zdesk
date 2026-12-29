# Apple Screen Sharing 003.889: unconfirmed findings

This page lists the observations about Apple's Screen Sharing that a remeasurement could
not confirm. The remeasurement ran on 2026-12-28, on an Apple Virtualization guest running
macOS 26.7.1 (25G241). A physical Mac mini running macOS 27.3.1 (26C91) took part where a
second Mac was needed.

The confirmed findings are in [apple-vnc-889.md](apple-vnc-889.md), each dated, including
those confirmed when first checked and not rechecked since. Each entry
here says what was claimed or seen, what the remeasurement found, and what would settle it.
Figures that depend only on content, the machine or the network are not listed.

## Not reproduced

These claims were in apple-vnc-889.md. The remeasurement did not see them, and the Mac's code
for the measured build does not settle them. Claims that today's readings and the code both
contradict are corrected in apple-vnc-889.md instead.

- **A status message in the cleartext window.** Earlier (2026-09-21): the Mac could send a
  `MiscStatus` between `SetEncryption` and the rekey, notably after a server restart with
  stale clipboard state. 2026-12-28: no message arrived before the rekey in nine daemon
  restarts, across three orders of the opening messages.
- **The Mac reads nothing while it writes.** Earlier: a client draining a large repaint
  slowly left its own messages unread. On a physical Mac playing a video, input went unread
  for tens of seconds and then arrived all at once. 2026-12-28, on the
  guest: input was never more than 0.17 s behind. The receive queue was empty in 1,534
  samples. Behind a 300 kbit/s page, nothing was left unread either. On the Mac mini (macOS
  27.3.1), full-screen noise in Adaptive and Full with the browser's link or the Mac's held to
  20, 5 and 1 Mbit/s never left more than 34 bytes unread. The original's video was
  not repeated. In the High Performance form, the gateway now
  passes the stream untouched, so a CPU cap may not throttle what it reads.
- **A shrinking display often costs the connection.** Earlier: the agent's crash during a
  shrink often dropped the connection. 2026-12-28: the crash came 12 times in 12 with the
  screen moving, and the connection survived all 12. The crash itself is confirmed.
- **Two offers close together abort the window server.** Earlier: two media offers 0 to 1 s
  apart could make the window server abort and log the user out. 2026-12-28: both offers
  were answered each time, 4 runs in 4, with no abort.
- **The Mac answers an offer twice.** 2026-12-28: one answer per offer, 7 offers in 7.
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
- **The guest's sound fails after a minute under zDesk.** Earlier: a looping tone at a 2x
  display went distorted, then silent, in zDesk's stream as it did under Apple's viewer
  (2026-09-25). 2026-12-28: a probe received 105 s of the tone, clean. The failure under
  Apple's viewer was not rechecked; it keeps its first date in apple-vnc-889.md.

## Seen, not established

These were seen on 2026-12-28 but rest on a few runs. The Mac's code for the measured build
does not settle them.

- **What makes the audio-video service's stop hang.** When a stream's stop doesn't finish
  within 10 s, the service ends itself on purpose (confirmed in the code, and seen three
  times). Each time, the stop was waiting on a receive that never returned. It happened twice
  after a probe closed the stream abruptly, and once after a gateway session closed. In 30
  sessions that closed the screen-sharing connection first, it didn't. Why the receive stays
  blocked, and how often the gateway's own close sets it off, are not known.
- **Two message 1s for one resize under Apple's viewer.** Two resizes took 3.0 s and
  brought two message 1s and two answers. The drags weren't in a set sequence. This fits the
  confirmed race that sometimes sends a second message 1 after a display change, but it was
  not tied to it.
- **When a hidden viewer gets the change.** Once shown again, the viewer got the change made
  while it was hidden after 8.0, 2.0 and 39.2 s, in three rounds. The doc had 2–7 s. The Mac
  has no schedule for pushing an owed change: arming after the show queues no refresh, and the
  change goes out when the sender next wakes. That fits an irregular delay, but three rounds
  don't give a range.
- **Why the first refresh request of a stream can bring a keyframe.** In an acknowledged
  stream, a refresh request brings a refresh picture, as the code routes it. The first such
  request, 8 s into the stream, still brought a full keyframe. The code didn't show why.
