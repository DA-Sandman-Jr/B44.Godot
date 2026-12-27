> **Auto-generated from `CLAUDE.md`** — edit the sibling `CLAUDE.md` instead. Direct changes are overwritten by B44.Standards on the next synchronized build.

# B44.Godot — Engine-Coupled Adapters and Composition Smoke Testing

<!-- B44 ORGANIZATION GUIDANCE: START -->
## B44 Organization Guidance

- `AGENTS.md` files are auto-generated on build; see the generated header for the source file to edit.
- Before editing or reviewing a file, read and follow every applicable `AGENTS.md` from the repository root through that file's directory. Nearer instructions override broader instructions.
- Analyzer severities live in the `B44.Standards` packaged globalconfig, never in a repository `.editorconfig`. Repository editorconfigs own style and whitespace only; tune analyzer policy upstream in the package.
- Public server/function and endpoint-owning projects set `<B44SecuritySensitive>true</B44SecuritySensitive>` in `Directory.Build.props`; B44.Standards then enables the complete SDK Security category at a target-level-pinned rule set.
- Fix shared behavior in the B44 package that owns it; do not fork or paste a local copy into a consumer repository.
- Use compatibility-bounded floating versions for internal B44 packages in every consumer, including production: pre-1.0 packages use `0.<minor>.*`, while stable packages use `<major>.*`. Package owners bump the excluded boundary for breaking changes, and consumers cross that boundary manually. Never use an unbounded `*`. Enforcement-expanding Standards changes bump the minor version and never enter an existing patch float. Those floats are the whole dependency policy: never enable NuGet lock files (`RestorePackagesWithLockFile`, locked restore or `NuGetLockFilePath`) or commit a `packages*.lock.json`, which would pin every float until someone refreshed it by hand.
- Treat roughly 350 physical lines as a review warning for production source files. New production files should normally stay at or below 500 lines; files above 650 lines require a clear cohesion-based reason.
- Existing oversized files must not grow unless the same change performs a real extraction and leaves the file smaller. Coordinators coordinate; do not evade the limit with cosmetic partial classes, one-method services, generic utility dumping grounds, or needless factories.
- `B44.Standards` fails the build on drift it can decide mechanically: an engine assembly or source generator reaching an engine-free project, a banned-symbol boundary whose analyzer is missing (which leaves the ban list inert), a `*.Tests` project that would discover no tests, a production reference to a test project, an unbounded `*` float on an internal B44 package, and — where the repository opts in — committed build debris, analyzer suppressions past its budget, and warnings that no longer fail the build. Each check names the property that turns it off; raise a budget or add an exemption in `Directory.Build.props` in the same change that needs it, so the decision is visible in review rather than silent.
- Generated guidance is verified, not trusted. Build with `-p:B44AgentSyncVerifyOnly=true` in CI so a stale `AGENTS.md`, managed `AGENTS.md` block, or `.b44/B44.Tooling.md` fails the build instead of being silently rewritten by whoever builds next. Hand-authored prose is a different thing and no build can check it: repository-local guidance that names types, counts, or responsibilities goes stale silently and actively misleads the next change, because guidance is read as instructions. Re-read the prose nearest the code you just changed.
- Use one working branch for a coherent body of related work. Commit and checkpoint locally as often as useful, but open one pull request only when the branch is a meaningful, independently landable integration unit. A finished subtask, checkpoint, agent turn, desire to run hosted CI, or desire for branch cleanup is not by itself a reason for another PR; keep tightly related implementation slices on the same branch when they are intended to land as one result.
- Hosted GitHub Actions validation is a deliberate checkpoint, never the development feedback loop. Validate locally with the repository's prescribed build, test, formatting, architecture, and engine or runtime checks throughout implementation, and report that evidence in the handoff or PR. In private repositories, routine commits, pushes, pull requests and merges do not launch hosted build, test, format, engine, or smoke validation: it is requested manually through `workflow_dispatch` after a meaningful feature, an Epic or cross-component integration change, or before a release, for an independent clean-runner proof; do not dispatch it unless asked. Public repositories, where standard GitHub-hosted runners are free, keep their automatic push and pull-request validation and any required status checks. Tag-triggered release and publication workflows stay automatic, and reusable `workflow_call` workflows stay callable.
- A separate PR before the larger body is complete remains appropriate when the result is independently useful and should land first, another repository genuinely depends on it, a package or release boundary requires it, hosted-only infrastructure must be exercised, a deliberate approval, clean-review, provenance, security, or human-decision process requires a distinct candidate, or separation materially lowers integration or rollback risk. Do not collapse genuine approval boundaries merely to save Actions usage.
- When approved work on a non-default GitHub branch is meant to land, merge it through its pull request rather than direct-merging the branch into its base. The PR remains the merge and branch-cleanup mechanism, and any explicit human-approval requirement still controls whether merge is allowed. After landing, verify both the merged PR and removal of the head branch when automatic head-branch deletion is configured; if repository rules or settings prevent deletion, report the residual branch explicitly. Never merge rejected, abandoned, or unapproved work merely to trigger cleanup.
- An architectural rule that can be stated as "this layer must not call these members" is cheap to enforce: put the members in a `BannedSymbols.<Rule>.txt` and register it with `B44BannedSymbols` on the projects the rule governs. Prefer that over leaving the rule to review forever. Rules that cannot be written as an exact list stay in the owning repository's own architecture tests.
- Extraction is judged on the capability, not on a headcount of repositories. A single real consumer is enough to extract a bounded reusable capability when it solves a recognizable reusable problem rather than a one-project quirk, its seam is small and coherent, its API stays natural and domain-facing without caller-specific assumptions, independent evidence says the reuse is real, and nothing speculative has to be built around it. That evidence can be another project, a genre or domain pattern, existing B44 work, donor or reuse findings already translated into neutral requirements, or established practice — a second consumer is one form of it, not a precondition. Keep behavior local instead when the reusable seam is unclear, when it is still strongly shaped by one project's rules, vocabulary, presentation, or implementation, or when extracting it would require machinery no caller needs yet.
- Recognizing a capability and choosing its home are separate decisions. Shared behavior belongs to the package that naturally owns it; nothing lands in `B44.Common` by default, and no package becomes a general utility dump. A primitive that turns up independently in a second repository does not by itself extract anything, but it is a strong ownership-review trigger and a reason to reconsider a shared home against a project-specific one: record both call sites in the relevant work item and settle ownership there. Nothing automates this: whether two near-identical functions are the same concept, or the same formula serving different intents, is a design judgement.
- Generalized infrastructure raises the bar rather than inheriting the bounded one. Cross-capability foundations, generalized orchestration, registries and schedulers, transaction or authority frameworks, plugin and policy architectures, portfolio-wide Standards rules, and abstractions that mostly serve hypothetical future consumers need concrete pressure from multiple independent real consumers — normally at least two — before they exist at all. The goal is a broad repertoire of useful bounded capabilities, not a universal game engine.
- Before automated analyzer fixes, baseline measurement, scripted bulk text rewrites, or consuming a freshly published package, read `.b44/B44.Tooling.md`.
- Godot writes a `.uid` file beside a script and uses it as that script's stable identifier. Commit every one Godot generates and never add `*.uid` to `.gitignore`: without a committed sidecar, references break as soon as the repository is cloned onto another machine, including a CI runner doing a fresh checkout. A sidecar Godot has not written yet is not a defect and not tracked debt — nothing requires one, no build or CI check reports a missing one, and a UID is never hand-written to satisfy a check, because a fabricated value looks authoritative and resolves to nothing. Godot generates sidecars for C# scripts under the project directory, including engine-free `Core` and test projects it never loads; those are committed too. What is checked is the sidecar that outlives its file: a tracked `.uid` or `.import` whose principal file is no longer tracked is orphaned debris and fails repository hygiene.
- Use ordinary modern .NET naming and structure; B44 has no house dialect and writes no analyzer to defend one. Use a file-scoped `namespace` that mirrors the file's folder path beneath the project root, `I`-prefixed interfaces, an `Async` suffix on production methods returning `Task` or `ValueTask`, and a file named for the type that owns it. Default the root namespace to the assembly name. A game Core may use the game root namespace so its domain namespaces remain stable across project boundaries. These stay prose because their exceptions are legitimate rather than rare: a polyfill must declare `System.Runtime.CompilerServices` wherever it sits, `Main` cannot take a suffix, and a small companion enum or interface belongs beside the type it serves rather than alone in a file of its own. One public type per file is not a rule — `MA0048` is off deliberately — and grouping unrelated public types is a review question. Packaged libraries document their public types with XML comments; applications do not, which is why `CS1591` sits in `B44AllowedNoWarn` portfolio-wide.
- A test project is named `*.Tests` and its classes end in `Tests`. That first half is load-bearing — the Standards test overlay and the test-integrity guard both key on the suffix — and the rest of a suite is the repository's own: test-method phrasing, test-double vocabulary (`Fake`, `Stub`, `Spy`, prefixed or suffixed), shared doubles in a `Fixtures/` folder or beside the test that needs them, and `src/` plus `tests/` folders or flat project directories. Each is consistent within a repository and deliberately not unified across the portfolio; do not rename an existing suite to match another one. Hand-written doubles are the default, and a mocking framework is the exception rather than the starting point.
- Each repository keeps a root `BACKLOG.md` for agreed-but-not-started work and known defects, with defects in their own section so they stay distinct from planned work. It is authored by hand, never generated and never gated by the build — an empty file written to satisfy a check is worse than no file. Cross-repository work has no mandated repository home. Keep its canonical plan with the work, respect repository visibility, and link each consumer's own tasks to it rather than duplicating the plan.
- Engine- or framework-coupled adapters have separate projects and packages and never enter an engine-free dependency graph. A separate repository is the default for an independently released adapter or a distinct licensing/publication boundary. An explicitly approved coordinated private package family may keep its adapters in the owning repository when project-level guards enforce engine isolation literally; document that ownership decision rather than inventing a folder-based exception to a global guard.
- Keep licensing boundaries explicit. Source governed by terms different from a repository's `LICENSE` belongs behind a separately documented repository/package boundary with its provenance and required notices intact.
<!-- B44 ORGANIZATION GUIDANCE: END -->

The public B44 repository for shared Godot adapters. It keeps public portable
packages engine-free and gives engine integration its own release boundary.

Published as the `B44.Godot` package on nuget.org, consumed by B44 games.

## Hard Rules

- **This owns public shared Godot adapters.** Games own their presentation;
  separately authorized private adapters retain their own package boundary.
  Portable capabilities belong in their natural engine-free owner. Pure logic
  may live here when it supports an adapter's contract and stays engine-free.
- **Thin adapters only.** This is a bridge over primitives that already exist in
  `B44.Common`, not a second home for game logic. No game rules, no game state,
  no payload schemas, no content catalogs, no scene-flow authority, no global
  service location.
- **Admission follows the canonical capability policy.** A bounded adapter
  may serve one real consumer with independent reuse evidence and a small,
  natural API. Broad orchestration needs multiple independent consumers;
  repeated similar code triggers ownership review rather than automatic admission.
- **Pure logic stays testable without the engine.** Pass/fail rules, parsing,
  and formatting go in plain classes with no Godot types; `Node` subclasses stay
  thin shells over them. There is no Godot binary on a typical dev machine or on
  a CI runner before the install step, so anything that needs one to be tested
  effectively is not tested.
- **This repository owns the smoke marker and exit-code contract.** Games
  conform to it. Three games inventing three protocols is the duplication this
  package exists to prevent.

## Versioning & Publish — Decision Record

`B44.Common`, `B44.Standards`, and `B44.Godot` each ship from their own public
repository and version **independently**. `B44.Godot` publishes from its own
`v*` tags; its number does not track either package and should not be expected
to.

Consumers float it `0.<minor>.*` while pre-1.0, like every other internal B44
package. Enforcement- or contract-expanding changes — notably any change to the
smoke marker or exit codes — bump the minor version and never enter an existing
patch float.

## Godot Version Coupling — Decision Record

The library compiles against `GodotSharp` with `PrivateAssets="all"`: the
reference is compile-time only and does not flow to consumers, so a game's
`Godot.NET.Sdk` supplies the runtime assemblies and the two cannot fight.

Pinned to **4.8.0**, matching the active private consumers' Godot SDK version
as of 2026-12-20, when they moved up together from 4.7.2. Godot-side code
churns on the engine's release cadence rather than ours, which is a stated
reason this repository is separate — so raising
the pin is a deliberate act, not a routine dependency bump.

`GodotSharp` and `Godot.SourceGenerators` move together: generated code calls
types that only the matching `GodotSharp` declares. `GodotSharp` 4.8 ships only a
`net10.0` assembly, so the pin also raised this package from `net8.0` to
`net10.0`. That is a 0.4.0 boundary rather than a 0.3 patch, because older hosts
break in two different ways. A `net8.0` host fails to restore. A `net10.0` host on
Godot 4.7 restores and builds, but the engine never calls the packaged `_Ready`
or `_Process`: the smoke runner prints no marker and the process still exits 0
(run on Godot 4.7.0, 2026-12-26; 0.3.6 passes there). Those hosts stay on
`0.3.*`. A missing marker is a failure, never a pass.

The reusable workflow takes `godot-version` as a **required input with no
default**, so each consuming game owns the version it tests against and this
repository never needs editing when Godot releases.

## The Smoke Contract

Four steps, deliberately four abstractions and not two:

1. The **game** exposes `Initializing` / `Ready` / `Failed` plus diagnostics, by
   implementing `IB44StartupProbe`. It owns its own lifecycle vocabulary.
2. The **harness** (`B44SmokeRunner`) observes that and checks required
   autoloads, declared node paths, and engine errors emitted after its logger is
   registered in `_Ready`. Autoload-phase failures happen earlier and remain the
   game probe's responsibility.
3. The harness emits one standardized **marker line** and a human-readable
   report, then quits with a deterministic exit code.
4. The **workflow** asserts on the marker and the exit code.

Collapsing steps 1 and 3 into "the same signal" is the mistake to avoid: the
game's state is its own concern, and the marker is a CI artifact. They must
agree, not be identical.

## Validation Module — Decision Record

Four games (TimeMachineClicker, NowhereToNest, TicTacHoe, WhispersOfTheEarth) each
carried an identical `ProofRunner.ps1` and near-identical verdict code in their
`validate.ps1`; a verdict defect (a required step that could not run still
passed) had to be fixed four times. The local half of the smoke contract belongs
beside its CI half, so 0.3.6 ships both as one PowerShell module: the proof runner
(bounded launch, proof verdict, isolated user directories) and the validation
ledger (steps, `summary.json`, exit codes 0 PASSED, 1 FAILED, 2 UNAVAILABLE,
3 INCOMPLETE). The exit codes are a contract: changing them is contract-expanding
and bumps the minor version.

Games keep scope membership, step lists, proof scripts, fixtures, expected
diagnostics and test-count parsing. The boundary probes in each `validate.ps1`
(inject a forbidden reference and require a B44.Standards guard to reject it)
are also near-identical, but they exercise B44.Standards guards, so their natural
owner is B44.Standards; they stay local until that ownership is reviewed there.

The module arrives with the package, so a consumer restores its host before
importing it, and its bootstrap writes a summary of its own when that fails. Once
`Start-Validation` runs, the module keeps the summary current itself: it reads FAILED
until `Complete-Validation` decides, a step that cannot launch is a failed step, and a
failure outranks `-Unavailable`. One limit bounds a process's exit and its output
together, because a process the proof started can hold the pipes open after it exits.
Its tests need PowerShell 7 (`pwsh`), which the hosted runners provide.

## Shipping a Godot `Node` in a NuGet Package — Decision Record

This is not the ordinary case, and Godot's tooling assumes the ordinary case in
two ways that both fail silently. Both cost a full debugging cycle in 0.1.x, and
both are load-bearing — changing either re-breaks the harness with no error
message anywhere.

1. **The source generators ship inside `Godot.NET.Sdk`, not `GodotSharp`.** This
   package builds on `Microsoft.NET.Sdk`, so it must reference
   `Godot.SourceGenerators` explicitly, as an analyzer. Without it the build
   emits zero generated files and a `Node` declared here gets no
   `InvokeGodotClassMethod` override — which is how the engine dispatches
   `_Ready` and `_Process` to C#. Overridden callbacks are simply never called.
   A consuming game's generator does not cover the gap; it only sees the game's
   own declarations. `ScriptPathAttribute` is disabled because nothing here lives
   under `res://` and it hard-fails without `GodotProjectDir`.

2. **Never configure through `[Export]` on a type consumers inherit.** Inherited
   exports are not marshalled across an assembly boundary: the game subclass's
   generated `ScriptProperties` has no entry for them, and a scene that sets them
   fails to instantiate with no error printed. Configuration is expressed as
   `protected virtual` members a game overrides. That costs a game a few lines
   instead of one, and it works.

**The general rule this leaves behind: read the generated sources.** Both
findings came from building with `EmitCompilerGeneratedFiles` and looking —
locally, in one build, no Godot install required. Several rounds of CI iteration
beforehand produced three confident hypotheses and all three were wrong. When
Godot behaviour is inexplicable, check what was generated before theorising about
the engine.

## Window Mode — Decision Record

`WindowModeSwitcher` exists because four games switched fullscreen themselves:
two artillery Starters with near-identical copies that remembered and clamped the
windowed bounds, and two games that did not, so leaving fullscreen dropped the
window at whatever size Godot chose. This package owns the transitions, the
remembered windowed mode and bounds, and the clamp into the usable screen
(`WindowPlacement`, Godot-free and tested here). Games own the default, the
persisted preference, the fallback and minimum sizes, and the binding that
toggles it. It is a plain class rather than a `Node`, so the source-generator
and inherited-export traps below do not apply to it.

`FitWindowed` / `WindowPlacement.Fit` were added when the portrait mobile games
(TicTacHoe, TimeMachineClicker), which must also be playable on desktop, opened
their 1080x1920 design as a window taller than a 1080p screen. Fitting keeps the
design's shape, never enlarges it, and keeps a window that already fits (0.3.5:
so a launch argument or test harness keeps its size); games choose when to call it (at startup,
before a saved fullscreen preference is applied).

## One Godot Type Per Script File — B44 Standard

**A Godot type registered as an autoload or attached to a `.tscn` must be the only
Godot type in its file, and the file must be named after it.**

Godot binds exactly one class per script file: the one whose name matches the
file. Every other Godot type sharing that file receives no `ScriptPath` and
becomes unbindable — with no error and no warning, at build time or run time. The
node still gets created and still carries the name you gave it; it is simply the
wrong type. `GetNodeOrNull<T>` then returns null forever, and typical defensive
null-handling turns that into silent degradation rather than a crash.

This failure was demonstrated in a private consumer in 2026: a Godot type was
declared inside another type's script file, so the named node was created as
the wrong runtime type. Every typed lookup returned null and silently disabled
dependent behavior. The example is kept here because it explains why the rule
exists without exposing the consumer's source or repository.

This does **not** overturn B44's multi-type file style — `MA0048` stays off and
sanctioned multi-type files remain fine. Engine-bound types are the exception,
because the engine cannot bind them otherwise.

Verify with the generated `*_ScriptPath.generated.cs` when in doubt. A type that
should be bindable and has no `ScriptPath` is the bug, and that check takes one
build.

**Note what did NOT cause this**, since it was the first and wrong diagnosis:
autoload declaration order. All autoloads are added to `/root` before any `_Ready`
runs, so an autoload can resolve one declared after it. Order only matters when
one autoload calls *methods* on another during `_Ready` and depends on that
other's `_Ready` having completed. Confirmed by testing the real fix with the
declaration order untouched.

## Layout

- `B44.Godot/Smoke/` — the composition smoke harness. `SmokeContract.cs` and
  `SmokeEvaluation.cs` are Godot-free and unit-tested; `B44SmokeRunner.cs` is
  the thin `Node` shell.
- `B44.Godot.Tests/` — xunit.v3, engine-free, on Microsoft.Testing.Platform.
  `global.json` opts `dotnet test` into the platform runner (`test.runner`),
  which xunit.v3 4.x requires on the .NET 10 SDK; filter with
  `dotnet test --filter-class "*Name*"`.
- `.github/workflows/reusable-godot-smoke.yml` — the shared workflow games call.
- `B44.Godot/Validation/B44.Godot.Validation.psm1` — the PowerShell 7 validation
  module, packed as `tools/B44.Godot.Validation.psm1` and never compiled.
  `ValidationModuleTests` runs it through `pwsh` with stand-in processes.

## Tests

```bash
dotnet test
```

Note what this does **not** cover: the `Node` shell and the workflow itself
cannot be exercised without a Godot binary. Their real test is a consuming game
running the workflow in CI, which is why adopting at least one game is part of
finishing this package rather than a follow-up.
