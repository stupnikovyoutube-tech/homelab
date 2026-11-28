# Проверка документации — 28 ноября 2026

## Выполнено при аудите

- Инвентаризация обычных каталогов локального `projects/`: Bazzit, Remote,
  сторонний VDD checkout, пустой apps.
- Прочитаны исходники, Markdown и итоговые отчёты диагностик. В публичные
  документы перенесены выводы и ограничения, без сырых журналов/скриншотов.
- Python AST: успешно разобраны 44 локальных Python-файла.
- `bash -n`: успешно проверены 12 локальных shell-файлов. Эти проверки
  подтверждают только синтаксис, без установки зависимостей и запуска scripts.
- Проверен Git status/diff VDD: tracked modifications отсутствуют;
  локальный HEAD закреплён, remote не обновлялся.
- Проверены относительные ссылки Markdown и SHA256 всех файлов манифеста.

## Что не выполнялось

Runtime/unit-тесты приложения, GUI, физические кнопки, диктовка, GPU init,
suspend, cold boot, установка игр, сетевой каталог, скачивания и media playback
не запускались. Сохранённые результаты 31 октября, 1/8 ноября и 27 ноября
не являются новыми тестами 28 ноября.

Unit-файл `test_voice.py` сейчас содержит семь тестов. Историческое «5 тестов
проходят» в STATUS нельзя использовать как результат для текущего исходника.
Проверка синтаксиса также не доказывает заявленную upstream совместимость
VDD с Python 3.8 или конкретным драйвером.

## Как перепроверить снимок

Из каталога с локальными проектами:

```bash
python3 - <<'PY'
from pathlib import Path
import hashlib, json
root = Path.cwd()
manifest = json.loads((root / 'homelab/docs/source-manifest.json').read_text())
for item in manifest['files']:
    path = root / item['path']
    assert path.is_file(), item['path']
    assert hashlib.sha256(path.read_bytes()).hexdigest() == item['sha256'], item['path']
print('Source snapshot matches:', len(manifest['files']))
PY
```

При изменении источников несовпадение ожидаемо: обновить выводы и manifest
после проверки. В isolated GitHub clone source-путей нет: манифест служит
указателем происхождения, а не комплектом поставки приложения.

После записи в GitHub сверяются файлы по неизменяемому commit; в Notion
записываются этот commit и ссылки. Статус review/merge фиксируется отдельно
от факта наличия документации в GitHub.
