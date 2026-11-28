# Linux Virtual Display Driver — локальная копия

Сторонний проект [VirtualDrivers/Linux-Virtual-Display-Driver](https://github.com/VirtualDrivers/Linux-Virtual-Display-Driver).
Локальный checkout: `vdd/Linux-Virtual-Display-Driver`, ветка `main`,
HEAD `110cb0c9445f1df033f9b7ddff291440e3a30c66`.
[README именно этого commit](https://github.com/VirtualDrivers/Linux-Virtual-Display-Driver/blob/110cb0c9445f1df033f9b7ddff291440e3a30c66/README.md).
Дата проверки локального checkout — 28 ноября 2026. Remote не fetch-ился;
совпадение с локальным origin/main не доказывает актуальность upstream сегодня.

Tracked diff отсутствует; untracked `linux_vdd/__pycache__/` — локальный
артефакт Python. Upstream исходники и remote не изменялись.

## Назначение и зависимости

GTK3 GUI генерирует CVT modeline на Python и управляет xrandr outputs:
create mode → add mode → enable/position. Нужна X11/Xorg session, Python,
PyGObject/GTK3 и xrandr. README заявляет Python 3.8+, но поддержка этой версии
здесь не тестировалась. Совместимость с Wayland и работоспособность на
текущем GPU не подтверждены. AMD/Intel direct mode — описание upstream,
не результат этого аудита.

Запуск из checkout: `python3 vdd.py`. Перед запуском проверить
`echo "$XDG_SESSION_TYPE"`, `xrandr --query`, импорт GTK3.
Изменение виртуального output проверить в xrandr и в потребителе (например,
Sunshine/OBS); синтаксическая проверка Python не заменяет этот тест.

## NVIDIA и состояние системы

Setup Virtual Outputs использует pkexec, пишет виртуальный EDID и Xorg config,
затем требует logout/login. По коду дополнительно может записать GDM monitors.xml,
чтобы login screen оставался на реальном мониторе; это шире краткого README.
До настройки сохранить существующие Xorg/GDM конфигурации и обеспечить доступ
к реальному дисплею. Аудит ничего из этого не применял.

| Состояние | Путь |
|---|---|
| Дисплеи пользователя | `~/.config/linux-vdd/displays.json` |
| NVIDIA Xorg | `/etc/X11/xorg.conf.d/99-linux-vdd.conf` |
| Virtual EDID | `/usr/share/linux-vdd/virtual-edid.bin` |
| GDM monitors | `monitors.xml` в найденном `/var/lib/gdm3/.config/` или `/var/lib/gdm/.config/` |

Системный `install.sh` устанавливает dependencies через пакетный менеджер,
копирует программу в `/opt/linux-vdd/`, добавляет launcher и desktop entry.
`uninstall.sh` удаляет установленную программу, сохраняя пользовательский config.
Для NVIDIA есть отдельный GUI teardown с удалением Xorg/EDID/GDM config и
logout/login. Uninstall программы не следует считать полным откатом GPU settings.
Перед teardown проверить существовавшие GDM settings и backup.

Лицензирование не переопределяется этим репозиторием: читать исходный
[LICENSE закреплённого commit](https://github.com/VirtualDrivers/Linux-Virtual-Display-Driver/blob/110cb0c9445f1df033f9b7ddff291440e3a30c66/LICENSE).
Upstream код сюда не копировался.
