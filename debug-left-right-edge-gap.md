# [OPEN] left-right-edge-gap

## Bug Summary
- Symptom: Clicking the basic left/right edge alignment still makes vertically stacked nodes appear not vertically preserved, and a 30px gap or equivalent vertical reflow is visible after alignment.
- Expected: Basic `left` and `right` alignment should only change the X axis and must preserve each node's original Y position.

## Hypotheses
1. The basic `left/right` action is not actually using the basic alignment branch at runtime.
2. Preview calculation and apply calculation are using different branches for `left/right`.
3. The runtime bundle `js/main.js` still contains stale left/right reflow logic.
4. Another fallback switch path still reorders nodes vertically for `left/right`.

## Evidence Plan
- Inspect the current runtime and source branches for `left/right`.
- Add minimal instrumentation to identify which branch executes for preview and apply.
- Reproduce once and compare the logged branch names and target positions.

## Evidence Analysis
- Hypothesis 1: REJECTED. Runtime logs show the basic `left/right` branch is executed.
  - Evidence: `.dbg/trae-debug-log-left-right-edge-gap.ndjson` contains `build basic left/right alignment map` for both `left` and `right`.
- Hypothesis 2: REJECTED. Preview and apply are both using the same basic branch.
  - Evidence: the same log file contains both `preview uses basic alignment map` and `apply uses basic alignment map`.
- Hypothesis 3: REJECTED. The runtime bundle is not using the stale reflow logic for this reproduction.
  - Evidence: logged `targetY` values are identical to `sourceY` for every reproduced node.
- Hypothesis 4: REJECTED for this reproduction. No fallback reflow branch executed after the basic branch.
  - Evidence: `apply uses basic alignment map` shows the final applied map already contains preserved Y coordinates.

## Root Cause
- For this reproduction, the basic `left/right` action is behaving exactly as implemented: it aligns horizontal edges only and preserves the original vertical positions.
- The visible vertical gaps are the nodes' existing Y differences, not a new 30px gap inserted by the basic left/right action.

## Current Conclusion
- There is no runtime evidence that basic `left/right` is still introducing a 30px vertical gap.
- If the expected behavior is "after left/right, vertically stacked nodes should also be re-arranged into a neat column", that would be a different product rule and would overlap again with grouped row alignment behavior.

## Status
- Current step: waiting for user confirmation on the intended behavior of basic left/right
