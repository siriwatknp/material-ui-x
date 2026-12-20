---
problem: |
  The Data Grid and the Charts Pro toolbar hardcode `size="small"` on their built-in icon buttons and `fontSize="small"` on their icons, so no theme can change them.
  Teams that use a density theme see these icons shrink to about 44% of the button height, while the Date and Time Pickers icons keep 50 to 60%.
date: 2026-12-20
---

# Solutions for letting the theme set the size of built-in icon buttons (#24601)

## Problem recap

The Data Grid hardcodes `size="small"` 66 times and `fontSize="small"` 81 times across its community, Pro and Premium components. The Charts Pro toolbar hardcodes both on its zoom and export buttons.
A few Data Grid buttons (sort, column menu, actions cell) already accept `MuiDataGrid.defaultProps.slotProps.baseIconButton.size`, because they merge the slot props after the hardcoded size. No icon accepts a theme size, and the Charts `ToolbarButton` merges its slot props before the hardcoded size, so the hardcoded value always wins there.
A good solution lets the density enhancers from #23799 keep each icon in proportion to its button. Themes without the enhancers must render exactly as before, and the Data Grid base slots must stay free of Material UI assumptions.

## Enhancer-only overrides (no component change)

- **Approach:** Every call site stays as it is. The Data Grid and Charts Pro density enhancers write the fix into the theme. For the Data Grid buttons that already accept slot props, they set `MuiDataGrid.defaultProps.slotProps.baseIconButton.size` to `medium`. For every other button and for every icon, they add `styleOverrides` with nested selectors that size the button box and its `svg`. Each selector targets a part's class, for example `gridClasses.menuIcon`, `gridClasses.actionsCell`, or the `MuiChartsToolbar` button.
- **Key parts / tools:** `addDefaultProps` and `addStyleOverride` from `@mui/x-internals/densityTheme`, which `packages/x-data-grid/src/density/enhanceDensity.ts` and `packages/x-charts-pro/src/density/enhanceDensity.ts` already use. No new dependency and no public API change.
- **Trade-off:** It ships inside #23799 and leaves the components untouched, so default rendering can't change. The cost is a long list of nested selectors in the enhancers, and each one breaks when the markup of its component changes. Themes without the enhancers keep only the workaround the issue describes. The icon size comes from CSS applied over the component's output, not from the component.
- **Prototype:** _pending_

## Defer to Material UI theme defaults

- **Approach:** The call sites stop passing `size="small"` and `fontSize="small"`. `BaseIconButton` in `packages/x-data-grid/src/material/index.tsx` resolves the size as `props.size ?? theme.components.MuiIconButton.defaultProps.size ?? 'small'`. Icons resolve the same way from `MuiSvgIcon.defaultProps.fontSize`. The Charts material slot and `ToolbarButton` get the same fallback. `BaseSelect` already reads `MuiTextField.defaultProps.size` this way. Material UI's own `unstable_enhanceDensity` then sets these defaults, so the MUI X enhancers add nothing for icon sizes.
- **Key parts / tools:** The Data Grid and Charts material layers, about 150 call sites across the Data Grid and the Charts Pro toolbar, and the order in which `ToolbarButton` merges props. No new dependency and no new public option.
- **Trade-off:** The size follows the same setting as every other Material UI button in the app, and users learn no MUI X API. The setting is app-wide, though. An app that already sets `MuiIconButton` defaults to `medium` gets larger grid and chart buttons after a minor upgrade. An app that sets `MuiSvgIcon` defaults resizes every icon it renders. Slot sets not built on Material UI stop receiving `size="small"` and receive no size at all.
- **Prototype:** _pending_

## Dedicated MUI X size option (new API)

- **Approach:** Each product gets its own size option, for example `iconButtonSize` on the Data Grid (set through `MuiDataGrid.defaultProps` or as a prop) and an equivalent on the Charts toolbar. Every call site reads the option from the root props and passes it to both the button `size` and the icon `fontSize`. The default is `small`, so rendering stays the same. The MUI X density enhancers set it to `medium`.
- **Key parts / tools:** A new root prop in the Data Grid community, Pro and Premium prop types, a new Charts toolbar option, about 150 call sites that read them, and the order in which `ToolbarButton` merges props. Proptypes, API docs and docs pages need updates. No new dependency.
- **Trade-off:** The Data Grid core keeps passing a concrete size to every base slot, so slot sets not built on Material UI keep working. An app's own `MuiIconButton` defaults can't change the grid. The price is new public API to document and keep, a change at every call site, and one more setting to learn next to Material UI's own defaults.
- **Prototype:** _pending_
