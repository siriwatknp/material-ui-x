---
problem: |
  The Data Grid and the Charts Pro toolbar hardcode `fontSize="small"` on their built-in icons, so no theme can change them.
  Teams that use a density theme see these icons shrink to about 44% of the button height, while the Date and Time Pickers icons keep 50 to 60%.
date: 2026-12-21
---

# Solutions for letting the theme set the size of built-in icons (#24601)

## Problem recap

The Data Grid hardcodes `fontSize="small"` on 68 icon renders across its community, Pro and Premium plans. The Charts Pro toolbar hardcodes it on its zoom in, zoom out and export icons. A further 10 grid icons pass `fontSize="inherit"` and 26 pass no `fontSize`. No theme key reaches any of them.

The solution must meet four requirements:

1. **Consistent with the base slots.** A new `baseIcon` slot works like `baseIconButton`. `slots.baseIcon` replaces the component behind every default icon, and `slotProps.baseIcon` carries props to every icon. A theme sets it through `MuiDataGrid.defaultProps.slotProps.baseIcon` or a Pro chart's `defaultProps`.
2. **Same merge order in the Data Grid and Charts.** From lowest to highest: the built-in default `small`, then `baseIcon`, then the props a site requires, then props the user passes. A user override always wins.
3. **No breaking change in any edge case.** Without `baseIcon`, every icon renders exactly as today. That includes icons in replaced slots, public icons such as `GridAddIcon` used in app code, icons with no `fontSize`, and apps that set `MuiSvgIcon.defaultProps`.
4. **Small blast radius.** Each change must be easy to review and must do nothing until a theme sets `baseIcon`.

Icons that CSS sizes stay out of scope. The grid's `font-size: inherit` rule on `MuiDataGrid-sortIcon` and `MuiDataGrid-filterIcon` beats the `fontSize` prop, so those icons follow their button. The same goes for icons that Material UI's `Button` sizes in a `startIcon`.

## Recommended: spread `slotProps.baseIcon` at each icon site

- **Approach:** Every icon site spreads `slotProps.baseIcon` right after its default size and before the props it requires:

  ```diff
  -<rootProps.slots.loadIcon fontSize="small" color="action" />
  +<rootProps.slots.loadIcon fontSize="small" {...rootProps.slotProps?.baseIcon} color="action" />

  -<rootProps.slots.columnMenuIcon fontSize="inherit" />
  +<rootProps.slots.columnMenuIcon {...rootProps.slotProps?.baseIcon} fontSize="inherit" />

  -<ZoomInIcon fontSize="small" {...slotProps.zoomInIcon} />
  +<ZoomInIcon fontSize="small" {...slotProps.baseIcon} {...slotProps.zoomInIcon} />
  ```

  The order of the props in JSX is the merge order, so it reads the same in both products. A site that needs `inherit` puts it after the spread, so it needs no special case. The internal `createSvgIcon` in each product renders its path through `slots.baseIcon` and merges no props. Swapping `slots.baseIcon` therefore changes the component behind every default icon. The density enhancers from #23799 then set `slotProps.baseIcon.fontSize` to `medium`. A `medium` icon in today's `small` button keeps 55% to 67% of the button height across the high, default and low scales, with no button change.

- **Key parts / tools:**
  - About 107 one-line edits in about 50 files: 68 `small`, 26 unset and 10 `inherit` sites in the Data Grid, and 3 sites in `ChartsToolbarPro.tsx`.
  - `baseIcon` in `GridBaseSlots` and `GridSlotProps`. The prop type reuses `GridBaseIconProps` and `BaseIconPropsOverrides`, which already exist. `material/index.tsx` gets `baseIcon` in `baseSlots`.
  - The same `baseIcon` entry in `ChartsBaseSlots` and `ChartsSlotProps`.
  - `createSvgIcon` in `packages/x-data-grid/src/material/icons/createSvgIcon.tsx` and in `@mui/x-charts/internals` renders through `slots.baseIcon`. It keeps `ref` forwarding, `React.memo`, `muiName`, the display name and the `data-testid`. It reads `GridRootPropsContext` with `useContext`, so an icon rendered outside a grid falls back to `SvgIcon`.
  - A few helpers get `slotProps` passed in. For example, `getIcon` in `GridColumnSortButton.tsx` receives only `slots` today.
  - One `addDefaultProps` call in each density enhancer, plus proptypes, API docs and the slots docs pages.

- **Trade-off:** This is the only option we found with no breaking edge case. With `baseIcon` unset, `{...undefined}` adds nothing, so every icon renders as today. With it set, the site's required props and the user's props still win. The cost is that the merge order is a convention repeated at about 107 sites, not logic in one place:
  - A new icon site can forget the spread, or put it in the wrong place, and nothing fails. The fix is a test that renders the grid and Charts Pro with `slotProps.baseIcon={{ 'data-base-icon': '' }}`, opens the menus and panels, and checks that every `svg` carries the attribute.
  - The 4 sites that pass their own `className` (the filter, sort, resize and boolean cell icons) would drop `baseIcon.className`. Each of them joins the two with `clsx`.
  - The diff touches about 50 files, so it conflicts with other open PRs in those files, although each edit is trivial.
  - Replaced icon slots also receive `baseIcon` props once a theme sets them. This matches how `slotProps.baseIconButton` reaches a custom button. A custom component that isn't built on Material UI could pass props like `sx` to the DOM, but only if the user puts them in `baseIcon`.
  - Charts has no shared theme key, so a theme repeats `baseIcon` once per Pro chart type (`MuiLineChartPro`, `MuiBarChartPro`, `MuiPieChartPro`, `MuiRadarChartPro` and `MuiScatterChartPro`).
  - The docs must say that `baseIcon.fontSize` doesn't reach icons that CSS sizes, or users will report that it doesn't work on the sort icon.

- **Prototype:** not prototyped. The options differ in how they merge props, not in what they render, so the edge cases were checked against the code.

## Dropped: enhancer-only overrides

- **Approach:** Leave every icon site alone. The density enhancers add `styleOverrides` with nested selectors that size each button and its `svg`.
- **Why dropped:** The selectors break whenever a component's markup changes, and themes without the enhancers still have no way to change icon sizes.

## Dropped: Material UI theme defaults

- **Approach:** Sites drop `small`, and the material layer reads `MuiIconButton.defaultProps.size` and `MuiSvgIcon.defaultProps.fontSize`, the way `BaseSelect` already reads `MuiTextField.defaultProps.size`.
- **Why dropped:** Those keys are app-wide. An app that already sets them sees grid and chart icons change size after a minor upgrade, which breaks requirement 3.

## Dropped: a dedicated `iconButtonSize` option

- **Approach:** A new product-owned option with a default of `small` that every site reads from root props.
- **Why dropped:** It adds public API outside the slot system, which breaks requirement 1, and it touches every site anyway.

## Dropped: merge rules inside `createSvgIcon`

- **Approach:** Leave the sites alone. The `createSvgIcon` wrapper merges `slotProps.baseIcon` and applies its `fontSize` only when the site passed `small` or nothing, keeping `inherit`.
- **Why dropped:** The wrapper receives one flat props object, so it can't tell the site's default `small` from an explicit `small` the user passed through `slotProps.zoomInIcon`, for example. The theme would then beat the user, which breaks requirement 2.

## Dropped: default `small` inside `createSvgIcon`

- **Approach:** The wrapper defaults `fontSize` to `small`, below the theme, and the sites drop their `fontSize="small"`.
- **Why dropped:** The default sits in a component that only the default icons use, so four existing cases change even without `baseIcon`:
  - A replaced slot such as an `@mui/icons-material` icon stops receiving `small` and grows from 20px to 24px.
  - The 26 icons with no `fontSize`, such as the density and pivot menu icons, shrink from 24px to 20px.
  - Public icons such as `<GridAddIcon />` in a `renderCell` shrink the same way.
  - `MuiSvgIcon.defaultProps.fontSize` stops reaching the grid.

  All four break requirement 3.

## Dropped: a default table per slot

- **Approach:** Where each product merges its slots (`computeSlots` in `useDataGridProps.ts` and the `useMemo` in `ChartsSlotsContext.tsx`), every icon slot is wrapped with its default from a table, for example `loadIcon: { fontSize: 'small' }`. Sites drop `fontSize="small"`.
- **Why dropped:** It avoids the four breaks above but adds its own edge cases:
  - `columnSelectorIcon`, `exportIcon` and `openFilterButtonIcon` are `small` in the new toolbar and unset in the old one, so no single slot default fits both.
  - The old toolbar's filter icon sits in a `Badge` and would likely shrink.
  - Wrapping the user's own slot components changes their identity and needs `ref`, `muiName` and memoization handled.
  - It needs the most new code: a table of about 70 entries, a wrapper and two merge points.

## Dropped: a `defaultFontSize` site prop

- **Approach:** Sites pass `defaultFontSize="small"` instead of `fontSize`. The wrapper resolves `fontSize ?? baseIcon.fontSize ?? defaultFontSize`, which separates the site's default from an override.
- **Why dropped:** Sites pass the prop to whatever fills the slot. A replaced slot doesn't know `defaultFontSize`, so React warns about an unknown DOM prop. The icon also stops receiving `fontSize="small"` and grows from 20px to 24px, which breaks requirement 3. Translating the prop before it reaches the slot brings back either the per-site spread or the per-slot wrapper.
