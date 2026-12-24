# PR #4652 — Independent Gauge Marker Values (Bitfocus Companion)

Bitfocus Companion is an open-source control surface platform that turns hardware
and software controllers into configurable control interfaces.

**Repository:** [bitfocus/companion](https://github.com/bitfocus/companion)  
**Pull Request:** [#4652](https://github.com/bitfocus/companion/pull/4652)  
**Issue:** [#4649](https://github.com/bitfocus/companion/issues/4649)  
**Status:** Merged (December 24, 2026)  
**Role:** Contributor (Author)

## Overview

This contribution added support for positioning a gauge marker independently
from the gauge fill value. The marker can now follow a separate expression or
numeric value, while preserving the existing behavior when no marker value is
configured.

## Problem

Gauge markers previously followed the gauge's main value. This made it difficult
to represent two values in the same gauge, such as a live signal level with a
peak-level marker or a signal level with an independently controlled fader
position.

Legacy gauge elements also needed to remain compatible. Existing designs without
a marker value had to continue resolving the marker from the gauge value.

## What I Implemented

- Added an expression-capable `markerValue` field to gauge properties and saved
  element models.
- Added nullable marker-value defaults so existing gauges continue in
  "follow the gauge value" mode.
- Wired marker values through gauge conversion, layered presets, rendering, and
  LED baking.
- Updated marker placement to use the configured gauge range and origin.
- Added independent marker handling for symmetric gauges.
- Updated the gauge styling documentation with the new **Value** setting.
- Added unit coverage and image snapshots for legacy, explicit, invalid, and
  independent marker values.

## Technical Details

- **Core focus:** Independent gauge marker data flow and normalized position
  calculation.
- **Key implementation areas:**
  - Gauge element defaults and saved-model schemas
  - Graphics conversion and preset conversion
  - Shared gauge color-model calculation
  - Pixel rendering and LED baking
  - Gauge styling documentation
- **Key files changed:**
  - `companion/lib/Controls/ControlTypes/Button/LayerDefaults.ts`
  - `companion/lib/Graphics/ConvertGraphicsElements.ts`
  - `companion/lib/Instance/Connection/Thread/PresetsLayered.ts`
  - `shared-lib/lib/Model/StyleLayersModel.ts`
  - `shared-lib/lib/Graphics/ElementPropertiesSchemas.ts`
  - `shared-lib/lib/Graphics/GaugeColorModel.ts`
  - `shared-lib/lib/Graphics/LayeredRenderer.ts`
  - `docs/user-guide/3_config/program/buttons/creating/button-styling/gauge.md`
- **Validation:** Added conversion tests, gauge color-model tests, layered
  renderer tests, preset tests, and before/after visual snapshots for independent
  marker values.
- **Systems affected:** Gauge configuration, saved button definitions, preset
  conversion, graphics rendering, LED output, and user documentation.

## Impact

Users can now draw a gauge marker at a value separate from the gauge fill. This
supports practical meter designs such as peak indicators and independent control
markers without changing the existing fill behavior or legacy gauge models.

The change also centralizes marker position calculation in the shared gauge
model, keeping pixel rendering and LED output consistent for range, origin,
symmetric, and invalid-value behavior.

## Before vs After

| Before | After | Value |
|---|---|---|
| Marker was tied to the gauge fill value | Marker can use a separate value or expression | Represents two related measurements at once |
| Existing gauges had no explicit marker fallback | Empty or missing marker values follow the gauge value | Preserves backward compatibility |
| Marker position logic differed across rendering paths | Shared gauge model resolves marker positions | Produces consistent output |
| Gauge styling documentation omitted separate marker values | Documentation explains the marker **Value** field | Makes the feature discoverable |

## Skills Demonstrated

- TypeScript and shared-model development
- Expression-backed configuration design
- Backward-compatible data-model evolution
- Graphics and LED rendering logic
- Unit and visual snapshot regression testing
- Open-source feature implementation and maintainer collaboration

## Contribution Outcome

- Implemented feature request [bitfocus/companion#4649](https://github.com/bitfocus/companion/issues/4649).
- Closed the issue through [bitfocus/companion#4652](https://github.com/bitfocus/companion/pull/4652).
- Merged into `main` after maintainer review.

## Why This Matters

Gauge markers are most useful when they can represent a second, independent
measurement. Adding that capability at the shared model and rendering layers
provides a reliable feature for users while ensuring older gauge configurations
continue to work unchanged.