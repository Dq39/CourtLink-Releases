# CourtLink 0.2.3 R1 | Private playtest preparation

**Distribution is on hold.** This is the release record for an internal Windows x64 candidate. There is no approved guest download, public installer, or update manifest for 0.2.3.

| Component | Candidate |
|---|---|
| CourtLink application | 0.2.3 R1 |
| Engine | 0.0.40 R1 |
| Base | 0.2.2 R5 |
| Session protocol | CL23, one host and one trusted guest |
| Approval | Internal tests pending |

## What changed in R1

Two internal trials showed uneven playback after decode. R1 adds a separate single-device receiver comparison under the same scripted seat workload. It also separates capture and viewer freshness in the event log, explains a safety stop in the host window and preserves results when reopening a verified build. The reference test, release thresholds and manual approval requirement remain in place.

Windows playback and repeatability checks are pending. No performance improvement has been certified.

## What this candidate adds

- Guided Host and Join screens, audio and controller checks, display selection, and separate testing phases.
- An authenticated connection screen, one-use invites, and an optional operator-run relay for a private route between networks.
- A 15-minute offline gameplay profile, local release and re-arm controls, audio clock recovery, and a separate GPU timing experiment in the lab.
- One diagnostic ZIP per endpoint with prior attempts and a plain-language starting point for review.

## Verification before distribution

The portable test suite exercises transport, timing, simulated loss, audio recovery, input safety and report processing. Windows compilation, real hardware checks, repeated local trials, and matched internal reports from two networks are separate requirements. A human reviewer must confirm observed game behavior and recovery before approving a private trial.

A private test clearance does not authorize a public release. The release channel stays unchanged. Do not upload invites, private reports, game recordings, keys, or development source to this repository.
