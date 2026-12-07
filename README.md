# Better Equalizer

A plugin for [BetterSoundCloud](https://github.com/AlirezaKJ/BetterSoundCloud): the built-in
six-band Equaliser, plus four presets of your own, each with a name and a curve.

> Main goal: this plugin gives you different customizable presets, allowing you to switch between custom presets, instead of having to reconfigure them. 

## Quickstart

1. In BetterSoundCloud, open **Settings → Plugins** and click **Open plugins folder**.
2. Copy the `better-equalizer` folder from this project into the folder that opens.
3. Leave the Plugins section and open it again, so the new plugin appears.
4. Turn the built-in **Equaliser off**. If both are on, both shape the sound.
5. Turn **Better Equalizer on** and confirm.
6. Under **Preset 1 curve**, pick a built-in preset or drag the points. Give it a name if you like.
7. Play something. To switch presets, change **Playing**.

## Installing

The app needs one folder, with this layout. Its name must stay `better-equalizer`.

    plugins/
      better-equalizer/
        plugin.json
        index.js

The quickstart above works on every platform. To do it from a terminal instead, run the commands
for your system **from this project's folder**.

### Windows (PowerShell)

Plugins folder: `%APPDATA%\BetterSoundCloud\plugins`

    New-Item -ItemType Directory -Force "$env:APPDATA\BetterSoundCloud\plugins"
    Copy-Item -Recurse -Force .\better-equalizer "$env:APPDATA\BetterSoundCloud\plugins\"

### Linux

Plugins folder: `~/.config/BetterSoundCloud/plugins`

    mkdir -p ~/.config/BetterSoundCloud/plugins
    cp -r better-equalizer ~/.config/BetterSoundCloud/plugins/

### macOS

There is no released macOS build of BetterSoundCloud, so this applies to a build of your own.
It has not been tried.

Plugins folder: `~/Library/Application Support/BetterSoundCloud/plugins`

    mkdir -p ~/Library/Application\ Support/BetterSoundCloud/plugins
    cp -r better-equalizer ~/Library/Application\ Support/BetterSoundCloud/plugins/

## Updating and removing

- **Update:** copy the folder over the old one, then turn the plugin off and on.
- **Remove:** turn the plugin off, then delete `better-equalizer` from the plugins folder.

## Developing

Link the folder instead of copying it, so your edits are used directly. Remove any copied
`better-equalizer` from the plugins folder first.

Windows:

    New-Item -ItemType Junction -Path "$env:APPDATA\BetterSoundCloud\plugins\better-equalizer" -Target "$PWD\better-equalizer"

Linux:

    ln -s "$PWD/better-equalizer" ~/.config/BetterSoundCloud/plugins/better-equalizer

If you run BetterSoundCloud from source with `npm run dev`, replace `BetterSoundCloud` in the
plugins path with `BetterSoundCloud (dev)` (keep the quotes).

After editing `index.js` or `plugin.json`, turn the plugin off and on. The plugin API is described
in BetterSoundCloud's `docs/CUSTOM_PLUGINS.md`.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The plugin is not listed | Check the layout above, then reopen Settings → Plugins |
| "Can't load" | The line under it says what is wrong with `plugin.json` |
| "Preset 1: flat" | The preset that is playing has no changes yet |
| Editing a curve changes nothing | Check that **Playing** is set to that preset |
| Much stronger effect than expected | Turn the built-in Equaliser off |
| "Not working" | The line says why. Turn the plugin off and on to retry. Safe mode never changes sound |

## Limits

- Four presets. Plugins cannot add to the editor's own preset list.
- **Playing** lists "Preset 1" to "Preset 4". Your names show in the plugin's status line.
