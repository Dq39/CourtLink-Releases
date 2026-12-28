# CourtLink 0.2.3 R2 | Private playtest preparation

**Distribution is on hold.** This is the release record for an internal Windows x64 candidate. There is no approved guest download, public installer, or update manifest for 0.2.3.

| Component | Candidate |
|---|---|
| CourtLink application | 0.2.3 R2 |
| Engine | 0.0.40 R2 |
| Base | 0.2.3 R1 |
| Session protocol | CL23, one host and one trusted guest |
| Approval | Internal tests pending |

## What changed in R2

Two one-minute scripted trials of the previous candidate completed with all 3,600 frames submitted in each. R2 uses the same single-device Renderer 37 for the local drill, five-minute endurance test and private guest. Renderer 34 remains a comparison option. A clean short trial cannot establish performance across a network.

The application now checks for mixed app and engine files. Test reports include both short-run references and signed audio timing by minute. The guided local checklist groups evidence for review and excludes comparison runs. The original strict video, audio, input and operator checks remain in force.

## What this candidate adds

- Guided Host and Join screens, audio and controller checks, display selection, and separate testing phases.
- An authenticated connection screen, one-use invites, and an optional operator-run relay for a private route between networks.
- A 15-minute offline gameplay profile, local release and re-arm controls, audio clock recovery, and a separate GPU timing experiment in the lab.
- One diagnostic ZIP per endpoint with prior attempts and a plain-language starting point for review.

## Verification before distribution

The portable test suite exercises transport, timing, simulated loss, audio recovery, input safety and report processing. Windows compilation, real hardware checks, repeated local trials, and matched internal reports from two networks are separate requirements. A human reviewer must confirm observed game behavior and recovery before approving a private trial.

A private test clearance does not authorize a public release. The release channel stays unchanged. Do not upload invites, private reports, game recordings, keys, or development source to this repository.
