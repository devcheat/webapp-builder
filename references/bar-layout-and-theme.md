# Bar Layout and Theme Reference

Load this file when implementing or debugging the three-zone top bar, bottom bar overflow rules, or theme tokens.

## Three-Zone Bar Structure

- Wrap both the top bar and bottom bar in a flex or grid container with three invisible sections: `left`, `center` (middle), and `right`.
- Keep section borders/backgrounds transparent unless needed for alignment separation, and align content names and controls to their respective zones.

## Top Bar Horizontal-Scroll Behavior

- Keep the top bar sticky at `top: 0` so vertical scrolling stays anchored while horizontal scrolling on wide content does not shift or clip the bar unexpectedly.
- Avoid placing `overflow-x: hidden` on an ancestor of a `position: sticky` element if sticky tracking across viewports is required.

## Bottom Bar Overflow Behavior

- By default, anchor the bottom bar at the bottom when page content does not overflow the viewport.
- Make the bottom bar scrollable when needed at the end of the flow, and hide it when content overflows.

## Theme Token Contract

- Define all light tokens on `:root` and dark overrides under `[data-theme="dark"]` with exact hex and `rgba` values.
