---
"@jarllyng/nostromo": patch
---

Raise the minimum versions of the runtime dependencies to the releases the
library is now tested against: `recharts` 3.11.3, `react-resizable-panels`
4.27.2, `tailwind-merge` 3.7.3, and the Radix packages to their current patch
releases (for example `@radix-ui/react-dialog` 1.3.4 and
`@radix-ui/react-select` 2.4.4).

Every range is a caret range, so a fresh install may already resolve to these
releases. The floors now guarantee them, and the unit, smoke and browser suites
ran against exactly these versions.

The charts get recharts 3.11, which adds themes and patterns, a `data` prop on
`Bar`, and a long list of fixes, among them tooltips that stay visible after a
touch tap and arrow keys with Alt, Ctrl or Meta left to the browser. Recharts
itself grew in this release, so `Charts` is about 13 kB larger in a bundle,
minified and brotlied.

For `Resizable`, panels can snap to sizes you choose, with `snapSizes` on a
panel and `snapBehavior` on the group, and a separator behind an open popover
can no longer be dragged. Panel sizes are now written as fractional `flex-grow`
values, about 0.4 where it used to be 40, which matters only if you read or
override that style yourself. `Resizable` is also somewhat larger in a bundle.

From the Radix releases: tapping the overlay of a modal `Dialog` reliably closes
it on iOS Safari, `Dialog.Title` and `Dialog.Description` keep their ARIA
references when you give them an `id`, collision-flipped submenus of a
`DropdownMenu` no longer close before a click lands in React 19, and nested
`ContextMenu` triggers no longer all open on one long press.
