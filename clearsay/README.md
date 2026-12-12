# ClearSay

A free, private one-minute speaking practice tool by Fatima Javed, built with AI assistance.

[Try ClearSay](https://powerpufftechie.github.io/fatima.github.io/clearsay/)

## Problem and hypothesis
People preparing for interviews or meetings need a low-pressure way to practice making one clear point. The hypothesis is that a short prompt, a repeatable structure, and listening to a second take will make practice easier to start. This is an early prototype; no user outcomes have been measured yet.

## What works in v1
- 15 prompts across interviews, meetings, and everyday conversations.
- A 60-second timer with early finish and automatic completion.
- Optional browser microphone recording, playback, download, and deletion.
- Point → example → takeaway guidance and a three-item self-review.
- Responsive layout and keyboard-accessible native controls.

## Product choices
No account, backend, analytics, ads, paid APIs, or automated speech scoring. Self-review is explicitly labeled: the app does not judge articulation, accent, or speaking ability. Removing cloud transcription keeps the initial experience free and avoids uploading personal recordings. AI feedback is a possible later experiment, not a claimed feature.

Audio remains in tab memory until replaced, deleted, or the page closes. Downloads remain on the user's device. Hosting providers still receive normal website requests; the app itself sends no audio or analytics. Recording needs microphone permission and a browser supporting MediaRecorder on HTTPS or localhost. Timer-only practice is available without a microphone. Keep the page open during practice; mobile operating systems can suspend background tabs.

## Run locally
From this repository root:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/clearsay/ . No install or build step is needed.

## Validation checklist
- Start without recording; verify countdown and automatic finish at 60 seconds.
- Record a short answer, finish, play it, download it, and delete it.
- Deny microphone permission and verify timer-only recovery.
- Repeat a take and verify the previous recording is cleared.
- Switch all prompt categories and cycle each set.
- Check keyboard operation and a narrow mobile viewport.
- Test microphone recording on iPhone Safari and Android Chrome before a broad launch.

## First user study
Recruit five volunteers. Ask each to complete two takes of the same prompt, then ask: Was starting easy? What changed in your second take? Would you return tomorrow? Observe completion and collect voluntary feedback; do not collect recordings. Success target (not a result): four of five complete a practice independently and three want to use it again.

## Next iterations
1. Address observed usability issues from five testers.
2. Explore user-authored prompts and optional local practice history.
3. Evaluate whether users actually need transcription before adding costs or data sharing.

## Sharing draft
I built ClearSay, a free little space to practice saying one thing clearly in 60 seconds. Pick a prompt, record an answer, and listen back. No signup; audio stays in your browser. I'd love five people to try two takes and tell me what felt useful or awkward.

## Portfolio note
This prototype demonstrates product scoping, a privacy-conscious interaction model, browser-based implementation, and an explicit validation plan. The next case-study update should include real feedback, changes made, and measured outcomes—not invented adoption numbers.
