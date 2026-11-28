# Каталог локальных скриптов Bazzit

Снимок исходников на 28 ноября 2026. Это индекс возможностей по коду,
а не список уже применённых изменений. Пути относительно `bazzit/`.
Исходники не включены в GitHub; SHA256 сохранены в [манифесте](../source-manifest.json).

| Файл | Назначение / ограничение |
|---|---|
| `add-public-indexer.py` | Добавить публичный games indexer в Prowlarr |
| `add-to-steam.sh` | Открыть добавление shortcut в Steam |
| `audit-controllers.py` | Перечислить контроллеры внутри runtime эмуляторов |
| `audit-game-catalog.py` | Сетевой поиск известных игр без загрузки |
| `bazzit-dualsense.service` | Unit микрофона DualSense; отложен по историческому отчёту |
| `bazzit-voice.service` | Unit голосового моста; отложен по историческому отчёту |
| `bazzit_waydroid_binder.te` | Исходник узкой SELinux Binder policy для первого запуска |
| `bluetooth-wakeup.py` | Прочитать, временно включить или восстановить wakeup ancestry |
| `configure-download-services.py` | Связать локальные API загрузчиков и создать ROMarr service |
| `configure-emulators.py` | Адаптировать EmuDeck profiles и bindings с резервными копиями |
| `configure-game-sources.py` | Настроить indexers и имена платформ ROMarr/ES-DE |
| `configure-media.py` | Установить Rivulet и локальный hook ввода при закрытом Kodi |
| `configure-retro.py` | Подготовить ядра, базы и настройки RetroArch |
| `diagnose-android-tv.py` | Собрать Waydroid diagnostics, требуется root |
| `diagnose-atv-controller.sh` | Прочитать сведения Android controller mapping |
| `diagnose-atv-screen.sh` | Прочитать display и foreground diagnostics Android |
| `finalize-android-tv.py` | Установить APK Stremio и прочитать foreground activity |
| `fix-atv-back.py` | Persistent Circle/B → BACK; root; dry-run доступен |
| `fix-atv-video-addons.py` | Диагностика YouTube либо decoder/addon изменения, режимы различаются |
| `fix-gta-controller.py` | Переключить DirectInput; --restore отменяет свой override |
| `fix-gta-intro.py` | Эксперимент с intro и видео-диагностикой; не итоговое решение |
| `fix-gta-runtime.py` | Пересоздать launcher через Steam Runtime 4 и Proton 11 |
| `gui-exec.py` | Запустить команду в окружении графического сеанса |
| `import-zelda-saves.py` | Импортировать подходящие сейвы с backup и SHA256 |
| `improve-torrent-trackers.py` | Обновить trackers и настройки одновременных загрузок |
| `install-emudeck.sh` | Вызвать установку EmuDeck через ujust |
| `install-gta-san-andreas.py` | Установить локальный ISO и зарегистрировать Steam launcher |
| `install-gta-silentpatch.py` | Исторический installer патча; соседний rollback называет его несовместимым |
| `install-zelda.py` | Разложить пользовательский Wii U dump, update и DLC |
| `integrate-steam.py` | Сгенерировать launchers/shortcuts; Steam закрыт; Android template устарел |
| `kodi-addon/addon.xml` | Метаданные локального Kodi service addon |
| `kodi-addon/service.py` | Kodi service с приватным Unix socket |
| `launch-kodi.py` | Открыть Kodi/Rivulet и удерживать Steam entry point |
| `mic-supervisor.py` | Поддерживать микрофон при reconnect; аудио отложено |
| `polish-catalog.py` | Подготовить локальные ROMarr app/ui fixes и ранжирование |
| `setup-android-tv-root.sh` | Инициализировать Android TV и base properties; root |
| `setup-databases.py` | Скачать DAT-метаданные контрольных сумм, не игры |
| `setup-download-services.py` | Создать rootless Quadlet clients и локальные credentials |
| `setup-qbittorrent-web.py` | Альтернативный helper Flatpak Web UI на localhost |
| `setup-voice.sh` | Создать Python 3.12 venv, установить speech dependencies/model |
| `setup.sh` | Базовая установка Flatpak/EmuDeck и каталогов; изменяет профиль |
| `smoke-emulators.py` | Запустить GUI для smoke-check; закрыть только созданные процессы |
| `status.sh` | Сводная диагностика целевой Bazzite-системы |
| `steam-artwork.py` | Сгенерировать SVG/PNG оформление ярлыков |
| `test-catalog-download.py` | Реально скачать и импортировать свободную GB-игру |
| `test-torrent-transfer.py` | Запустить torrent test, это не read-only диагностика |
| `test_voice.py` | Семь unit-тестов голосового моста; исторический STATUS упоминал пять |
| `undo-gta-silentpatch.py` | Откатить несовместимый патч из самого раннего backup |
| `voice.example.json` | Образец конфигурации, не рабочие credentials |
| `voice.py` | Push-to-talk, распознавание и ввод через локальный мост/clipboard |
