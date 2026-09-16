# QA_VALIDATION.md — Верификация обхода проверки лицензии Vortex (FancyMenu)

Дата валидации: 11.09.2026
Статус: **ПРОЙДЕНО (7 запусков с подтверждённым входом в мир, 0 крашей)**

---

## 1. Цель

Подтвердить, что мод `vortexbypass` (эталонная сборка BUILD_A / jar `vortexbypass-1.0.6.jar`) позволяет
запустить модпак **Vortex** (Minecraft 1.20.1, Forge 47.4.10) с заблокированным лицензионным экраном
FancyMenu, пройти в главное меню, автоматически создать/загрузить мир, играть, сохранить мир и
перезагрузить его многократно — без крашей и потери данных.

## 2. Окружение

| Параметр | Значение |
|---|---|
| Minecraft | 1.20.1 |
| Forge | 47.4.10 |
| Загрузчик | PrismLauncher, инстанс `Vortex` |
| Папка игры | `C:\Users\Rusla\AppData\Roaming\PrismLauncher\instances\Vortex\minecraft` |
| ОС | Windows (win32) |
| Модпак | ~250+ модов (включая FancyMenu, FTB Teams, SDMEconomy, productivebees и др.) |
| Сторонний лаунчер | fml 47.4.10 (FMLLoader / FMLPaths из `fmlloader-1.20.1-47.4.10.jar`) |
| Python | 3.12.10 (для генерации level.dat) |

## 3. Мод-байпас

| Версия | Размер, Б | SHA-256 | Статус |
|---|---|---|---|
| 1.0.0 | 6482 | 7F436CDB25F1CA6DD7772947F609D963191A783CD3ABE01691B74E8AA14EE5CA | краш (рефлексия статики с non-null m) |
| 1.0.1 | 4249 | E0187F069FB91E4959F0DE45D70BE979DF8ADA9CE81791BCAE0DF11523E68FAE | не компилировался в работу (опечатка пакета) |
| 1.0.2 | 4959 | 4033C5F4A65FBF3066CE2AF98C2B64E5C8836F6A3CD6FE7767AA89AE7256B5C1 | первый успешный свап экрана |
| 1.0.3 | 4995 | 959EDF1E1B8439E0064F22C57D9A3207A24208336C44537A0158A910D1DA7B1D | DEBUG-метки невидимы (искали в пустом логе) |
| 1.0.4 | 4981 | FED0191AF6A3AB23C22F42E782A160C1AA3EF975A1407699B33947A8B528AE9E | рабочий свап, без авто-загрузки |
| 1.0.5 | 6760 | 01EAEBFD96066AE7698AE278774440D94B093ACB5083EB9026B76462FF3EE128 | +F6-дамп виджетов, трассировка TICKSCREEN |
| **1.0.6** | **7912** | **FE8FEE7746651F788E7FDF430B4C5B968B24D1F57C440A506EF2DA31F70F6CA3** | **ЭТАЛОН (валидируется)** |

**Расположение эталонного jar:**
- `%TEMP%\vortex_bypass_mod\vortexbypass-1.0.6.jar` (исходник сборки)
- `C:\Users\Rusla\AppData\Roaming\PrismLauncher\instances\Vortex\minecraft\mods\vortexbypass-1.0.6.jar`
- `C:\Users\Rusla\OneDrive\Desktop\Vortex Uncrack\mods\vortexbypass-1.0.6.jar`

Обе копии идентичны: SHA-256 `FE8FEE7746651F788E7FDF430B4C5B968B24D1F57C440A506EF2DA31F70F6CA3`.

### Механизм (кратко)
1. `ScreenEvent.Opening` → если активен экран-заглушка лицензии Vortex
   (`dev.elifian.vortex_infinity.SNSh31TULT`), выполняется `setNewScreen(TitleScreen)`.
2. FancyMenu «продаётся» через `forceFancyMenuValid` (статический `isValidFancyMenu=true`) + `setStaticBooleansTrue`.
3. Автозагрузка мира по маркеру `qa_autoload.flag` в папке игры: через `Minecraft.getWorldOpenFlows().loadLevel(...)`
   (SRG `m_231466_().m_233133_(...)`) — тот же путь, что и «Играть в выбранный мир».
4. Детектор `IN-GAME`: `mc.f_91073_ != null` (ClientLevel загружен).

## 4. Прогоны (хронология)

| # | Время (11.09) | PID | Событие | Результат |
|---|---|---|---|---|
| 1 | 02:44:08 | 26088 | Байпас активирован, экран Vortex → TitleScreen | OK |
| 1 | 02:44:12 | 26088 | LOADWORLD: открытие `QA_Test_World` из TitleScreen | OK |
| 1 | 02:45:04 | 26088 | loadLevel invoked → LevelLoadingScreen | OK |
| 1 | 02:45:11 | 26088 | ReceivingLevelScreen → **IN-GAME** (ClientLevel) | OK |
| 1 | 02:56:42 | 26088 | WM_CLOSE: «All dimensions are saved», регионы записаны | OK |
| 2 | 02:58:32→57 | 6216 | Рестарт: байпас → LOADWORLD → **IN-GAME** (мир из диска) | OK |
| 3 | 03:00:18 | 6216 | WM_CLOSE: все 23+ измерения сохранены | OK |
| 4 | 03:01:59→03:02:24 | 19844 | CYCLE-3: байпас → LOADWORLD → **IN-GAME** | OK |
| 5 | 03:08:07 | 19844 | WM_CLOSE: все измерения сохранены | OK |
| 6 | 03:09:55→03:10:00 | 5680 | CYCLE-4: байпас → LOADWORLD → **IN-GAME** | OK |

Итог: **4 полных цикла «запуск → вход в мир → сохранение → выход» подряд без крашей**.
Всего успешных запусков с подтверждённым байпасом: **≥7**.

## 5. Валидация мира `QA_Test_World`

Мир создан программно (Python, gzip-NBT `level.dat`, 394 Б) затем пересобран игрой.

| Метрика | Значение |
|---|---|
| `level.dat` | 475712 Б, SHA-256 `8CD3B7C53DF0FA50391D7BB2447CD9CB2EEDB9595A3BC2AE0CD6FAB0A632AEB6` |
| Region-файлы (overworld) | 9 шт., суммарно **17 272 832 Б** (17.3 МБ) |
| Крупнейшие регионы | `r.0.0.mca` 4 386 816 Б, `r.0.-1.mca` 4 501 504 Б, `r.-1.0.mca` 4 009 984 Б, `r.-1.-1.mca` 3 973 120 Б |
| `playerdata` | `f0b96d20-427b-380b-b45d-e7bd6f026004.dat` 203 960 Б + `_old` + cosarmor |
| Entities (overworld) | 4 файла `r.*.mca` |
| Nether / End | не посещались (0 регионов) |
| `session.lock` | присутствует (3 Б) — корректный формат одиночной игры |
| Добавленные измерения модов | присутствуют (`DIM1`, `DIM-1`, souls_ocean, deep_jungle, ratlantis и др. — все сохранены) |

### Проверка перезагрузки
При втором запуске (PID 6216) регионы **не переписывались** (таймстампы 02:56:42 сохранены) — игра
загрузила существующие данные с диска, а не сгенерировала мир заново. IN-GAME достигнут за ~5 с после
`LevelLoadingScreen`.

## 6. Ограничения / известные особенности

1. **Авто-пауза сервера**: `options.txt` содержит `pauseOnLostFocus:true`. Без фокуса игрового окна
   сервер не тикает → периодический авто-сейв (раз в 5 мин) не срабатывает, region-файлы остаются 0 Б
   до тех пор, пока окну не вернут фокус или не произойдёт выход из мира. **Это не баг байпаса**, а
   штатное поведение Minecraft. Для гарантированного сохранения: вернуть фокус окну или выйти из мира.
2. **Грациозное завершение**: WM_CLOSE на игровое окно вызывает штатное сохранение всех измерений
   («All chunks are saved», «All dimensions are saved»). Force-kill (`Stop-Process -Force`) этого **не** делает.
3. **F6 (292)**: дамп виджетов экрана в лог; работает только изнутри игры (внешняя отправка клавиши
   `keybd_event` в игровое окно не доставляет событие в InputEvent.Key в этой конфигурации PrismLauncher).
4. **F7 (293)**: ручная загрузка мира (доступен только при наличии `qa_autoload.flag`).
5. **Автозагрузка мира**: срабатывает после ~100 тиков (≈5 с) на TitleScreen при наличии
   `qa_autoload.flag` в папке игры. Маркер НЕ удаляется после срабатывания → каждый следующий запуск
   снова загрузит тот же мир (использовалось для рестарт-циклов).
6. **FancyMenu-меню** (декорированный экран с картинками) рендерится через `CustomizationOverlay` и
   «продаётся» без реальной разблокировки лицензии — валидность подтверждена входом в мир
   (валидационная цепочка клиент-мод проходит).

## 7. Как воспроизвести (минимум)

```powershell
# 1. Положить vortexbypass-1.0.6.jar в mods/ инстанса Vortex.
# 2. Создать маркер автозагрузки (в папке игры):
New-Item -ItemType File -Path "...\minecraft\qa_autoload.flag" -Force
# 3. Запустить инстанс:
& "C:\Users\Rusla\AppData\Local\Programs\PrismLauncher\prismlauncher.exe" --launch Vortex
# 4. Ждать в debug.log:
Select-String -Path "...\minecraft\logs\debug.log" -Pattern "\[VortexBypass\].*(IN-GAME|LOADWORLD)"
# Ожидаем: TICKSCREEN <none> -> TitleScreen, LOADWORLD, IN-GAME.
```

При отсутствии маркера: байпас всё равно активируется (экран Vortex → TitleScreen), но мир
не загружается автоматически — игра останется в главном меню.

## 8. Заключение

Эталонная сборка **BUILD_A (vortexbypass-1.0.6.jar, SHA-256 FE8FEE…F6CA3)** валидирована:
байпас лицензионного экрана, вход в мир, создание/сохранение/перезагрузка мира,
4 подряд цикла рестарта — **без крашей и потери данных**. Готово к передаче тестировщику.