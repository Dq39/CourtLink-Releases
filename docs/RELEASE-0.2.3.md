# CourtLink 0.2.3 R3 | Paired sessions and stall recovery

**Internal development only.** Distribution remains on hold. There is no approved guest download, public installer or automatic update for this candidate.

| Component | Candidate |
|---|---|
| Windows x64 application | 0.2.3 R3 |
| Engine | 0.0.41 R3 |
| Previous candidate | 0.2.3 R2 |
| Short-run comparison | 0.2.3 R1 |
| Guided session | CL23 R3, one host and one guest |
| Approval | Windows, hardware and private network checks pending |

## Receiver comparison under game load

An initial Windows comparison with synthetic video completed without missing software submissions on either configuration of Renderer 37 or experimental Renderer 38. That result covers a single receiver-only test with the game closed. The previously observed team-selection stalls remain unresolved.

The current internal study repeats the fixed feed while NBA 2K27 runs, then measures live window capture, hardware encoding, encrypted local video transport and presentation. It records game focus and separates late arrivals from post-decode misses. This study has no controller output, audio or certification credit. The new Windows build and its results are pending. Renderer 37 remains the live reference.

CPU vs CPU observation has a separate test entry for recording transitions. Active physical controller endurance and private two-PC checks remain mandatory. Interrupted local sessions can retain partial timing records for investigation.

## Changes under test

- The host and guest compare engine builds and keep track of the same two open applications between phases. Each connection still needs a fresh private invitation.
- A connection check sends a timed stream and small packets together. The report separates missing outbound probes, missing replies and late replies.
- Renderer 37 keeps its existing deadlines. The engine can prepare a spare picture after a stall and skip conversion when a decoded picture is already too old. Missed frames still count.
- Paired local reports put missing pictures, host delays, display submission times and optional game-event markers on a shared timeline.
- Guided local tests retain evidence after a failed run. A diagnostic run cannot override a failed safety check. Each private participant exports one session report containing prior attempts.

- The local guide now checks binary identity and settings separately from the ZIP creation date. It tracks consecutive attempts and verifies saved reports before advancing.
- The receiver report connects slow presentation calls to nearby expired frames. A timing overlap alone cannot establish the underlying cause.
- The internal developer kit has one entry point. Guest packaging and preflight checks remain part of the same Windows build.

## Performance policy

Strict 60 FPS remains the reference for offline NBA 2K27 through Modium. Higher rates are lab targets only. They require separate measurement of the game, hardware and network path.

## What remains

Local simulations do not establish internet performance. The team must still verify this Windows build, validate receiver stability, review both sides of an internal session across separate networks and confirm safe control release and reconnection. There is no public matchmaking or hosted relay.

Private testing requires the matching host and guest from one verified build. Earlier versions cannot join the guided R3 session. Do not post invitations, keys, personal logs or development files here.
