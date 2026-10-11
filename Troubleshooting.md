# 🛠 Troubleshooting

Quick fixes for the most common problems. Still stuck?
[Open an issue](https://github.com/jhfuheuiwfh/nexus-bodycam-mod/issues) and include
your `latest.log`.

---

## The mod doesn't show up in the Mods list

1. You are on **Minecraft 1.20.1** (any other version = no load).
2. You are using the **Fabric** profile, not Forge/Quilt/vanilla.
3. The jar is directly in `mods/` — not inside a subfolder, not a `.zip`.
4. Fabric API is installed (the mod depends on it).

## Crash on launch

| Symptom | Fix |
|---|---|
| `Fabric mod ... requires fabric-loader 0.15.11+` | Update Fabric Loader |
| `ClassNotFoundException: dev.bodycam...` | Wrong/corrupt jar — re-download it |
| Mixin errors mentioning `tacz` | Update TACZ, or remove it (the TACZ mixins disable themselves when TACZ is absent) |
| Crash in a shaderpack | Turn *Sync with Shader* ON, or disable post-FX and report it |
| Java version error | Use Java 17+ (the launcher's bundled JRE is fine) |

Always check the **first** exception in `logs/latest.log` — everything after it is
usually a consequence.

## The world looks black / textures are sliced

That bug class is **fixed** since v1.4.x (the post shader's sampler was being
clobbered). If you still see it:

1. Make sure no **other** post-processing mod overrides core shaders.
2. Disable post-FX in the config to confirm this mod is the source.
3. [Report it](https://github.com/jhfuheuiwfh/nexus-bodycam-mod/issues) with your
   log + GPU model.

## Crosshair / block outline is not centered

Fixed in **v1.4.1/v1.4.2** — update the jar. If it persists, note whether
**chest camera** is ON and whether a shaderpack is active.

## The config screen doesn't open

- Install **[Mod Menu](https://modrinth.com/mod/modmenu)**.
- Or edit `config/bodycam.json` directly **while the game is closed**.

## Too much motion / motion sickness

- Pick the `Subtle` preset, or lower *Bobbing → amount* and *Shaking → idle*.
- Turn **Sync with Shader** ON when using Iris.
- Set *disable vanilla bobbing* ON to avoid double motion.

## FPS dropped

- Lower *Post-FX* options one at a time (grain and lens dirt are the cheapest,
  fisheye/DOF the heaviest).
- The mod has an **auto-quality governor** — check the log for `auto-quality` lines.
- Reference numbers: **75–83 FPS avg** with *all* post-FX on, 32 chunks,
  Ryzen 5 5600X + RX 580 8 GB.

## Sound: no breathing heard

- Master/Sound volume up; the sound is a normal positional sound (`breath-in-out`).
- You only hear heavy breathing when it makes sense: standing = calm,
  walking = mostly gated, **sprinting = exhausted/heaving**.

## Building from source fails

See [Building from Source](Building-from-Source) — the most common cause is a
missing TACZ jar in `libs/`.

---

## Reporting a bug

Include:

1. Mod version (`1.4.3+1.20.1`) and jar SHA-256 if you built it yourself
2. Minecraft + Fabric Loader + Fabric API versions
3. Full `logs/latest.log`
4. Your GPU model and whether a shaderpack is active
5. Steps to reproduce

---

← [Home](Home) · [Installation](Installation) · [Configuration](Configuration)
