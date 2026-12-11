# AGENTS.md — LoopWorkspace (rustytek fork)

This is the authoritative project and agent-instruction file for this repository.
`CLAUDE.md` is a compatibility pointer only.

## Project Overview

Personal fork of [LoopKit/LoopWorkspace](https://github.com/LoopKit/LoopWorkspace) — the
Xcode workspace / git superproject used to build **Loop**, a DIY automated insulin
delivery (AID) app for iOS + watchOS. The fork exists for **personal builds**, not for
developing Loop itself.

- Repo: https://github.com/rustytek/LoopWorkspace (fork of LoopKit/LoopWorkspace)
- Current branch: `Next-dev` — byte-identical to upstream LoopKit `next-dev` at commit
  `76a02a0` (2026-12-01); **zero fork-unique commits**
- App version pinned in `VersionOverride.xcconfig`: Loop 3.15.2 (build 58)
- Language/stack: Swift, Xcode workspace, 25 git submodules, fastlane + GitHub Actions
  for browser builds
- Remotes: `origin` = rustytek fork, `upstream` = LoopKit/LoopWorkspace

### What `next-dev` is

The LoopKit community development line that absorbed ~2 years of Tidepool Loop work via
documented syncs (2026-03-10, 2026-05-11, 2026-10-12) and then added DIY-only features
(new device drivers, statistics/AGP page, glucose alerts, redesigned presets, algorithm
experiments). It is development software — less tested than `main` releases. Note that
upstream LoopKit/LoopWorkspace currently has **no live `next-dev` branch** (branch
reorganization in progress — see `flip/*` branches upstream); this fork is pinned at the
last next-dev tip.

### Medical-device safety frame (never violate)

- Loop is an experimental DIY medical device system: not FDA-cleared, no commercial
  support, use entirely at the user's own risk. Preserve these caveats in any user-facing
  writing.
- Agents must **never give medical or dosing advice** — document software/build status
  only. Therapy settings belong to the user and their clinician.
- The app handles sensitive health data and can physically control an insulin pump.
  Treat every change as safety-relevant even when it looks cosmetic.

## Architecture / Layout

```
LoopWorkspace.xcworkspace/   The Xcode workspace; build scheme "LoopWorkspace" (NOT "Loop")
<Submodule dirs>/            25 submodules — the actual source code (Loop, LoopKit,
                             LoopAlgorithm, pump/CGM drivers, services). See .gitmodules
LoopConfigOverride.xcconfig  Personal build overrides (signing team, feature flags).
                             GITIGNORED-adjacent by convention — see "Signing" below
VersionOverride.xcconfig     Marketing version / build number for DIY builds
InfoCustomizations.txt       Browser-build customization input (TidepoolServiceClientId)
OverrideAssets*.xcassets     App-icon overrides for browser builds
fastlane/                    Fastfile, Matchfile, testflight.md — browser build machinery
.github/workflows/           Browser-build actions: build_loop.yml, build_loop_auto.yml,
                             add_identifiers.yml, create_certs.yml, validate_secrets.yml
Scripts/                     sync.swift (upstream PR automation), localization scripts,
                             update_submodule_refs.sh
.circleci/                   Upstream CI config (not the fork's)
docs/                        loop-diy-whats-new.md (user-facing feature guide),
                             loop-diy-sync-dev-notes.md (developer sync record) — both
                             excellent, read them before non-trivial work
LOOPKIT_SYNC_PROCESS.md      The Tidepool→DIY merge process manual
SYNC_PROGRESS.md             Status table for the 2026-05-11 sync
sync-docs/                   Per-repo conflict-resolution logs (Loop, LoopAlgorithm)
patches/                     Drop-in directory for workspace-level patches (currently
                             only a placeholder readme)
Gemfile{,.lock}              fastlane dependency pins
```

### Key structural facts

- **There is no application code at the top level.** Everything built is in submodules,
  pinned by gitlink. `git submodule status` shows each pin. Changing behavior means
  changing a submodule pin or a submodule's content — never editing submodule working
  trees casually (they are separate repos with their own remotes/branches).
- `SUBMODULE_UPSTREAMS.md` is the authority on which repo is the *real* upstream for
  each submodule (several LoopKit repos are integration forks of community drivers like
  OmnipodKit, MedtrumKit, EversenseKit, GlookoService). PR policy lives there.
- The algorithm is the **`tidepool-org/LoopAlgorithm` Swift package** consumed via the
  workspace `Package.resolved` — a pure function (`LoopAlgorithm.run(input:)`), no
  HealthKit dependency. The old inline-algorithm guidance in LOOPKIT_SYNC_PROCESS.md is
  partly stale; `docs/loop-diy-sync-dev-notes.md` §2 is the current truth.
- DIY uses `.xcstrings` string catalogs; Tidepool uses `.strings`. Never re-add
  `.strings` file references when merging (build-breaking).
- DIY divergences that must be defended in any merge are enumerated in
  `docs/loop-diy-sync-dev-notes.md` §4 and `SYNC_PROGRESS.md` — e.g. max-basal filtering,
  OmniBLE/OmniKit reentrant-lock fixes, Nightscout APNS responses, MinimedKit CAGE/IAGE,
  minimum iOS 17.6 floor.

## Build / Test / Verification Commands

No fork-level CI or test suite. Verification:

```bash
# Clone (with submodules)
git clone --branch=Next-dev --recurse-submodules https://github.com/rustytek/LoopWorkspace
cd LoopWorkspace

# Open in Xcode
xed .

# Compile smoke test (CLI equivalent of building in Xcode)
xcodebuild build -workspace LoopWorkspace.xcworkspace -scheme LoopWorkspace \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

- In Xcode: select the **LoopWorkspace** scheme (not "Loop"), then Build/Run/Test.
  Simulator builds work without signing configuration; device builds need a team ID.
- Upstream unit tests live inside submodules and run through the workspace scheme's
  Test action.
- Browser build path: see `fastlane/testflight.md`; workflows in `.github/workflows/`
  are manual/scheduled and require GitHub secrets (`GH_PAT`, Match encryption key,
  Apple certificates — all configured in GitHub, never in this repo).

## Conventions and Constraints

- **Do not commit or push from this workspace as part of routine edits** — git
  operations are managed through the central parent-repo workflow.
- **Pre-existing uncommitted change — preserve it:** `LoopConfigOverride.xcconfig` has
  `LOOP_DEVELOPMENT_TEAM` uncommented with the owner's personal Apple Developer team ID.
  This is the documented, expected personalization step for device builds. Do not revert
  it, do not "fix" it, and **never quote the team ID value** in docs, commits, or
  reports. Note the same file enables `EXPERIMENTAL_FEATURES_ENABLED SIMULATORS_ENABLED
  ALLOW_ALGORITHM_EXPERIMENTS DEBUG_FEATURES_ENABLED` — that is upstream's committed
  default for this file on next-dev, not a local modification.
- **Never commit secrets or signing material**: no certificates, provisioning profiles,
  Match keys, GitHub tokens, or Apple IDs. Browser-build secrets live in GitHub
  settings and a separate private Match certificates repo.
- **Do not bump submodule pins casually.** Pin bumps are how upstream ships integrated,
  tested change sets; ad-hoc bumps can silently drop the defended DIY divergences. Any
  sync/merge work must follow `LOOPKIT_SYNC_PROCESS.md` and update `SYNC_PROGRESS.md` +
  `sync-docs/`.
- **Do not treat upstream `dev`/`main` as a fast-forward target** for this branch —
  `next-dev` diverges deliberately (303 ahead / ~26 behind upstream dev at last check).
- The `alive-dev`/`alive-main` branches are stale legacy artifacts; ignore them.
- The workspace does not auto-open or auto-build anything; all builds are deliberate.

## Operational / Privacy / Security Notes

- **Health data**: the built app processes glucose/insulin/carb data on-device and in
  Apple Health; Nightscout/Tidepool uploads occur only per user configuration. Never
  place real health data in the repo or in documentation.
- **Public fork**: anything committed here is public. The Apple Developer team ID in
  the uncommitted override file is low-sensitivity (it appears in any distributed app
  binary) but is personal information — prefer not to publish it without user sign-off.
- **Zippopotamus-style caution doesn't apply, but network services do**: Nightscout,
  Dexcom Share, Tidepool and Apple services are user-configured endpoints; never hardcode
  personal instance URLs or credentials.
- **Browser-build supply chain**: the fastlane/Match/GitHub Actions path handles real
  signing identities. Changes to `fastlane/`, `.github/workflows/`, or `create_certs`/
  `add_identifiers` workflows are security-sensitive — flag for user review.
- LibreLoop downloads Libre lookup tables from Arweave at runtime (pinned by digest);
  `RoundWhiteDiscKit` ships without them by design — see dev-notes §7.1 before touching
  those submodules.

## Implemented vs. partial vs. planned

- **Implemented (upstream next-dev)**: full feature set summarized in README.md and
  detailed in `docs/loop-diy-whats-new.md`.
- **Partial/ongoing (upstream)**: post-sync build verification and regression testing
  per `SYNC_PROGRESS.md`; some features (Algorithm Experiments) are opt-in and
  explicitly experimental.
- **Fork-local**: nothing beyond build personalization. No fork-specific features are
  planned or present — if the user asks for one, clarify whether it belongs upstream.
- **Watch for**: upstream branch reorganization (`flip/merge-dev-into-next-dev`,
  `chore/version-3.17.0`) may change where this line lives; re-check
  `git ls-remote upstream` before assuming `next-dev` still exists upstream.

## Agent Quick Reference

| Task | Where |
|------|-------|
| Understand a user-facing feature | `docs/loop-diy-whats-new.md` |
| Understand sync/merge history & divergences | `docs/loop-diy-sync-dev-notes.md`, `SYNC_PROGRESS.md`, `sync-docs/` |
| Change build/signing personalization | `LoopConfigOverride.xcconfig` (preserve existing uncommitted edit) |
| Bump a submodule | Follow `LOOPKIT_SYNC_PROCESS.md`; check `SUBMODULE_UPSTREAMS.md` first |
| Browser build setup | `fastlane/testflight.md` |
| Verify a change | `xcodebuild` workspace build per above |
