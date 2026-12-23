# Super Mario Sunshine Arcade 2

![Super Mario Sunshine Arcade 2](mod/levels/sunshine-arcade-2.png)

96 short platforming challenges in the style of Super Mario Sunshine's secret courses, 12 worlds of 8, each with a blue coin as an extra challenge.

**Made by Augs (v1.2 fix by MightyMang0o).** All credit for the level goes to its makers: [Super Mario Sunshine Arcade 2 on GameBanana](https://gamebanana.com/mods/563498).

A mod for [SMS Launcher](https://github.com/chasem-dev/sms-launcher) that plays it as a custom level. The mod holds none of the level itself, and no Nintendo files: when you press Play, SMS Launcher downloads the hack from where its makers share it into the mod's `levels` folder and builds the custom level from **your own disc**. The first Play takes a few minutes and needs about 1.8 GB of free space for a moment. Play it from Map Teleport's Custom levels page; Map Teleport 1.4.0 or newer also plays the level's own music.

## How it's laid out

- `mod/mod.ini`: the mod, credited to the level's makers.
- `mod/levels/sunshine-arcade-2.ini`: where SMS Launcher downloads the hack (`download`) and the credit it writes into the level (`name`, `author`, `description`).
- `mod/levels/sunshine-arcade-2.png`: the level's picture, shown on the Levels page and in Map Teleport.
- `src/level_mod.cpp`: a small library naming the level and its makers in the game's log.
- `sdk/`: the [SMS mod SDK](https://github.com/chasem-dev/sms-mod-sdk) (MIT).

## Building and releasing

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSMS_MODS_OUT=/path/to/the/game/mods
cmake --build build --config Release
```

A push to `main` builds it for every platform and, when `mod/mod.ini`'s version has no release yet, makes one (raise the version and update `RELEASE_NOTES.md` to release).
