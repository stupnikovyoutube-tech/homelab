# Архитектура nets

Статус: реализованный профиль по исходникам и сохранённым проверкам. Проверка документации: 28 ноября 2026.

## Ответственность компонентов

OpenWrt VM103 владеет внутренним DHCP, DNS, шлюзами, firewall, NAT и Tailscale. Proxmox предоставляет виртуализацию, мосты, VLAN и передачу PCI Wi-Fi в роутер. Bazzite VM102 предоставляет Game Mode и Sunshine. Исходный интернет-роутер выдаёт внешние DHCP-адреса; его настройки проект не меняет.

```mermaid
flowchart TD
  U[Исходный интернет-роутер] -->|Ethernet: nic0| W[Proxmox: vmbr0]
  U -->|Wi-Fi STA: MT7921 PCI passthrough| R[OpenWrt VM103]
  W -->|net0 / eth0 WAN, metric 10| R
  R -->|eth2 / relayd, только внешний IPv4| X[Proxmox: vmbr104]
  R -->|net1 / eth1, trunk| L[Proxmox: vnet77, VLAN-aware]
  L --> P[Proxmox: внутренний IP]
  L --> B[Bazzite VM102: net1]
  W -->|внешний проводной DHCP: net0| B
  X -->|внешний Wi-Fi DHCP: net2| B
  X --> PW[Proxmox: внешний Wi-Fi DHCP]
  W --> PE[Proxmox: внешний проводной DHCP]
  R --> T[Tailscale subnet router]
```

## Адресный план текущего профиля

| Назначение | Значение | Как назначается |
|---|---|---|
| Внутренняя сеть | `10.77.77.0/24` | Профиль площадки |
| OpenWrt LAN | `10.77.77.1` | Статически в OpenWrt |
| Proxmox LAN | `10.77.77.2` | Статически на vnet77 |
| Bazzite LAN | `10.77.77.102` | DHCP; постоянство зависит от резервации MAC/IP |
| Внешний Ethernet | `vmbr0` | Upstream DHCP |
| Внешний Wi-Fi | `vmbr104` | Upstream DHCP через relayd |
| Служебный сегмент relayd | `10.77.252.1/24` на eth2 | Служебный адрес OpenWrt, не шлюз LAN |
| Аварийный Proxmox | `169.254.77.2/16` на vmbr0 | Статически, независимо от VM103 |
| Локальное DNS-имя | `pve.home.arpa` | DNS OpenWrt → `10.77.77.2` |

Upstream-подсеть и адреса из DHCP могут изменяться. Диапазон LAN DHCP: start=100, limit=100, lease=12h. Без файла резерваций fresh deploy не гарантирует Bazzite именно `.102`.

## Маршрутизация и переключение

Основной шлюз и DNS Proxmox/Bazzite — внутренний OpenWrt. У OpenWrt проводной WAN имеет metric 10, WWAN — 100. На Proxmox `nets-uplink-monitor` примерно раз в 3 секунды читает carrier `nic0`, включает/останавливает проводной DHCP хоста и передаёт состояние виртуальным NIC работающих ВМ на `vmbr0` через QEMU monitor. Поэтому потеря физического кабеля становится видимой гостям.

Ответы с внешних IP возвращаются через соответствующий uplink. На Proxmox DHCP helper создаёт таблицы 100/104 и правила 10280/10290. На Bazzite NetworkManager хранит маршруты внешних профилей в таблицах 100/104, dispatcher добавляет source rules 1100/1104. ARP `ignore=1`, `announce=2` ограничивают ответы нужным интерфейсом; у Bazzite `rp_filter=2`.

Монитор получает от `nets-relay-refresh` сигнатуру Wi-Fi сети: подсеть, адрес, DHCP server, AP. При изменении перезапускает Wi-Fi DHCP хоста и кратко переключает NIC других работающих ВМ на `vmbr104`, чтобы они обновили аренды. Это не проверка доступности интернета у провайдера; при сохранённом carrier отказ upstream не обнаруживается.

## VLAN и границы доступа

OpenWrt eth1 подключён к VLAN-aware `vnet77`; новые /24 создаются на `eth1.VLAN`. `add-network.sh` добавляет их в общую LAN firewall zone, поэтому изоляции между ними по умолчанию нет. Для изоляции требуется отдельная zone с явными разрешениями.

`vmbr104` служит только внешнему Wi-Fi; локальный DHCP-сервер на `outside` отключён. Ethernet и Wi-Fi не объединяются в один прозрачный uplink bridge. relayd реализует IPv4 pseudo-bridge, зависит от ограничений AP и не обеспечивает внешний IPv6.

Tailscale публикует внутреннюю сеть отдельно от создания VLAN. Одобрение subnet routes, политика доступа и настройки принимающих клиентов необходимы; автоматического IPAM или публикации новых сетей нет. Свежая регистрация и миграция старой identity — разные процедуры.

## Ресурсы и загрузка

| VM | vCPU | RAM MiB | cpuunits | Порядок старта |
|---|---:|---:|---:|---|
| 103 OpenWrt | 4 | 1536 | 2048 | 1 |
| 102 Bazzite | 8 | 9216 | 1024 | 2 |

Balloon отключён. Около 3 GiB остаётся хосту; cpuunits задаёт вес при конкуренции. VM100/101/104–107 сохранены, автозапуск выключен. Старый отчёт `artifacts/migration/final-verify.txt` ещё содержит 2048 MiB для VM103; актуальный профиль 1536 MiB задан в `config.env`, `resources-gaming.sh` и позднем README.

Источники в рабочей копии: `openwrt/router-configure.sh`, `openwrt/files/nets-relay-refresh`, `hypervisor/files/nets-uplink-monitor`, `hypervisor/files/nets-dhclient`, `bazzite/configure-offline.py`, `bazzite/90-nets-source-routing`, `hypervisor/resources-gaming.sh`.
