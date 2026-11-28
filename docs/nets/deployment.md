# Развёртывание и параметры

Статус: инструкция по существующим сценариям. Полный `deploy-final.sh` с нуля ещё не подтверждён сквозным испытанием.

## Предварительные условия

Команды `hypervisor/` выполняются от root на Proxmox, `openwrt/` — внутри OpenWrt, `bazzite/install-headless.sh` — внутри Bazzite. Изменение сети требует независимой консоли и резервной копии. Не запускать fresh installer поверх рабочего профиля.

Проверенная в журнале платформа: Proxmox VE 9.2.2, OpenWrt 25.12.6 x86/64 ext4. Нужны ifupdown2, ISC dhclient, Python 3, SSH/SCP, сетевые утилиты; `install-final-host.sh` также использует `rg`. `create.sh` проверяет наличие qm, curl, gzip, sha256sum, losetup, mount, sfdisk, e2fsck, resize2fs, openssl, python3, ifup. Нужны рабочий Ethernet-мост `vmbr0`, свободный VMID103, выбранное хранилище и изолированная IOMMU-группа Wi-Fi.

## Карта параметров

| Источник | Параметры | Ограничение |
|---|---|---|
| `config.env` | VMID, VERSION, STORAGE, WAN_BRIDGE, LAN_BRIDGE, LAN_IP, HOST_LAN_IP, PREFIX, NETMASK, CORES, MEMORY, DISK_SIZE | В final-помощниках часть адресов задана прямо в коде |
| `deployment.env` | ROUTER_VMID, INTERNAL_BRIDGE, UPLINK_BRIDGE, EXTERNAL_BRIDGE, WIRED_PORT, LAN_GATEWAY, HOST_INTERNAL, LAN_PREFIX, LAN_NETMASK, RESCUE_ADDRESS, EXTERNAL_MAC, Bazzite_VMID | Не все поля потребляются всеми сценариями; не обещает переносимость |
| Окружение `create.sh`/`configure.sh` | CONFIG_FILE; SSH_PUBLIC_KEY для create | По умолчанию config.env и `/root/.ssh/id_rsa.pub` |
| Окружение deploy | WIFI_PCI | По умолчанию `0000:02:00.0` |
| Закрытый Wi-Fi env | WIFI_SSID, WIFI_PASSWORD; необязательные WIFI_ENCRYPTION, WIFI_RADIO, WIFI_BAND, WIFI_HTMODE, WIFI_BSSID, WIFI_DNS | Файл исполняется через shell source: использовать только доверенный файл |
| Резервации | `config/reservations.csv` → `/root/reservations.csv` | Строки `MAC,IP`, без заголовка |

Смена только env-файлов не переносит проект на другую площадку. Проверить жёстко заданные мосты, VMID, подсети, имя узла Proxmox и MAC в сценариях. Bazzite offline-профили привязаны к трём конкретным MAC.

## Чистый хост: последовательность

1. Убедиться, что адресный план не пересекается с другими площадками и VMID103 свободен. Сохранить исходные настройки хоста.
2. Проверить `config.env`, `deployment.env`, SSH-ключ и PCI/IOMMU. Подготовить файл резерваций, если нужен постоянный адрес гостя.
3. В рабочем каталоге проекта на Proxmox создать приватный Wi-Fi env:

```sh
mkdir -p private
chmod 700 private
cat > private/wifi.env <<'EOF'
WIFI_SSID='your-network'
WIFI_PASSWORD='replace-locally'
WIFI_ENCRYPTION='psk2'
EOF
chmod 600 private/wifi.env
./hypervisor/deploy-final.sh
```

4. Проверить внутренний доступ, оба uplink и DHCP до отключения независимой консоли.
5. Зарегистрировать отдельную Tailscale identity и одобрить маршруты. Настроить NIC и резервирование адресов гостей отдельно.

`deploy-final.sh` проверяет carrier, свободный VMID, наличие private/wifi.env и изоляцию PCI, отказывается передавать активный Wi-Fi хоста. Затем создаёт VM и базовую конфигурацию, добавляет eth2/vmbr104, передаёт PCI, копирует OpenWrt-сценарии, применяет final-профиль/Wi-Fi и устанавливает host services. Полноценного автоматического отката всего процесса нет.

`create.sh` скачивает образ, проверяет SHA256, расширяет ext4, добавляет SSH-ключ и генерирует root-пароль в `private/`. `configure.sh` выполняет базовый `setup.sh`; SSH-аутентификация по паролю отключена. Пароли не переносить в GitHub/Notion.

## Уже созданный роутер

Требуются правильные eth0/eth1/eth2 и скопированный каталог `openwrt` внутри ВМ. Перед повторным применением сделать backup. Изменения перезапускают сеть/firewall.

```sh
# Внутри OpenWrt, из каталога скопированных сценариев
sh setup.sh
sh apply-final.sh
sh wifi-client.sh /root/wifi.env
sh enroll-final.sh
```

На Proxmox после проверки роутера выполнить `./hypervisor/install-final-host.sh`. Он отказывается перезаписывать существующий SDN vnet77, проверяет доступ по SSH, сохраняет настройки в `private/host-install-*`, устанавливает DHCP/helpers, мосты, ARP sysctl, DNS и монитор uplink. Изменяет сетевые настройки хоста через `ifreload -a`.

Fresh `enroll-final.sh` объявляет только `10.77.77.0/24` (либо ROUTES) и не заменяет настройки Running identity. Исторический `tailscale-enroll.sh` задаёт другой набор флагов: accept-routes, отключённый SNAT и netfilter-mode=off. Не подменять им final enrollment без отдельного решения.

## Bazzite

Порядок карт: net0=vmbr0, net1=vnet77, net2=vmbr104. `configure-offline.py --root PATH --backup PATH` запускается из корня проекта при выключенной ВМ и вручную смонтированном корректном OSTree deployment. Сначала сверить MAC с `qm config 102`. Скрипт отключает автоподключение прежних Ethernet-профилей, создаёт три DHCP-профиля, source routing и SELinux labels. Активный deployment автоматически не определяется.

Дисплей, доступ root по ключу и Sunshine описаны в [Bazzite](bazzite-headless.md). Профиль `resources-gaming.sh` применяется только при остановленных перечисленных ВМ; запускать сначала VM103, затем VM102.

Приёмка: [Проверки](validation.md). Резервное копирование: [Восстановление](recovery.md).
