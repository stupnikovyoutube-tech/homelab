# Эксплуатация и диагностика

Команды ниже относятся к текущему профилю. Проверка файлов: 28 ноября 2026. Начинать с наблюдения; операции изменения сети выполнять при независимом доступе.

## Повседневная проверка

На Proxmox из каталога проекта:

```sh
qm status 103
qm status 102
systemctl status nets-uplink-monitor nets-wired-dhcp nets-wifi-dhcp --no-pager
ip -4 addr show vnet77
ip -4 addr show vmbr0
ip -4 addr show vmbr104
ip -4 route
ip -4 rule
journalctl -u nets-uplink-monitor -n 60 --no-pager
./tests/verify.sh
```

Ожидается внутренний `10.77.77.2/24`, основной default через `10.77.77.1` и source rules для действующих внешних аренд. При вынутом кабеле проводной DHCP service останавливается — это ожидаемо. `verify.sh` проверяет гостя, интернет, DNS и LuCI; его успешное завершение допускает код 1 у `tailscale status`, поэтому отдельно проверять состояние регистрации.

Внутри OpenWrt:

```sh
ubus call network.interface.wan status
ubus call network.interface.wwan status
ip -4 route
/etc/init.d/relayd status
tailscale version
tailscale status
logread -e tailscale
```

При рабочем кабеле ожидается default WAN metric 10; WWAN metric 100 — резерв. Сверять реальные адреса с DHCP, а не со старым снимком README. Версия установленного apk-пакета Tailscale может отличаться от бинарника.

## Смена Wi-Fi

1. Сохранить рабочий Ethernet и независимую консоль. Создать внутри OpenWrt доверенный `/root/wifi.env` с правами 600: WIFI_SSID, WIFI_PASSWORD и при необходимости дополнительными параметрами из [развёртывания](deployment.md).
2. Выполнить внутри OpenWrt:

```sh
sh /root/nets-openwrt/wifi-client.sh /root/wifi.env
ubus call network.interface.wwan status
iw dev phy0-sta0 link
ip -4 route
```

3. Проверить аренду WWAN, DNS, интернет и появление адресов на vmbr104/внешней Wi-Fi карте Bazzite. При изменении сети монитор обновляет DHCP клиентов.
4. Испытывать отключение Ethernet только после успешной проверки. Старый WIFI_BSSID следует убрать, если он привязывал клиента к прежней AP.

Скрипт сохраняет sysupgrade backup в `/root/nets-backups/before-wifi-*`, включает STA, добавляет WWAN в WAN zone и перезапускает сеть/firewall/Wi-Fi. Если задан WIFI_DNS, меняет DNS обоих uplink. Неподдерживаемая шифровальная схема или ограничения новой AP требуют отдельной адаптации. Переезд в другую реальную сеть пока не подтверждён испытанием.

## Новая VLAN

Перед созданием проверить занятость VLAN ID 2–4094 и пересечения /24. Внутри OpenWrt:

```sh
sh /root/nets-openwrt/add-network.sh lab80 80 10.77.80.1/24
```

В Proxmox выбрать для нужной гостевой NIC `bridge=vnet77`, `VLAN tag=80`; в госте включить DHCP. Проверить аренду, шлюз/DNS `10.77.80.1`, нужные направления доступа и интернет. Скрипт поддерживает только /24 и не выполняет полный IPAM/проверку всех пересечений.

Новая сеть попадает в LAN zone: для изоляции создать отдельную firewall zone и явно разрешить направления. Tailscale route advertisement и одобрение новой подсети выполняются отдельно. Не менять существующую identity повторным `tailscale up` без проверки её текущих флагов.

## Разбор неисправностей

| Симптом | Первая проверка | Дальнейшее действие |
|---|---|---|
| Нет доступа ко всему внутреннему сегменту | VM103, vnet77 и внутренние адреса | Использовать аварийный проводной доступ из [восстановления](recovery.md) |
| Кабель вынут, WAN остаётся основным | carrier nic0, журнал nets-uplink-monitor, QEMU link state | Проверить службу и правильность WIRED_PORT; отсутствие carrier должен видеть гость |
| Кабель подключён, интернета нет | IP/default/DNS OpenWrt, доступность upstream | Carrier failover этот случай не обнаруживает |
| Wi-Fi работает у роутера, внешних IP у клиентов нет | relayd, eth2/vmbr104, nets-wifi-dhcp, журнал сигнатуры | Проверить ограничения AP и аренды; не включать DHCP-сервер на внешнем сегменте |
| По внешнему адресу не приходит ответ | source rules, таблицы 100/104, ARP sysctl | Проверить выбор исходящего интерфейса, состояние гостевой NIC и firewall |
| LAN работает, Tailscale нет | tailscale status/version, маршрут и политика tailnet | Отделить регистрацию/одобрение route от качества прямого UDP пути |
| Moonlight даёт чёрный экран | Game Mode, Sunshine logs, nets-stream-prepare | Проверить GAMESCOPE_COMPOSITE_FORCE и [Bazzite](bazzite-headless.md) |
| EDID есть, ожидаемых 120 FPS нет | режим Gamescope и настройки Moonlight | 120 Hz EDID не доказывает частоту кадров игры |

## Диагностика Tailscale

По README 27 ноября бинарники на VM103 вручную обновлены с 1.104.1 до 1.104.7 при сохранении identity и procd. Это описание локального изменения, а не рекомендация актуальной версии upstream. Проверять `tailscale version`; переустановка apk/прошивки может вернуть пакетный бинарник.

Периодические зависания остаются незакрытым вопросом. В `artifacts/tailscale-diagnostics/` есть сбор сетевого состояния и эксперименты. Поздний артефакт фиксирует временное отключение TX checksum на ens19 с таймером возврата на 30 минут; подтверждения постоянного исправления нет. Не переносить временный offload-эксперимент в базовую конфигурацию по одному этому файлу.

Сырые логи могут содержать адреса и идентификаторы устройств. Для публикации готовить краткое обезличенное описание симптома, времени, воспроизводимости и результата; исходные capture/дампы не прикладывать автоматически.

Источники: `tests/verify.sh`, `hypervisor/files/nets-uplink-monitor`, `openwrt/wifi-client.sh`, `openwrt/add-network.sh`, локальный README и `artifacts/tailscale-diagnostics/post-update-20261127T093838Z/bazzite-offload-test-start.txt`.
