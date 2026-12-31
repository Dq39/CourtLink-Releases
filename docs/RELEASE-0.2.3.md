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

## Integrated gameplay stability and motion clarity

The game-load comparison completed six one-minute software screens on one Windows PC. It included a moving pattern and live local video of offline team selection. The operator saw moving-edge blur in parts of the pattern. Software presentation counts cannot establish physical display clarity. This comparison excluded game audio and controller output.

The four-condition Windows comparison reproduced intermittent video stalls during team selection, including in the video-only run. The receiver decoded the video but missed presentation deadlines. The cause of the long presentation calls is still under investigation.

All six local display rounds looked and sounded smooth to the operator. An independent review found that a presentation setting had disabled a latency check in two rounds. Four rounds met the strict timing requirements. Both Renderer 39 rounds exceeded the limit. The development source now applies the same latency rule to every display candidate.

Renderer 37 Quiet submitted every scheduled frame in the first five-minute offline CPU game on one Windows PC. This test included continuous game sound and scripted traffic with game controller output disabled. All five minutes met the software timing requirements. The tester saw occasional tearing, so visual quality remains under review.

The next Windows check requests synchronized presentation on the receiver with the same queue limit and timing requirements. This experimental option needs Windows compilation and observation on the target displays. The earlier presentation mode remains available for comparison. Neither test grants controller or competitive qualification. Renderer 38 remains available as an alternative. Renderer 39 stays experimental.

Two timed local simulations missed video deadlines. Physical controller endurance and private two-PC validation remain separate requirements.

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
