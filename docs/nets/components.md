# Каталог компонентов и сценариев

Пути относятся к исходной рабочей копии `nets`. Состояние каталога проверено 28 ноября 2026. Root-доступ и место выполнения указаны для выбора правильного инструмента; исторические сценарии нельзя запускать как универсальные installer/rollback.

## Профиль и документация

| Путь | Назначение |
|---|---|
| `config.env` | Базовый профиль VM/образа/ресурсов/мостов |
| `deployment.env` | Финальный профиль площадки; часть значений продублирована в исходниках |
| `.gitignore` | Исключает private, artifacts и Python cache |
| `README.md` | Локальное описание результата, адресов, backup и обновления Tailscale |
| `docs/index.md` | Входная точка технической документации |
| `docs/architecture.md` | Топология, DHCP, маршрутизация, VLAN, ресурсы |
| `docs/deployment.md` | Предпосылки и воспроизведение |
| `docs/operations.md` | Проверка, Wi-Fi, VLAN, диагностика |
| `docs/recovery.md` | Backup, аварийный доступ и восстановление |
| `docs/validation.md` | Проверки, доказательства и пробелы |
| `docs/decisions.md` | Реализованные решения и предложения |
| `docs/documentation.md` | Разделение Notion/GitHub и обновление знаний |
| `docs/components.md` | Этот каталог |
| `docs/bazzite-headless.md` | Актуальный профиль дисплея/стриминга |
| `docs/progress.md`, `docs/wifi-client.md`, `docs/relayd-test.md` | Исторические стадии; не текущая инструкция запуска |

## Proxmox: текущий профиль

| Путь | Что делает | Условия / изменения |
|---|---|---|
| `hypervisor/deploy-final.sh` | Оркестрирует fresh deployment | Чистый хост, свободный VMID, carrier, изолированный PCI; меняет VM и сеть |
| `hypervisor/create.sh` | Загружает/проверяет/расширяет образ, создаёт VM | Создаёт bridge fragment, пароль в private, SSH access; не мигрирует production |
| `hypervisor/configure.sh` | Дожидается SSH и выполняет setup OpenWrt | CONFIG_FILE; установка пакетов в госте |
| `hypervisor/install-final-host.sh` | Сеть управления, DHCP helpers/services и монитор | Проверка SSH и backup; ifreload; отказывается при SDN vnet77 |
| `hypervisor/backup-final.sh` | Сохраняет host/VM config и OpenWrt sysupgrade | FULL_VM_BACKUP=1 добавляет vzdump103; приватный вывод |
| `hypervisor/resources-gaming.sh` | Ресурсы и порядок старта VM102/103 | Все перечисленные VM должны быть остановлены; backup конфигов |
| `hypervisor/resources.sh` | Обёртка текущего gaming-профиля | Те же условия |
| `hypervisor/qga-exec.py` | Выполняет команду через QEMU Guest Agent | Возвращает exitcode гостя, выводит stdout/stderr; зависит от QGA |

## Proxmox: runtime-файлы

| Путь | Устанавливается / назначение |
|---|---|
| `hypervisor/files/nets-uplink-monitor` | `/usr/local/sbin/nets-uplink-monitor`: carrier→QEMU NIC, wired DHCP, Wi-Fi signature→renew |
| `hypervisor/files/nets-uplink-monitor.service` | systemd unit монитора с restart |
| `hypervisor/files/nets-dhclient` | `/etc/dhcp/dhclient-script`: сохраняет внешние DHCP-адреса без замены primary gateway/DNS, source tables |
| `hypervisor/files/nets-clear-dhcp` | Очищает аренду/таблицу/правило интерфейса; сохраняет rescue на vmbr0 |
| `hypervisor/files/nets-wired-dhcp.service` | dhclient vmbr0; управляется состоянием кабеля |
| `hypervisor/files/nets-wifi-dhcp.service` | dhclient vmbr104, запускается независимо от кабеля |

## Proxmox: разовые миграции и старые помощники

| Путь | Назначение и ограничение |
|---|---|
| `hypervisor/migrate-internal-router.sh` | Выполненная миграция SDN→OpenWrt; требует конкретного backup и rollback timer |
| `hypervisor/migrate-tailscale.py` | Перенос VM101 identity на VM103; сохраняет приватное state, источник выключается |
| `hypervisor/rollback-router-migration.sh` | Восстанавливает конкретную старую SDN/transit-схему; меняет VM/network/firewall |
| `hypervisor/release-old-ipam.pl` | Удаляет allocations старого Proxmox IPAM при миграции |
| `hypervisor/retire-legacy-bridge.sh` | Убирает след старого vmbr103 через ifreload после проверки отсутствия ссылок |
| `hypervisor/router-path.env.example` | Исторический профиль transit vmbr103/10.77.254.0/24 |
| `hypervisor/router-path.sh` | Исторические policy rules/table103 и MASQUERADE старой LAN |
| `hypervisor/install-router-path.sh` | Устанавливает старый nets-router-path service/config |
| `hypervisor/wan-carrier.sh` | Старый carrier monitor через SSH ifup/ifdown WAN |
| `hypervisor/install-wan-carrier.sh` | Устанавливает старый nets-wan-carrier service |
| `hypervisor/wifi-passthrough.sh` | Одноразовый перенос Wi-Fi хоста в VM с таймером rollback; требует старого backup |
| `hypervisor/wifi-rollback.sh` | Возвращает конкретный PCI/interface хосту; не универсален |

## OpenWrt

| Путь | Что делает | Контекст |
|---|---|---|
| `openwrt/setup.sh` | Базовые пакеты, SSH password off, forwarding, QGA/Tailscale | Только внутри OpenWrt; создаёт sysupgrade backup |
| `openwrt/apply-final.sh` | Копирует runtime helpers, выполняет external/internal stages и Tailscale firewall | Нужен eth2; enrolment отдельно |
| `openwrt/router-configure.sh` | external: relayd/outside/no-NAT; internal: LAN/DHCP/reservations/DNS | Профиль фиксирован; перезапускает сеть/firewall/DNS |
| `openwrt/configure-tailscale.sh` | tailnet interface/zone, forwarding, UDP41641, сохранение state в sysupgrade | Не регистрирует identity |
| `openwrt/enroll-final.sh` | Регистрирует свежую identity с ROUTES | Отказывается при BackendState=Running |
| `openwrt/tailscale-enroll.sh` | Исторический site-to-site enrollment с явными ROUTES | Другие флаги SNAT/netfilter/accept-routes; не эквивалент final |
| `openwrt/wifi-client.sh` | STA/WWAN DHCP metric100, WAN zone, optional DNS | Доверенный credentials env; backup и reload |
| `openwrt/add-network.sh` | Новая /24 на eth1.VID с DHCP | Общая LAN zone; без автоматического IPAM/Tailscale |
| `openwrt/files/nets-relay-refresh` | Обновляет no-NAT subnet, поднимает relayd, выдаёт сигнатуру сети | Текущий runtime `/usr/sbin/nets-relay-refresh` |
| `openwrt/files/95-nets-uplink` | Hotplug refresh на WWAN ifup/ifupdate | Текущий runtime `/etc/hotplug.d/iface/95-nets-uplink` |
| `openwrt/files/nets-uplink-mode` | Прежнее переключение wired bridge/wifi relay | Не устанавливается текущим apply-final; не вызывать как текущий helper |

## Bazzite

| Путь | Назначение / условия |
|---|---|
| `bazzite/configure-offline.py` | Три NetworkManager DHCP-профиля по MAC, dispatcher, sysctl и SELinux labels; выключенная VM, правильный OSTree root |
| `bazzite/90-nets-source-routing` | NetworkManager dispatcher для source rules внешних IP |
| `bazzite/fix-arp-offline.sh` | Отдельное ARP/rp_filter исправление на выключенном гостевом Btrfs-диске |
| `bazzite/enable-host-admin-offline.sh` | Добавляет public key Proxmox в root authorized_keys с ограничением источника; Btrfs top-level должен быть смонтирован вручную |
| `bazzite/generate-edid.py` | Генерирует 128-byte EDID 1080p120 с checksum |
| `bazzite/edid/fhd120.bin` | Полученный бинарный EDID, вход install-headless |
| `bazzite/install-headless.sh` | Внутри гостя: backup, EDID, scripts/service, Gamescope/Sunshine hook, rpm-ostree kargs; затем reboot |
| `bazzite/nets-headless-display` | Python daemon: DP-1 force on при отсутствии других физических выходов, off при подключении |
| `bazzite/nets-headless-display.service` | Служба до display-manager, первоначальная и периодическая проверка |
| `bazzite/nets-stream-prepare` | Перед Sunshine capture выставляет GAMESCOPE_COMPOSITE_FORCE |

## Проверки

| Путь | Назначение |
|---|---|
| `tests/verify.sh` | Состояние VM/OpenWrt, DNS/интернет/LuCI |
| `tests/final-failover.sh` | Активно отключает Ethernet; таймер восстановления; final-профиль |
| `tests/vlan-dhcp.sh` | Namespace client для заранее созданной VLAN80 |
| `tests/routing-throughput.sh` | Виртуальный NAT benchmark с внешним host IP |
| `tests/test-headless-policy.py` | Локальный EDID/fallback model test |
| `tests/wifi-physical-failover.sh` | Исторический тест transit/VM101, отключает кабель |
| `tests/relayd/prepare.sh` | Исторический стенд VM109/vmbr108/vmbr109; текущий config.env не соответствует прежним строковым подстановкам |
| `tests/relayd/setup-openwrt.sh` | Тестовые relay/firewall sections и management rule |
| `tests/relayd/check-client.sh` | Проверяет внешний DHCP, интернет и входящий HTTP тестового клиента |
| `tests/relayd/throughput.sh` | Wi-Fi-only iperf; останавливает старый WAN monitor |
| `tests/relayd/reconnect.sh` | wifi reload и ожидание возвращения тестового HTTP |
| `tests/relayd/idle-check.sh` | Две проверки после ожидания 45 s |
| `tests/relayd/cleanup-openwrt.sh` | Удаляет тестовые UCI sections/management rule, отключает relayd |
| `tests/relayd/cleanup-host.sh` | Вызывает cleanup роутера, удаляет VM109 при совпадении имени, тестовые NIC/мосты/маршруты |

## Данные, которые не являются публикуемыми исходниками

`private/` содержит секреты, backups и identity. `artifacts/` содержит образы, логи, измерения, диагностику и screenshots. Они исключены из Git и не переносятся в базу знаний автоматически. Для выводов используется только необходимое резюме; [validation](validation.md) указывает конкретные доказательства.
