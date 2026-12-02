<div align="center">

# PluginBoard

**A redesigned plugin settings page for Equicord**

<img width="1920" height="1080" alt="before" src="https://github.com/user-attachments/assets/602c0027-8e26-4605-af8a-593887ed91a8" />

</div>

---

PluginBoard redesigns the plugin settings page with a compact toolbar, a grid of filters, and full-width plugin tiles. Each tile has a favorite star, settings, website and source code buttons, and an enable switch. It also adds a collapsible Required Plugins section and a filter reset button.

## Features

- **Compact toolbar:** search, enabled/total counters, and *Disable All Plugins* in a single row.
- **Filter grid:** every filter has the same size, including *Show New*, *Show UserPlugins*, *Show API Plugins*, tags, and UI elements.
- **Full-width plugin tiles:** badge, name, description, and enable switch in one card, using all the available width.
- **Quick actions on every tile:** favorite star, settings (or info), website, and source code.
- **Tag filter:** a dropdown of selectable tags that shows how many are active.
- **Required Plugins:** a collapsible section that opens by itself while you search.
- **Reset filters:** clears the search, the active filter, and the selected tags in one click.
- **Restart banner:** appears only when a restart is needed.

## Installation

1. Back up the files listed below.
2. Extract the archive into the root of your Equicord source (the folder that contains `src`) and overwrite the existing files.
3. Rebuild Equicord as you normally do.

## Files changed

```
src/components/settings/
├── AddonCard.tsx
├── AddonCard.css
└── tabs/plugins/
    ├── index.tsx
    ├── PluginCard.tsx
    ├── PluginStatCards.tsx
    ├── PluginsLayout.css      (new)
    ├── UIElements.tsx
    └── UIElements.css
```

`AddonCard` is shared with the themes page. The new tile layout is an opt-in variant, so theme cards look the same as before.

## Notes

- PluginBoard replaces core Equicord files, so updates to those files in Equicord can conflict with it. Keep your backup and re-apply after updating.
- Some new labels (*UI elements*, *User*, *Reset filters*, *Filter by Tags*) are in English and are not translated yet.
- The page width can be changed with `MAX_PAGE_WIDTH` in `index.tsx`.

## License

Based on code from Vencord and Equicord, licensed under [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html).
