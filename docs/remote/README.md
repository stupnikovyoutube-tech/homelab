# Xiaomi remote, Steam и Waydroid

Источники: локальные `remote/fix-remote-autoload.sh`,
`fix-waydroid-keyboard.py`, `diagnostics-20261127/repairs.txt`,
`remote-bindings/summary.txt`, `live-tests.json`, `final-player-checks.json`.
Дата аудита — 28 ноября 2026; физические результаты относятся к 27 ноября.

## Путь ввода и итоговая раскладка

Xiaomi RC Mouse → Linux input-remapper preset `tv-gamepad` → виртуальный
gamepad → device-specific Android keylayout → приложение. Для Android TV
Steam Input отключён на уровне ярлыка, чтобы не возникал второй Xbox gamepad.

| Действие | Linux/remapper | Android/итог |
|---|---|---|
| Направления | DPAD axes | Без изменений |
| OK | BTN_SOUTH 304 | DPAD_CENTER |
| Home | BTN_EAST 305 | HOME |
| Back | BTN_Y 308 | BACK |
| Микрофон/assistant | физический KEY_VOICECOMMAND 582 → BTN_MODE 316 | Переключение Android ↔ Steam через PS route |
| APPSELECT 580 | Передаётся без прежнего BTN_MODE mapping | APP_SWITCH |

Android layout:
`~/.local/share/waydroid/data/system/devices/keylayout/input-remapper_gamepad.kl`.
Не заменять глобальный Generic layout. Старый эксперимент с keyboard Back
отменён. Для Kinopoisk замена BUTTON_A на DPAD_CENTER обеспечила выбор элемента;
позже тот же device-specific layout дополнен Home/Back.

Исторически проверено: Android загрузил layout через dumpsys input;
Back/Home выходили из Settings в launcher; маршрут OK в Stremio даёт одну
pause/resume за нажатие; Back скрывает controls и затем выходит из player;
микрофон/PS переключает focus Android → Steam → Android. Часть проверок
выполнялась инъекцией в путь ввода, а не новой физической кнопкой на каждом шаге.
Микрофон здесь используется как кнопка; это не включение аудио DualSense.

## Автозагрузка remapper

Из каталога `remote/` на целевом desktop, обычным пользователем:

```bash
bash fix-remote-autoload.sh
```

Это изменяющая команда. Она требует доступной user systemd session и существующего
непустого preset; выставляет `autoload["Xiaomi RC Mouse"] = "tv-gamepad"`,
создаёт user unit `xiaomi-remote-autoload.service`, делает daemon-reload,
enable/restart. Unit передаёт явный `--config-dir` и имеет Restart=on-failure.
Backup изменяемых config/unit создаётся рядом с расширением `.bak-<timestamp>`;
JSON/unit записываются через временный файл и replace.

Проверить user-unit status и журнал системной `input-remapper.service`,
физические кнопки, затем новый вход. Существование скрипта не подтверждает,
что он запускался и автозагрузка пережила новый login.

Откат: сохранить текущие файлы, восстановить нужные config/unit из backup.
Если unit до этого не было, убрать только добавленный unit, предварительно
отключив его; выполнить user daemon-reload и загрузить нужный preset заново.
Восстановление JSON целиком затронет более поздние настройки других устройств.

## Двойная клавиатура Moonlight/Waydroid

`fix-waydroid-keyboard.py` исключает raw `libvirtualhid Keyboard` Sunshine из
Android, оставляя `wayland_keyboard`. Это назначение по коду; исправление
набора текста после применения в материалах аудита не подтверждено.

На целевой машине `sudo python3 fix-waydroid-keyboard.py` проверяет input
diagnostics и состояние контейнера, сохраняет исходный XML/previous-state
в `/var/lib/waydroid/keyboard-fix-backup-<timestamp>/`, останавливает активный
Waydroid и пишет exclusion в
`/var/lib/waydroid/overlay_rw/system/system/etc/excluded-input-devices.xml`.
Скрипт не запускает контейнер обратно: Android TV открывается через Steam.

Проверка: в новом dumpsys input raw keyboard исключён, Wayland keyboard
доступен; набрать текст через Moonlight и проверить пульт. Для отката остановить
Waydroid и свериться с `previous-state.txt`: если upper-layer target существовал,
восстановить его backup; если не существовал, убрать только созданный target,
чтобы вернулся lower layer. Вернуть SELinux context и запустить Android заново.

## Восстановление видеопути и Steam Input

Сначала сохранить текущий launcher и Controller override. В итоговом отчёте
используются X11, 1422×800, `WLR_SCENE_DISABLE_DIRECT_SCANOUT=1` и
Disable Steam Input только для Android TV. Проверить окружение Cage после restart.

Исторический rollback: `AndroidTV-before-flicker.sh` возвращает launcher до
scanout fix; `input-remapper_gamepad-before.kl` и `tv-gamepad-before.json`
сохраняют соответствующие прежние mappings. Разные backup относятся к разным
шагам; не откатывать их все одновременно без сопоставления.
Удаление custom layout и restart Android возвращает предыдущий Android mapping,
но также отменяет исправленные кнопки. Снятие Disable Steam Input может вернуть
двойные события. После отката повторить OK/Back/PS и navigation/video checks.
