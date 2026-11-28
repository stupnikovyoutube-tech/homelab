# Bazzit — эксплуатация и восстановление

Это инструкция по прочитанным исходникам и историческим тестам. Во время аудита
ремонтные, установочные и системные команды не запускались. Команды со скриптами
ниже выполняются из локального `bazzit/`; исходники в этом репозитории отсутствуют.

## Осмотр перед изменениями

`bash status.sh` выводит приложения, EmuDeck, audio, Bluetooth и свободное место.
Он предназначен для целевой Bazzite-системы. Сначала сохранить текущее состояние
затрагиваемых настроек. У backup проверить дату, состав и соответствие задаче.
Журналы диагностик хранить приватно.

```bash
systemctl --user status bazzit-romarr.service bazzit-prowlarr.service bazzit-qbittorrent.service
systemctl status waydroid-container.service
df -h "$HOME"
```

Отсутствие службы не исправлять слепой переустановкой. Проверить используемый
вариант приложения: в проекте есть и Podman qBittorrent, и альтернативный
Flatpak Web UI helper.

## Эмуляторы и Kodi

При закрытых эмуляторах `python3 configure-emulators.py` использует существующие
EmuDeck presets; `python3 configure-retro.py` обновляет RetroArch-ядра и базы.
Перед второй командой отдельно сохранить RetroArch config: не все её записи
проходят через общий backup helper первой команды.

`configure-emulators.py` сохраняет прежние файлы в
`~/.local/state/bazzit/backups/<timestamp>/`. PCSX2 требует названий SDL3
`FaceSouth/East/West/North`; launchers семи эмуляторов очищают SDL ignore filters.
При смене USB/Bluetooth перепроверить Cemu UUID и Dolphin device name.

При закрытом Kodi `python3 configure-media.py` устанавливает Rivulet/зависимости
и hook поиска; backup addon и SQLite — в
`~/.var/app/tv.kodi.Kodi/data/bazzit-backups/`. Обновление Rivulet может удалить hook.
Проверка после изменения: открыть Kodi, проверить Rivulet и поле поиска; наличие
файлов не заменяет проверку ввода.

## Steam и Android TV

Перед `integrate-steam.py` полностью закрыть Steam. Для `vdf` использовать
подготовленное Python-окружение, например
`~/.local/share/bazzit/voice-env/bin/python integrate-steam.py --only ES-DE`.
Режим `--only` ограничивает перегенерацию одним launcher; backup `shortcuts.vdf`
создаётся рядом с исходником.

Перед регенерацией AndroidTV сохранить рабочий `AndroidTV.sh` отдельной копией.
Скрипт с `--only AndroidTV` и без фильтра перезаписывает его старым шаблоном.
После необходимой регенерации вручную сверить X11 backend, размер окна 1422×800
и передачу `WLR_SCENE_DISABLE_DIRECT_SCANOUT=1` до запуска Cage; сопоставить
с рабочим backup и проверить реальное окружение процесса. Само присваивание
в оболочке без export/передачи окружения недостаточно.

Для ярлыка **Android TV — Stremio** в Steam → Properties → Controller оставить
**Disable Steam Input**. Проверить единственный путь ввода в Android, затем
OK: PLAYING → PAUSED → PLAYING, Back: скрытие controls и выход из player,
микрофон/PS: Android → Steam → Android. Другие ярлыки не менять автоматически.
Подробности и откат — [Remote](../remote/README.md).

Сохранённый итог Stremio: player Exo; MPV mode GPU; hardware decoding и tunnelled
playback выключены; matching — **Frame Rate only**. В ходе ремонта matching
временно выключали и вернули; не считать этот эксперимент итоговой настройкой.

## Каталоги и обновления

Web UI слушают localhost: ROMarr 6868, Prowlarr 9696, qBittorrent 8081.
Credentials остаются в `~/.config/bazzit/` и env/config download-services;
их содержимое не копировать в документацию.

Перед обновлением ROMarr проверить `CATALOG-FIXES.md`: локальные app/ui overrides
смонтированы read-only и привязаны к digest. Проверить перевод genesis ID,
ранжирование прямых загрузок, No-Intro search и games-only индексаторы.
`setup-download-services.py` содержит latest для части образов и не является
точной спецификацией всех установленных версий.

`python3 audit-game-catalog.py` выполняет сетевой поиск;
`python3 test-catalog-download.py` реально скачивает свободную тестовую игру;
`test-torrent-transfer.py` запускает загрузку. Это разные по эффекту действия.
Обновление списка ES-DE требует перезапуска приложения.

## Откат и отдельные ограничения

- Эмуляторы: восстановить только затронутые файлы из соответствующего backup
  при закрытом приложении; проверить запуск и контроллер.
- Kodi: восстановить согласованный комплект addon и базы при закрытом Kodi.
- Steam: восстановить подходящий `shortcuts.vdf` при закрытом Steam; откат всего
  файла также отменит другие ярлыки, добавленные после backup.
- Bluetooth wake: `bluetooth-wakeup.py enable` и `restore` требуют root,
  `status` читает состояние. Исходные значения —
  `/var/lib/bazzit/bluetooth-wakeup-before.json`; restore пригоден для того же
  boot и соответствующей sysfs topology. Не обещает пробуждение и не делает suspend.
- Голос: не включать autostart в рамках восстановления консоли; отложенное
  состояние и проблема ложных нажатий сохраняются до отдельной проверки.
- GTA: `fix-gta-runtime.py` требует закрытой игры и отсутствия SilentPatch,
  сохраняет launcher/cache; `fix-gta-controller.py --restore` снимает свой
  DirectInput override. Rollback SilentPatch использует самый ранний найденный
  backup, поэтому перед применением вручную проверить, что он нужный.
