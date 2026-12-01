# TC4R integration

## Dependency and source of truth

The local development setup uses a composite build of the official upstream sibling repository through `includeBuild('../thaumcraft-4-reforged')` in `settings.gradle`. Current TH:R `main` is pinned to source commit [`a99e5083fafe27133e987bbdfa98d81b360ccb55`](https://github.com/notlikethiss/thaumcraft-4-reforged/commit/a99e5083fafe27133e987bbdfa98d81b360ccb55), which contains the additive hooks merged in [PR #75](https://github.com/notlikethiss/thaumcraft-4-reforged/pull/75). CI checks out and verifies this exact SHA; keep the sibling checkout on it when building locally. This is an upstream source snapshot, not yet a matching published TC4R binary. The public `26.3` tag at `99499a8ef6cf9af0efa6a93a058ea56a42a0e7b2` remains the host baseline for already-published TH:R 0.1.0 jars and lacks the APIs needed by current `main`.

For old Thaumcraft item and block metadata, use TC4R's `tools/data/id_map.json` rather than semantic guesses.

## Choosing the integration point

1. Search for an existing compat capability and its TC4R implementation in `compat/tc/TcReforgedPort`.
2. If the call is a plain public TC4R API (allowlisted in `tools/check_seams.py`), call TC4R directly from gameplay code.
3. Keep TC4R-specific lookups, effects, blocks, internal objects and mixins in `compat/tc/`.
4. A direct import in gameplay code is allowed only if the type is intentionally exposed in `THAUMCRAFT_API` in `tools/check_seams.py`. Before adding an exception, explain why it is public add-on API and why an adapter is unsuitable.
5. TC4R is a required dependency. Use the pinned public add-on APIs directly when they are part of the supported source revision; retain capability checks and safe no-ops only for genuinely optional extensions such as machine-beam FX and the Creature Infusion page type.

## TH golem compatibility

- The pinned upstream API exposes `GolemStats`, `GolemBase.golemStats()` and `GolemBase.getGolemTexture()`. `EntityGolemTH` maps its own `GolemMaterialTH` values into the native stats record, including health, armor, speed, fire resistance, upgrade slots, carry capacity, regeneration, strength and water-heavy behavior.
- TC4R's base golem and renderer consume those overridable accessors for attributes, movement, regeneration, upgrade slots and texture. Stock golems retain their default `GolemType` values; the TH-specific `GolemMaterialStatsMixin` and `GolemRendererTHMixin` are no longer needed and are removed.

## Optional host extensions

- `NodeTransducerBlockEntity.stopForVortexConversion()` is now a native upstream API. TH calls it directly before replacing an energized node with a Vortex, so the automatic multi-transducer conversion path is enabled without reflection.
- The pinned upstream source still does not expose `FxProxy.machineBeam(...)`; the optional adapter remains a no-op when that method is absent.
- Creature and self-infusion recipe pages use the stock `ResearchPage.Image` type as a marker and are rendered client-side by TH. The optional `ResearchPage.creatureInfusion(String)` extension is not required or used by active TH research definitions.
- `ResearchItem.requireInfusionResearch()` is not needed at runtime: TH reproduces its behavior in the adapter by adding the hidden `INFUSION` parent for research items with infusion pages.
- `Wands.isWand(ItemStack)` now recognizes any `WandItem` subclass in upstream TC4R. The disposable TH wand therefore needs no recognition mixin; `WandsRechargeMixin` remains only for its no-recharge behavior.

## Host API details worth preserving

- **Focus upgrade IDs:** TC4R's `FocusUpgradeType` stores upgrades in an ID-indexed static table. Registering a second upgrade at an occupied ID logs an error and ignores the new registration. Check the host's existing IDs before assigning any TH/custom ID; otherwise an upgrade can silently be unavailable to gameplay despite the log entry.
- **Focus upgrade localization:** the host API constructs keys as `focus.upgrade.<name>.name` and `focus.upgrade.<name>.text`. Match these exact keys when defining translations; do not infer a different suffix convention from unrelated language entries.

These details are tied to the host API implementation. Recheck the pinned TC4R source if that implementation changes.

## Mixins and hooks

Until the host provides a required native hook, TH may implement it through a mixin in `compat/tc/` and the existing TC4R compatibility implementation.

- Pin and verify the supported TC4R version range.
- Validate target class, method descriptor, injection point, side and lifecycle against the pinned source.
- Keep mixin configuration and access transformers synchronized with the implementation.
- Avoid changing host behavior when TH is absent.
- When TC4R gains the equivalent native hook, replace the mixin with the native API while keeping TH gameplay interfaces stable where possible.

## Working with upstream TC4R

- Prefer additive-only API changes; preserve behavior when TH is absent.
- Document new add-on-facing API in upstream `docs/ADDON_API.md`.
- Build against the exact upstream source commit `a99e5083fafe27133e987bbdfa98d81b360ccb55` in the local composite checkout and confirm CI pins the same SHA.
- Changes to `notlikethiss/thaumcraft-4-reforged` upstream require explicit user direction.

## Current add-on hooks and public API

- Verified against official upstream source `notlikethiss/thaumcraft-4-reforged` commit `a99e5083fafe27133e987bbdfa98d81b360ccb55` (after PR #75); the published `26.3` tag remains the older TH:R 0.1.0 release baseline.
- Native add-on hooks now used by TH:R: `Wands.isWand(ItemStack)`, `GolemBase.golemStats()`, `GolemBase.getGolemTexture()` and `NodeTransducerBlockEntity.stopForVortexConversion()`. `GolemStats` is included in the `THAUMCRAFT_API` seam allowlist.
- Public scan API used by Scholar lens: `ScanManager` and `ScanKind`. The TH `LensScanPayload` independently revalidates goggles/lens, range and target on the server; no TC4R client networking is imported.
- Public rendering helpers allowed for legacy machine renderers: `FacingQuads`, `ModelBoxGeometry`, `TcRenderTypes`, `EntityQuadSink`, `VertexQuadSink`, `WorldRendering` and `WardedRendering`. These are used only from `client/` and cover the original scanner, crystal, brain/jar and halo geometry without a second rendering convention.
- `WandsRechargeMixin` and `VisStorageRechargeMixin` reject positive recharge and return no room for TH disposable wands. They do not change base wand behavior or require TC4R edits.
- Client-only mixins live in `client/` and have separate `thaumichorizons-client.mixins.json` / `thaumichorizons-tc-client.mixins.json` packages; common mixins remain isolated in their own configs to avoid Mixin package ownership errors.

## Validation

Run `python3 -I tools/check_seams.py` and the relevant Gradle tests/build. Add JUnit coverage for fallback contracts or deterministic adapters where practical. Exercise the actual client/server path when registries, effects, menus, rendering or networking are involved.

When reporting the change, include the TC4R revision, public API allowlist changes, mixin/API changes, fallback behavior and unverified runtime scenarios.
