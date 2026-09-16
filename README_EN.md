# Vortex Bypass

A Forge mod (MC 1.20.1, Forge 47.4.10) that skips the Vortex modpack license screen and opens the regular Minecraft main menu.

## How it works

When the fake license screen (`dev.elifian.vortex_infinity.SNSh31TULT`) opens, the mod swaps it for the TitleScreen and marks FancyMenu as valid. It can also auto-load a world when a `qa_autoload.flag` marker file is present.

## Installation

1. Download `vortexbypass-1.0.6.jar`.
2. Drop it into the `mods` folder of your instance.
3. Launch the game.

Integrity check (SHA-256):

```
FE8FEE7746651F788E7FDF430B4C5B968B24D1F57C440A506EF2DA31F70F6CA3
```

```powershell
Get-FileHash "vortexbypass-1.0.6.jar" -Algorithm SHA256
```

## Verifying it works

The main menu should appear instead of the license screen. `logs/debug.log` should contain:

```
[VortexBypass] TICKSCREEN <none> -> net.minecraft.client.gui.screens.TitleScreen
```

## Files

- `vortexbypass-1.0.6.jar` — the mod itself
- `QA_VALIDATION.md` — QA report (4 full run → world → save cycles, no crashes)
- `ГАЙД_ДЛЯ_ТЕСТЕРОВ.md` — tester guide (in Russian)

See [QA_VALIDATION.md](QA_VALIDATION.md) and [ГАЙД_ДЛЯ_ТЕСТЕРОВ.md](ГАЙД_ДЛЯ_ТЕСТЕРОВ.md) for details.
