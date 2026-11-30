A small script that swaps your whole desktop theme by copying pre-made color files into each app's config folder, then setting the wallpaper and reloading the apps that need it.
It does not generate, calculate or validate colors. Every theme is a folder you made by hand. The script only copies and reloads.

---

## What it does in one sentence

Given a theme name, it copies each file from `themes/NAME/` to the place its app expects (as `colors.<extension>`), points the wallpaper symlink at that theme's wallpaper, and reloads the running apps.

---

## Folder layout

```
~/.config/ricing/
  themes/
    blue-copper/
      wallpaper.jpg
      gtk3.css
      gtk4.css
      hypr.lua
      waybar.css
      wofi.css
      swaync.css
      walker.toml
      snappy.ini
    red-coral/
      ...
  current/
    wallpaper -> themes/blue-copper/wallpaper.jpg   (symlink)
    theme     -> themes/blue-copper                 (symlink)
  current-name                                       (text file: "blue-copper")
```

The list of theme folders is the registry. There is no separate config file or theme database.

---

## The mapping table

The only setting in the script is one table that maps a source file name to its destination:

|Source file|Destination|
|---|---|
|`gtk3.css`|`~/.themes/Colloid-Dark/gtk-3.0/colors.css`|
|`gtk4.css`|`~/.themes/Colloid-Dark/gtk-4.0/colors.css`|
|`hypr.lua`|`~/.config/ricing/hypr/colors.lua`|
|`waybar.css`|`~/.config/ricing/waybar/colors.css`|
|`wofi.css`|`~/.config/ricing/wofi/colors.css`|
|`swaync.css`|`~/.config/ricing/swaync/colors.css`|
|`walker.toml`|`~/.config/ricing/walker/colors.toml`|
|`snappy.ini`|`~/.config/ricing/snappy-switcher/themes/colors.ini`|

To support a new app, add one row and put a matching file in each theme folder.

---

## Commands

### `theme-switch list`

Prints one line per theme folder found in `themes/`, together with the path to its wallpaper. Walker uses this output to show the wallpaper images.

### `theme-switch apply NAME`

Applies the theme called `NAME`. The steps are below.

---

## What `apply` does, step by step

1. **Validates the theme.** The folder must exist and must contain a wallpaper. If either is missing, it stops before touching anything.
2. **Copies the color files.** For each row in the mapping table:
    - if the theme has the file, it is copied to a temporary file next to the destination and then moved over it, so an app never reads a half-written file;
    - if the theme lacks the file, that app is skipped and a warning is printed. A partial theme still applies.
3. **Updates the symlinks.** `current/wallpaper` and `current/theme` are repointed at the selected theme. Hyprlock, awww and SDDM read the stable `current/` path, so they never need to know the theme name.
4. **Reloads apps.** For example:
    - `awww img` with the new wallpaper and a transition
    - `pkill -SIGUSR2 waybar`
    - `swaync-client --reload-css`
    - `hyprctl reload`
    - the GTK theme toggle through `gsettings` (set to empty, then back to `Colloid-Dark`)
5. **Records the result.** The theme name is written to `current-name`.

---

## Capabilities

- Switches every configured app to a saved theme in one action.
- Sets the wallpaper for awww and hyprlock through a stable symlink.
- Tolerates partial themes (missing files are skipped with a warning).
- Writes files atomically.
- Lets you undo by applying the previous theme. Old themes are still folders, so nothing is lost.
- Works from a terminal or from Walker.
- Needs no dependencies beyond a shell and the tools it reloads.

## What it does not do

- It does not extract or generate colors from a wallpaper.
- It does not check contrast or validate hex values. You can run `check-palette.py` on a theme's `gtk3.css` yourself.
- It does not edit your app configs. Each app must already be set up to read its `colors.<extension>` file.
- It does not install or convert the Colloid GTK theme. `colloid-variabilize.py` must be run once on the theme folder beforehand.
- It does not make a new theme for you. A new wallpaper needs a new folder that you fill in by hand first.

---

## Adding a new theme

1. Copy an existing theme folder and rename it.
2. Replace `wallpaper.jpg` with the new wallpaper.
3. Edit each color file by hand for the new wallpaper.
4. Run `theme-switch apply NAME` and look at the result.

---

## Walker integration

Walker runs `theme-switch list` to build the menu, shows each theme's wallpaper as its image, and runs `theme-switch apply NAME` when you click one. Image previews depend on your Walker version and on whether you use elephant. Check the docs for your version before wiring this up. If dmenu mode does not support images, use a custom Walker menu with one entry per theme.

---

## Known limits and caveats

- **SDDM** runs as its own user and usually cannot read your home directory. Its wallpaper has to be copied to a world-readable location and needs sudo. Keep that as a separate, optional step, or allow only that copy through a sudoers rule. Do not run the whole script as root.
- **Hyprlock** reads its config when it starts, so the symlinked wallpaper path works without a reload.
- **GTK apps** that are already open may need the `gsettings` toggle or a restart to pick up new colors.
- **Some apps** only read their colors at launch and need a restart. Those apps are outside what a simple copy-and-reload script can fix.