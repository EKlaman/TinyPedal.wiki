## General

### Q: Widget appears too small on big screen, how to increase widget size?
The size of each widget in TinyPedal can be adjusted from widget `Config` dialog. The size of most widgets is determined by `font size` option, while some others such as `Radar` or `Track map` widgets use specific display `size` or `scale` options for size adjustment.

To quickly increase or decrease size of most widgets, adjusting `Font Size Addend` option in `Global Font Override` dialog from main `Config` menu. For example, set `Font Size Addend` value to `+10` will make most widgets nearly doubled size.

### Q: How to update old TinyPedal version to newer version (or downgrade to older version)?
Just extract all contents that are inside TinyPedal folder from a newer released ZIP file into a previous version of TinyPedal folder and override same files; the same thing can also be done to downgrade a newer version to older ones.

Note, a newer released version will auto-update old user setting and add new setting after first-time loading. It may still be a good idea to manually backup old setting before updating.

### Q: Some anti-virus detected potential malware in build files, are the files safe to use?
All build files currently available from [Releases page](https://github.com/s-victor/TinyPedal/releases) were remotely built from source code using automated [github actions](https://github.com/s-victor/TinyPedal/actions), which the entire `build > upload > release` process is fully automated and there is no intervention. Additional `SHA256` hash sum for each build file was also generated during the build process and included in release notes. Workflow configuration code is in `.github/workflows` directory in repository, and build log can be viewed from `Workflows` in [Actions](https://github.com/s-victor/TinyPedal/actions) page. As long as the build files are downloaded from [Releases page](https://github.com/s-victor/TinyPedal/releases) with matching `SHA256` hash sum, those files are clean and safe to use.

Alternatively, for those still hold doubts and worried about `false positive` reports, see [Run from source](https://github.com/s-victor/TinyPedal#run-from-source) or [Build executable for windows](https://github.com/s-victor/TinyPedal#build-executable-for-windows) for instructions on how to `run` or `build` the app from `source code`. 

### Q: Can TinyPedal crash game or cause game to malfunction?
No, TinyPedal cannot crash game or cause game to malfunction. TinyPedal only accesses (reads) shared memory data that output by shared memory plugin. TinyPedal does not directly interact with game.

It works as following:

`[Game API]` <---> `[Shared memory plugin]` ---> `[Shared memory]` <--- `[TinyPedal]`

1. By enabling `Shared memory plugin` in game, `game API` sends data to `Shared memory plugin`.
2. `Shared memory plugin` gets data from `game API`, then outputs API data into `Shared memory` blocks.
3. TinyPedal reads data from `Shared memory` blocks, then displays data on screen.

### Q: How to capture overlay in OBS stream?
For windows platform, currently it is only possible to capture overlay by using `Display Capture` to capture entire screen in OBS.

For Linux platform, may need to turn off `Enable Bypass Window Manager` option from main menu -> Compatibility dialog.

### Q: How to display overlay in VR?
TinyPedal does not natively support displaying overlay in VR.

However there are some VR programs capable of projecting application windows into VR. One of the known program is `CrewChief`.

### Q: Track map is not shown in Track map Widget or Navigation Widget?
Game does not provide track map data. Map data has to be recorded from player's driving route, which requires at least one complete & valid lap to be done first in order to generate map. And map recording function is handled by Mapping Module, make sure it is enabled.


## rFactor 2 & Le Mans Ultimate

### Q: How to reduce FPS stuttering in game while using Windowed or Borderless mode?
A common issue for using Windowed or Borderless mode is that frame rate would become unstable or stuttering.
Here are a few tips that could help improve smoothness:
* Turn on and set `maximum frame rate` in graphics card control panel. Limiting maximum frame rate is usually the most effective way to stabilize FPS. All you need is to set `maximum frame rate` value slightly higher than your current monitor refresh rate. For example, if your monitor refresh rate is 60hz, then set `maximum frame rate` to `70` would be enough.
* Turn off `Fullscreen Optimizations` from game's executable file under windows 10 or 11.
* Reduce `Post Effects` setting in game.

### Q: Overlay does not appear while on track?
1. Make sure The Iron Wolf’s rF2 Shared Memory Map Plugin is installed. See [Requirements](https://github.com/s-victor/TinyPedal#requirements) section for details.
2. Make sure the plugin is enabled in game.  
For `rFactor 2`, in game `Settings` -> `Gameplay` page, find `Plugins` section and toggle on `rFactor2SharedMemoryMapPlugin64.dll`.  
For `Le Mans Ultimate`, user may have to manually enable plugin by editing `CustomPluginVariables.JSON` file (set `" Enabled"` value to `1` ) under `Le Mans Ultimate\UserData\player` folder. After plugin enabled, must restart game to take effect.
3. Make sure `Spectate` mode is disabled in TinyPedal main config window `Spectate` tab.

### Q: Why some telemetry data is not displayed (or returns 0) from some vehicles?
Some vehicles (such as DLC) have certain telemetry data disabled from game API outputs for various reasons, which is not available for displaying.

### Q: Why some data is not correctly updated or synchronized while in multi-player session?
Due to limitation from game's API, some multi-player session data, such as `weather forecast` and `track clock time scale`, currently cannot be synchronized with game server, which is why they cannot be displayed correctly.

### Q: Why Damage Widget cannot show detached Front/Rear Wings or other loose parts?
RF2 API only provides a generic detached-parts detection boolean value, which returns `True` if any parts were detached. It cannot tell which parts were lost. So in order to avoid confusion, detached parts display is not provided.

### Q: Why Damage Widget sometimes show slightly different damage status than in-game HUD?
This is normal behavior, the damage values reported by RF2 API are not 100% same as in-game HUD, which they sometimes report slightly different readings.
