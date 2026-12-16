<p align="center"><img src="README-banner.svg" alt="Vortex Bypass Minecraft Forge mod" width="100%"></p>

# Vortex Bypass

Forge-мод (MC 1.20.1, Forge 47.4.10), который пропускает экран лицензии сборки Vortex и открывает обычное главное меню Minecraft.

## Как это работает

При открытии экрана-заглушки лицензии (`dev.elifian.vortex_infinity.SNSh31TULT`) мод подменяет его на TitleScreen и помечает FancyMenu как валидный. Дополнительно умеет автозагружать мир по файлу-маркеру `qa_autoload.flag`.

## Установка

1. Скачайте `vortexbypass-1.0.6.jar`.
2. Положите его в папку `mods` вашего инстанса.
3. Запустите игру.

Проверка целостности (SHA-256):

```
FE8FEE7746651F788E7FDF430B4C5B968B24D1F57C440A506EF2DA31F70F6CA3
```

```powershell
Get-FileHash "vortexbypass-1.0.6.jar" -Algorithm SHA256
```

## Проверка работы

Вместо экрана лицензии должно открыться главное меню. В `logs/debug.log` должна быть строка:

```
[VortexBypass] TICKSCREEN <none> -> net.minecraft.client.gui.screens.TitleScreen
```

## Файлы

- `vortexbypass-1.0.6.jar` — сам мод
- `QA_VALIDATION.md` — отчёт QA (4 цикла запуск → мир → сохранение без крашей)
- `ГАЙД_ДЛЯ_ТЕСТЕРОВ.md` — инструкция для тестеров

Подробности — в [QA_VALIDATION.md](QA_VALIDATION.md) и [ГАЙД_ДЛЯ_ТЕСТЕРОВ.md](ГАЙД_ДЛЯ_ТЕСТЕРОВ.md).
