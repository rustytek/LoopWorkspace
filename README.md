# LoopWorkspace (rustytek fork)

Personal fork of [LoopKit/LoopWorkspace](https://github.com/LoopKit/LoopWorkspace) — the
Xcode workspace for building **Loop**, a do-it-yourself (DIY) automated insulin delivery
app for iOS and watchOS. This fork currently tracks the LoopKit community **`next-dev`**
development line (Loop version 3.15.2), pinned at upstream commit `76a02a0` (2026-12-01).

> **⚠️ Safety notice (inherited from upstream, still fully applicable):** Loop is an
> experimental, do-it-yourself medical device system. It is **not** FDA-cleared or
> approved, is not commercially supported, and is built and used **entirely at your own
> risk**. The `next-dev` line is *development* software — less tested than Loop releases.
> Nothing in this repository is medical advice; therapy settings and clinical decisions
> belong to the user and their healthcare provider. See
> [LoopDocs](https://loopkit.github.io/loopdocs/) for the full safety and usage guidance.

## Capabilities

What building this workspace actually gives you today (the `next-dev` feature set —
see `docs/loop-diy-whats-new.md` for the full user-facing list):

- **Closed-loop insulin delivery** for supported pumps: Omnipod (Eros, DASH, and
  Omnipod 5 via the consolidated OmnipodKit driver), Medtrum Nano/TouchCare, and
  Medtronic Minimed (with DIY cannula-age/insulin-age tracking).
- **CGM support:** Dexcom G7/ONE+/Stelo paired directly (no Dexcom app required,
  optional Apple Watch direct reads), Dexcom G6, FreeStyle Libre 3/3+ (native LibreLoop),
  Libre via LibreTransmitter, Senseonics Eversense, and Nightscout-as-CGM.
- **Redesigned presets** — typed Pre-Meal/Activity/Custom overrides with scheduling,
  insulin-needs adjustment, guardrails, and required training.
- **A glucose alerts system** — per-profile urgent-low/low/high/predicted-low thresholds
  with alarm sounds, shown in the user's glucose unit, with iOS 26 critical-alert support.
- **A statistics page** — standard AGP report (time-in-range, GMI, variability over
  7–90 days) plus daily insulin totals.
- **The Tidepool-derived algorithm package** — smoother forecasts, selectable
  carb-absorption models, ISF-timeline-aware dose effects, noise guards, and opt-in
  Algorithm Experiments (all off by default).
- **Remote services** — Nightscout upload/remote commands, Tidepool Service, optional
  analytics/logging services (Amplitude, Loggly, Mixpanel — none required).
- **Two build paths:** browser-only builds to TestFlight via GitHub Actions/fastlane,
  or full local builds with a Mac and Xcode.

## Limitations / non-goals

- **This fork adds no unique committed code.** Every commit here is upstream LoopKit
  `next-dev` content; the fork exists for personal builds, not for developing Loop.
  The only personalization is local signing configuration (see below).
- **Development-line software.** `next-dev` is where Tidepool→DIY sync work and new
  device drivers land before they are release-hardened. Sync docs note build-verification
  and regression-testing as ongoing concerns; expect breakage risk well above release
  branches (`main`) or the stable `dev` line.
- **Not medical advice, not a regulated product.** No support channel ships with the
  fork; upstream community support is via LoopDocs and the Loop community forums.
- **Browser builds require a paid Apple Developer account** plus GitHub repository
  secrets/signing certificates (configured in GitHub, never in this repo). Mac builds
  to a physical device also require a developer account.
- **Minimum iOS 17.6** per `Loop/Loop.xcconfig` (DIY deliberately stays below
  Tidepool's higher floor); some features (critical alerts) need iOS 26.
- The `alive-dev`/`alive-main` branches are stale legacy browser-build artifacts, not
  active lines.
- No test automation is run by the fork itself. Upstream ships unit tests inside the
  submodule repos (run from the workspace scheme in Xcode); `.circleci` and the GitHub
  workflows are upstream's CI, not this fork's.

## Building

The Loop app can be built using GitHub in a browser on any computer or using a Mac with Xcode.

* Non-developers may prefer the GitHub method
* Developers or Loopers who want full build control may prefer the Mac/Xcode method

### GitHub Build Instructions

The GitHub Build Instructions are at this [link](fastlane/testflight.md) and further expanded in [LoopDocs: Browser Build](https://loopkit.github.io/loopdocs/gh-actions/gh-overview/).

Note: the browser-build workflows sync the fork from `LoopKit/LoopWorkspace` using the
*same branch name* — since upstream currently has no `next-dev` branch, automatic
upstream syncing on `Next-dev` will find nothing new (which is what you want while
upstream reorganizes its branches; review before switching lines).

### Mac/Xcode Build Instructions

Additional instructions are found in [LoopDocs: Mac/Xcode Build](https://loopkit.github.io/loopdocs/build/overview/).

#### Clone

This repository uses git submodules to pull in the various workspace dependencies.

To clone this repo:

```
git clone --branch=<branch> --recurse-submodules https://github.com/LoopKit/LoopWorkspace
```

Replace `<branch>` with the initial LoopWorkspace repository branch you wish to checkout
(for this fork: `Next-dev`, and the clone URL would be
`https://github.com/rustytek/LoopWorkspace`).

#### Open

Change to the cloned directory and open the workspace in Xcode:

```
cd LoopWorkspace
xed .
```

#### Input your development team

You should be able to build to a simulator without changing anything. But if you wish to build to a real device, you'll need a developer account, and you'll need to tell Xcode about your team id, which you can find at https://developer.apple.com/.

Select the LoopConfigOverride file in Xcode's project navigator, uncomment the `LOOP_DEVELOPMENT_TEAM`, and replace the existing team id with your own id.

*In this fork that edit is already present locally as an uncommitted change — that is
the expected, documented personalization step, not stray modification.*

#### Build

Select the "LoopWorkspace" scheme (not the "Loop" scheme) and Build, Run, or Test.

## Outputs / operational behavior

- Builds produce the Loop iOS app plus companion watchOS app, widgets, and extensions.
- Browser builds upload to the owner's TestFlight only; nothing is distributed publicly.
- Loop stores and processes sensitive health data (glucose, insulin, carbs) on-device
  and in Apple Health; optional uploads to Nightscout/Tidepool go only to services the
  user configures. Browser-build signing assets live in a private Match certificates
  repo and GitHub secrets — never in this repository.

## Development / verification notes

- There is no fork-level test suite. Upstream unit tests live in the submodules and run
  through the LoopWorkspace scheme in Xcode.
- Compile smoke test: build the `LoopWorkspace` scheme for an iOS simulator.
- The Tidepool→DIY sync machinery that produced this code line is documented in
  `LOOPKIT_SYNC_PROCESS.md`, `SYNC_PROGRESS.md`, `sync-docs/`, and
  `docs/loop-diy-sync-dev-notes.md` — required reading before touching any submodule pin
  or merging upstream changes.
- Agent-facing operational detail is in [`AGENTS.md`](AGENTS.md).
