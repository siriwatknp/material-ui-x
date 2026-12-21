---
problem: |
  The Data Grid and the Charts Pro toolbar hardcode `fontSize="small"` on their built-in icons, so no theme can change them.
  Teams that use a density theme see these icons shrink to about 44% of the button height, while the Date and Time Pickers icons keep 50 to 60%.
date: 2026-12-21
---

# Solutions for letting the theme set the size of built-in icon buttons (#24601)

## Problem recap

The Data Grid renders a built-in icon in about 115 places across its community, Pro and Premium components. 81 of them hardcode `fontSize="small"`, 10 hardcode `fontSize="inherit"`, and the rest pass no `fontSize`. The Charts Pro toolbar hardcodes `fontSize="small"` on its zoom in, zoom out and export icons.
No theme key reaches these icons today. A good solution lets a theme, and the density enhancers from #23799, set icon props for every built-in icon in one place. Themes that don't set the key must render exactly as before.

An earlier version of this brief compared enhancer-only overrides, Material UI theme defaults, and a dedicated `iconButtonSize` option. The team rejected all three in favor of the solution below.

## Theme slot props for every built-in icon (`slotProps.baseIcon`)

- **Approach:** Add a `baseIcon` key to the Data Grid and Charts `slotProps`. A theme sets it once:

  ```js
  createTheme({
    components: {
      MuiDataGrid: { defaultProps: { slotProps: { baseIcon: { fontSize: 'medium' } } } },
      MuiLineChartPro: { defaultProps: { slotProps: { baseIcon: { fontSize: 'medium' } } } },
    },
  });
  ```

  Every built-in icon merges `baseIcon` between its default and the props the site requires. The 81 sites that hardcode `small` become `<Icon fontSize="small" {...rootProps.slotProps?.baseIcon} />`, so the theme value wins. The 10 `inherit` sites become `<Icon {...rootProps.slotProps?.baseIcon} fontSize="inherit" />`, so those icons keep following the font size of their button. The sites with no `fontSize` also spread `baseIcon`, so props such as `color` and `sx` reach every icon. In Charts Pro, the toolbar merges `slotProps.baseIcon` before the per-icon keys, for example `<ZoomInIcon fontSize="small" {...slotProps.baseIcon} {...slotProps.zoomInIcon} />`, so `zoomInIcon` still wins. The export icon gets the same merge.
  The density enhancers then set `slotProps.baseIcon.fontSize` to `medium` on `MuiDataGrid` and on each Pro chart key. A `medium` icon inside today's `small` button keeps 55% to 67% of the button height across the high, default and low scales (16px in 28px at the default scale), so buttons need no change.
- **Key parts / tools:**
  - `GridSlotProps` in `packages/x-data-grid/src/models/gridSlotsComponentsProps.ts` gets `baseIcon: GridBaseIconProps`. The type and its `BaseIconPropsOverrides` module augmentation already exist and need no new name.
  - `ChartsSlotProps` in `packages/x-charts/src/internals/material/index.ts` gets a matching `baseIcon` entry.
  - About 115 Data Grid icon sites and the 3 Charts Pro toolbar icons change their props merge.
  - The `enhanceDensity` functions in `packages/x-data-grid/src/density/` and `packages/x-charts-pro/src/density/` add one `addDefaultProps` call each.
  - Proptypes, API docs, and the slots docs pages need updates. No new dependency.
- **Trade-off:** One key, named like the existing base slots, reaches every icon, and the default rendering can't change because the hardcoded `small` stays as the fallback. The cost is a change at about 115 call sites, each of which must pick the right merge order. A site that gets the order wrong either ignores the theme or breaks an `inherit` icon, so the change needs a test that sets `baseIcon` and checks each kind of site. Charts has no shared theme key, so a theme repeats `baseIcon` once per Pro chart type. For icons with no `fontSize`, the parent's CSS (for example the Material UI `Button` `startIcon` rule) can still override `baseIcon.fontSize`.
- **Prototype:** not prototyped: single solution, nothing to compare.

## Open decisions

1. Buttons stay out of scope. `slotProps.baseIconButton.size` keeps reaching only the sites that merge it after `size="small"` today.
2. The Charts `ToolbarButton` keeps letting the hardcoded `size` win over `slotProps.baseIconButton`, because this solution doesn't change button sizes.
