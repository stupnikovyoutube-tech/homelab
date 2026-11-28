# Проверки, доказательства и ограничения

Аудит документации: 28 ноября 2026. Сетевые испытания ниже — сохранённые результаты предыдущих работ, а не новый прогон на рабочей системе.

## Что подтверждают материалы

| Проверка | Результат по источникам | Источник в рабочей копии | Граница вывода |
|---|---|---|---|
| OpenWrt, DHCP/DNS/NAT | VM103 работает, интернет/DNS отвечают | `artifacts/migration/final-verify.txt` | Исторический снимок, RAM там ещё 2048 MiB |
| Внешний доступ к сервисам | Proxmox HTTP 200, Sunshine HTTP 401 по обоим uplink | `artifacts/migration/final-external-check.txt` | 401 ожидает авторизацию; не тест игрового стрима |
| Отключение кабеля | Wi-Fi default, интернет/Tailscale доступны, внутренний Bazzite IP сохранён | `artifacts/migration/final-failover.log` | Конец этого лога ещё показывает Wi-Fi default после возврата host DHCP; возврат Ethernet отдельно заявлен в README |
| VLAN80 | DHCP в 10.77.80.0/24, внутренние узлы и интернет доступны | `artifacts/migration/vlan-dhcp.txt` | Исторический lease-файл содержит также старые DNS; окончательная запись выдаёт 10.77.80.1 |
| Виртуальный NAT throughput | TCP примерно 18.0/19.3 Gbit/s, UDP 200 Mbit/s без потерь | `artifacts/migration/final-throughput.txt`, `artifacts/benchmarks-final/` | Внутри гипервизора; не физический Ethernet/Wi-Fi/Tailscale |
| Частичное воспроизведение | create/configure на VM108; повторные apply/install на рабочем хосте | README, `artifacts/reproduction-*`, `artifacts/migration/final-*-*.log` | Не полный fresh deploy |
| Headless 1080p120 | EDID, режим Gamescope 120 Hz, сервисы и hook | `artifacts/display/final-check.txt`, `verified-state.txt` | FPS игры не измерялся |
| Физический монитор | Ветви fallback проверены моделью sysfs | `tests/test-headless-policy.py` | Реальный hotplug монитора не испытывался |
| Изображение Moonlight | Подтверждено пользователем в существующем документе | `docs/bazzite-headless.md` | Нет отдельного длительного нагрузочного теста Mac |

## Что можно проверять локально

```sh
python3 tests/test-headless-policy.py
```

Тест проверяет EDID checksum/1080p120 и решения fallback в временном sysfs-каталоге. Не требует подключения к Proxmox и не доказывает работоспособность физического GPU.

## Какие тесты требуют стенда

| Сценарий | Назначение | Побочные эффекты / условия |
|---|---|---|
| `tests/verify.sh` | Состояние OpenWrt, интернет, DNS, LuCI | SSH к роутеру, root-доступ к qm; допускает неавторизованный Tailscale |
| `tests/final-failover.sh` | Проверка потери кабеля | Отключает Ethernet; restore timer 60 s + trap, фиксированные VM/IP/интерфейсы |
| `tests/vlan-dhcp.sh` | DHCP и связность VLAN80 | Требует заранее созданной сети nets_test80; создаёт namespace/veth/DHCP lease; сам сеть роутера не удаляет |
| `tests/routing-throughput.sh` | Виртуальный NAT/firewall | Создаёт namespace/veth и iperf server; нужен распакованный iperf3 и свободный CLIENT_IP |
| `tests/wifi-physical-failover.sh` | Историческое переключение | Старый transit/VM101; не применять к final без адаптации |
| `tests/relayd/*` | Исторический стенд VM109 | Меняет NIC VM103, временные мосты, маршруты и services; cleanup может удалять VM109 |

Ни один изменяющий сеть тест не запускается автоматически при правках документации. Даже restore timer не заменяет независимую консоль.

## Открытые проверки

- Полное развёртывание на чистом хосте и восстановление backup на отдельном стенде.
- Переезд на другую upstream-сеть/AP, длительный relayd idle/reconnect и ограничения AP.
- Доступность интернета при сохранённом carrier: требуется отдельный дизайн health-check/multi-WAN.
- Периодические зависания Tailscale после обновления: причина и устойчивое устранение не подтверждены.
- Реальный hotplug монитора, длительный игровой стрим и фактические 120 FPS.
- Изоляция VLAN, несколько площадок, IPAM и автоматическая публикация subnet routes.

При новой проверке записывать дату, профиль/версию, выполненную команду, ожидание, результат, побочные эффекты и расположение закрытых доказательств. В GitHub issue переносить только обезличенное резюме.
