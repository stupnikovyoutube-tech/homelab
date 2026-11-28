# Реестр конфигураций и резервных копий

Пути получены из исходников и исторических отчётов. Существование и содержимое
файлов вне проектов не сверялись 28 ноября. Это реестр расположения и
восстановления, а не экспорт рабочих конфигураций.

| Компонент | Активное состояние | Backup / проверка |
|---|---|---|
| Bazzit library | `~/Emulation/{roms,bios,saves,storage}` | Отдельная резервная копия пользовательских данных; setup не содержит ROM/BIOS |
| EmuDeck | `~/.config/EmuDeck/backend/configs` | Исходные presets для configure-emulators |
| Emulators | `~/.var/app/<app-id>/config/`, ES-DE user config | `~/.local/state/bazzit/backups/<timestamp>/`; сверить UUID/controller |
| Steam launchers | `~/.local/share/bazzit/launchers/*.sh` | Сохранить рабочие файлы перед генерацией; особое расхождение AndroidTV |
| Steam shortcuts | `~/.local/share/Steam/userdata/<profile>/config/shortcuts.vdf` | Соседние `.bazzit-*` / `.before-gta-*`, Steam должен быть закрыт |
| Kodi/Rivulet | Flatpak Kodi addons/database, локальный Unix socket bridge | `~/.var/app/tv.kodi.Kodi/data/bazzit-backups/`; hook после update перепроверить |
| Download services | `~/.config/containers/systemd/`, `~/.local/share/bazzit/download-services/` | Quadlet, env, ROMarr app/ui readonly overrides; digest и совместимость сверить |
| Secrets download lane | `~/.config/bazzit/downloads-credentials.json`, `downloads-login.txt`, private env/config | Только локально с ограниченным доступом; не включать в Git/Notion |
| Voice | `~/.config/bazzit/voice.json`, `~/.local/share/bazzit/voice-env/` | Службы в историческом отчёте отключены; модель/venv не заменяют проверку диктовки |
| GTA | `~/.local/share/bazzit/gta-san-andreas/` | `compatdata`, launcher, `backups/`, `launch.sh.before-*`; применение fixes проверить |
| Waydroid base | `/var/lib/waydroid/waydroid_base.prop` | Соседние before-video backup; setup/decoder tweaks не запускать вслепую |
| DualSense Circle/B mapping | `/var/lib/waydroid/overlay_rw/system/system/usr/keylayout/` | `/var/lib/waydroid/bazzit-back-backup-*`; helper/drop-in из fix-atv-back |
| Xiaomi TV keylayout | `~/.local/share/waydroid/data/system/devices/keylayout/input-remapper_gamepad.kl` | Исторический `remote-bindings/input-remapper_gamepad-before.kl`; runtime dumpsys |
| Xiaomi Linux preset | `~/.config/input-remapper-2/presets/Xiaomi RC Mouse/tv-gamepad.json` | `remote-bindings/tv-gamepad-before.json`; Linux/Android mappings различаются |
| Remote autoload | `~/.config/input-remapper-2/config.json`, `~/.config/systemd/user/xiaomi-remote-autoload.service` | Соседние `.bak-*`, user unit + system daemon log + новый login |
| Keyboard exclusion | `/var/lib/waydroid/overlay_rw/system/system/etc/excluded-input-devices.xml` | `/var/lib/waydroid/keyboard-fix-backup-*/previous-state.txt` |
| Bluetooth wake | sysfs power/wakeup USB/PCI ancestry | `/var/lib/bazzit/bluetooth-wakeup-before.json`, restore на соответствующем boot |
| VDD | `~/.config/linux-vdd/displays.json`, Xorg/EDID/GDM | [Особенности и откат](vdd/README.md) |

`bazzit_waydroid_binder.te` — локальный SELinux policy source из первого запуска
Android. Отчёт сохраняет enforcing; не заменять узкую policy глобальным
отключением SELinux. Текущая необходимость и установленный compiled module
в этом аудите не проверялись.

Ни один перечисленный локальный config нельзя считать версионируемым только
потому, что он упомянут здесь. Для Bazzit/Remote в Git опубликованы описания
и SHA256 исходников; сами рабочие файлы пока остаются вне репозитория.
