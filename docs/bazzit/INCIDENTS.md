# Сохранённые инциденты и границы выводов

Дата аудита: 28 ноября 2026. Это разбор локальных доказательств, без нового
опроса VM/хоста и без повторной проверки внешних исторических ссылок.

## GPU не инициализируется — 1 ноября

Источник: `bazzit/diagnostics/gpu-2026-11-01/README.md` и соседние kernel/systemd/PCI
материалы. На kernel 7.2.11-ogc4.1.fc44 amdgpu вызывает kernel BUG
`gmc_v9_0_get_vm_pde`, `gmc_v9_0.c:1024` во время GPU init.
PCI присутствует, DRM у устройства отсутствует, Gamescope/KWin не могут
использовать GPU. Это установленный симптом; инициирующая причина не доказана.

Нужны host QEMU/libvirt и VFIO/reset/IOMMU записи того же запуска, а также
guest kernel log успешного холодного старта. В отчёте 8 ноября GPU уже работал
перед suspend; нельзя переносить отказ 1 ноября на все последующие запуски.

## Пробуждение DualSense — 8 ноября

Источник: `bazzit/diagnostics/bluetooth-wake-2026-11-08/README.md`. Гость
предоставлял только s2idle; включение wakeup на USB/PCI ancestors не позволило
проснуться от PS в двух пользовательских тестах. После возврата Bluetooth
подключался; в логах есть HCI/parent-sleep предупреждения.

Описанное в отчёте маскирование PME в upstream VFIO — гипотеза объяснения,
а не измерение установленного host kernel. Нужны guest/host PM capabilities
и QEMU runstate во время сна. Рабочий способ через один адаптер не подтверждён.
Host-настройки в том расследовании не менялись.

## Мерцание и Android media — 27 ноября

Источник: `remote/diagnostics-20261127/repairs.txt`,
`flicker-measurements.json`, `remote-bindings/summary.txt`.

| Проба | Всего кадров | Чёрных |
|---|---:|---:|
| До изменения | 10 | 5 |
| Linear scaling | 75 | 30 |
| Повторный linear | 60 | 20 |
| Android internal navigation capture | 20 | 0 |
| Disable direct scanout | 60 | 0 |
| Повторная проба без direct scanout | 58 | 0 |

Проба `flicker-frame-rate-restored` содержит 0 кадров и не является успешным
тестом. Внутренний Android capture без black frames при сбоях Gamescope
указывал на внешний display path. Linear scaling не помог; фильтр 2 возвращён.
В launcher передано `WLR_SCENE_DISABLE_DIRECT_SCANOUT=1`, X11 и 1422×800
сохранены; после перезапуска подтверждено окружение Cage. Пользователь подтвердил
результат. Частота Gamescope осталась 60 Hz; длинный playback не проверен.

Metro TV не получал YouTube stream (signature/403/expire errors). Рядом
установлен Metrolist; звук в нём подтверждён. Данные Metro TV не удалялись.
Stremio обновлён 1.12.1 → 1.13.0 после ANR в MPV nativeCommand; длительное
восстановление после idle не тестировалось. Версии — из локального отчёта,
не заявление о последних upstream релизах.

## Двойные кнопки пульта — 27 ноября

Android видел remapper gamepad и виртуальный Xbox от Steam. TV layout исправлял
первый, но второй продолжал посылать BUTTON_Y и дублировал OK. В отчёте итоговое
решение — Disable Steam Input только для Android TV, без глобальной смены mappings.

`final-player-checks.json` подтверждает PLAYING → PAUSED → PLAYING по OK;
состояние PLAYING после первого Back само по себе не доказывает выход.
Последовательность скрытия controls и выхода со следующего Back описана
в `summary.txt` и сопровождается снимками; fresh физический тест при аудите
не выполнялся. Временный keyboard Back experiment отменён.
