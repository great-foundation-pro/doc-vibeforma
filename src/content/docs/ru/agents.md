---
title: ИИ-агенты и интеграции
description: Подключить локального агента или харнесс к VibeForma — обнаружение через location.json, CLI поверх именованного канала, OpenAI-совместимый endpoint и API задач.
---

VibeForma рассчитана на вызов из другой локальной программы: редактора, скрипта, кодинг-агента или FormaMind. Интеграция остаётся на этом компьютере, не требует облачного аккаунта и не открывает сетевой порт, пока вы не включите локальный API.

Есть три поверхности — в том порядке, в котором их стоит пробовать:

| Поверхность | Нужен порт | Нужен токен | Для чего |
|---|---|---|---|
| CLI поверх именованного канала | Нет | Нет | Всё, что умеет запускать процесс |
| Локальный HTTP API | Да, loopback | Да | HTTP-клиенты и OpenAI-совместимый код |
| MCP-сервер `mcp.cmd` | Через локальный HTTP API | Да (берёт `config.json`) | MCP-клиенты: Claude Code, Cursor, Forma Mind |
| Файлы на диске | Нет | Нет | Чтение готовых расшифровок |

## Обнаружение: location.json

Сервис публикует `%LOCALAPPDATA%\VibeForma\location.json`, чтобы харнессу не приходилось угадывать папку установки. Файл пишется атомарно и не содержит секретов.

```json
{
  "schema": 2,
  "app": "vibeforma",
  "version": "0.5.18",
  "launcher": "C:\\Users\\you\\AppData\\Local\\VibeForma\\run.cmd",
  "python": "C:\\Users\\you\\AppData\\Local\\VibeForma\\.venv\\Scripts\\python.exe",
  "entry": "C:\\Users\\you\\AppData\\Local\\VibeForma\\main.py",
  "install_dir": "C:\\Users\\you\\AppData\\Local\\VibeForma",
  "config": "C:\\Users\\you\\AppData\\Local\\VibeForma\\config.json",
  "app_dir": "C:\\Users\\you\\AppData\\Local\\VibeForma",
  "pid": 12345,
  "updated": 1795312800,
  "file_mode": true,
  "formats": ["txt", "json", "srt", "vtt"],
  "languages": ["en", "ru"],
  "max_file_mb": 4096,
  "max_file_s": 21600,
  "max_sync_s": 900,
  "pipe": "\\\\.\\pipe\\VibeForma-you",
  "port": 8787,
  "api": "on",
  "base_url": "http://127.0.0.1:8787/v1",
  "active_engine": "whisper",
  "active_model": "large-v3-turbo",
  "engines": [
    {"id": "whisper", "label": "Whisper", "default_model": "large-v3-turbo", "path": "/whisper/v1", "base_url": "http://127.0.0.1:8787/whisper/v1"},
    {"id": "gigaam", "label": "GigaAM (RU/EN)", "default_model": "v4_rnnt", "path": "/gigaam/v1", "base_url": "http://127.0.0.1:8787/gigaam/v1"}
  ]
}
```

| Поле | Значение |
|---|---|
| `schema` | Схема файла; `2` добавляет поля файлового режима |
| `version` | Версия продукта |
| `launcher`, `python`, `entry` | Три способа запустить приложение |
| `config`, `app_dir`, `install_dir` | Пути, которые могут понадобиться харнессу |
| `pid`, `updated` | Процесс, записавший файл, и метка времени Unix |
| `file_mode` | `true`, когда именованный канал слушает; `false`, пока сервис загружается |
| `formats`, `languages` | Что принимает запущенная сборка |
| `max_file_mb`, `max_file_s`, `max_sync_s` | Действующие лимиты |
| `pipe` | Только когда канал слушает |
| `port`, `api` | Когда локальный API включён; `api` — `on`, `off` или `error` |
| `base_url` | Общая точка входа, `http://127.0.0.1:<port>/v1`, при `api: "on"` |
| `active_engine`, `active_model` | Движок и модель, с которыми работает каждый запрос, — справка, а не выбор |
| `engines[]` | Движки, которые могут ответить сейчас: `id`, `label`, `model`, `models[]`, `default_model`, `path`, `base_url`, `languages`, `formats`, `word_timestamps`, `prompt`, `temperature`, `clip_timestamps`, `jobs`. `path` — собственный вход движка (`/whisper/v1`, `/gigaam/v1`); `models[]` сообщает, что установлено, а не что можно выбрать запросом |

Записи `engines[]` в примере сокращены; харнесс читает их как справку о текущей конфигурации. Запрос никогда не выбирает движок или модель: и то и другое берётся из `config.json`, а запрос, назвавший их, отклоняется по имени.

Харнесс, не нашедший файл location, может вызвать `GET /capabilities` — тот повторяет те же факты по HTTP, включая `base_url`, `active_engine`, `active_model` и `engines[]`.

## Именованный канал

CLI общается с запущенным сервисом через `\\.\pipe\VibeForma-<user>`, созданный с DACL только для владельца. Ни порта, ни токена, ни сети. Это рекомендуемая поверхность для агента, который умеет запускать процесс.

```powershell
.\run.cmd --status
.\run.cmd --transcribe "D:\audio\interview.m4a" --format json --json
.\run.cmd --transcribe-folder "D:\audio\batch" --recursive --json
.\run.cmd --cancel-batch
```

| Флаг | Ответ |
|---|---|
| `--transcribe` | Прогресс в stderr, путь результата или JSON-объект в stdout |
| `--prompt <text>` | Начальный промпт задания, до 1024 знаков; без него берётся пресет из конфигурации |
| `--words` | Запросить таймкоды слов |
| `--clip <ranges>` | Расшифровать только названные диапазоны, например `12.5,30` |
| `--transcribe-folder` | JSON-сводка пакета в stdout |
| `--cancel-batch [<id>]` | Останавливает все незавершённые пакеты или названный |
| `--status` | Состояние сервиса в JSON |

Коды выхода: `0` успех, `1` ошибка сервиса или задачи, `2` плохие аргументы, `3` отмена, `4` в папке нечего расшифровывать. Пока модель загружается, вызов отвечает `the model is loading` и выходит с кодом `1`; повторите позже.

CLI обрабатывает файлы на активном движке: `--words` и `--clip` соблюдаются на обоих движках, `--prompt` остаётся за Whisper, а задача GigaAM сообщает о промпте в `warnings[]` как о недоступном, а не выдумывает его.

## OpenAI-совместимый endpoint

Когда локальный API включён, `POST /v1/audio/transcriptions` принимает multipart-форму с полями OpenAI:

| Поле | Значение |
|---|---|
| `file` | Аудио или видео; обязательно |
| `model` | Отклоняется с `400 model_not_selectable`: модель — настройка |
| `engine` | Отклоняется с `400 engine_not_selectable`: движок — настройка |
| `language` | Язык распознавания, например `ru` |
| `response_format` | `json`, `text`, `srt`, `vtt` или `verbose_json` |
| `prompt` | Начальный промпт, до 1024 знаков |
| `temperature` | Температура сэмплирования |
| `word_timestamps` | Запросить пословные таймкоды; принимается и написание OpenAI `timestamp_granularities[]=word` |
| `clip_timestamps` | Расшифровать только названные диапазоны, например `12.5,30` |

Аутентификация — `Authorization: Bearer <token>` или `X-VibeForma-Token: <token>`. Один слушатель публикует три входа: `/v1` отвечает движком диктовки из настроек, `/whisper/v1` — всегда Whisper, `/gigaam/v1` — всегда GigaAM; модель — настройка на всех трёх, поэтому модель в пути (`/whisper/<model>/v1`, `/gigaam/<model>/v1`) получает `400 model_not_selectable`. Вход никогда не начинает скачивание и не подменяет движок: недоступный движок на `/v1` и отсутствующий или ещё не готовый закреплённый движок отвечают именованным `409 engine_unavailable` или `503 engine_loading` с `engine` и `reason`. Загружающийся закреплённый движок не держит диктовку, а `/v1` продолжает отвечать, пока он грузится. Закреплённые входы обслуживают этот файловый endpoint и API задач, но не `/transcribe`.

Whisper принимает все пять форматов ответа; GigaAM принимает `json` и `text`, игнорирует `prompt` и `temperature` и отклоняет `srt`, `vtt`, `verbose_json`, `word_timestamps` и `clip_timestamps` с `400 engine_option_unsupported`.

Endpoint отвечает синхронно, пока файл не длиннее `file_max_sync_s` (по умолчанию 900 с). Более длинный файл получает `413` с `"job_endpoint": "/jobs"`.

`verbose_json` следует форме OpenAI и добавляет чтения движка: `segments[]` несёт `avg_logprob`, `no_speech_prob`, `compression_ratio` и `temperature`, а `words[]` верхнего уровня — `word`, `start`, `end` и `probability`.

## API задач для длинных файлов

| Метод и путь | Что делает |
|---|---|
| `POST /jobs` | Ставит файл в очередь и возвращает id и заголовок `Location`; принимает `prompt`, `word_timestamps` и `clip_timestamps`; поле `model` или `engine` отклоняется по имени |
| `GET /jobs/<id>` | Состояние, прогресс, длительность, число сегментов, движок, модель, предупреждения, выходы и применённые `prompt`, `word_timestamps`, `clip_timestamps` |
| `GET /jobs/<id>/result?format=txt` | Готовая расшифровка в одном из четырёх форматов |
| `DELETE /jobs/<id>` | Отменяет задачу |
| `GET /capabilities` | Форматы, модели, лимиты, канал, лаунчер, `base_url`, `active_engine`, `active_model`, `engines[]` и объявленные `prompt` и `clip_timestamps` |
| `GET /health` | Живое состояние плюс `file_mode`, `jobs_running` и `jobs_queued` |

Задача идёт на движке того входа, куда её поставили: `/jobs` на `/v1` следует активному движку, `/whisper/v1/jobs` ставит на Whisper, `/gigaam/v1/jobs` — на GigaAM, что бы ни было в настройке. На GigaAM файл режется на 30-секундные окна, пословные таймкоды и диапазоны соблюдаются, а задача, запросившая промпт, называет `prompt_unavailable` в `warnings[]` и идёт без него. Задача встаёт на паузу, когда начинается диктовка, и продолжается, когда сервис свободен. HTTP-поверхность отвечает `409`, пока идёт диктовка, поэтому вызывающему стоит повторить запрос, а не соревноваться с микрофоном. Плохой диапазон или промпт длиннее 1024 знаков отклоняется с `400`. Детали и коды статусов — на странице [«Локальный API»](/ru/local-api/).

## MCP-сервер

MCP-клиент запускает `%LOCALAPPDATA%\VibeForma\mcp.cmd` как stdio-сервер:

```json
{
  "mcpServers": {
    "vibeforma": {
      "command": "C:\\Users\\<вы>\\AppData\\Local\\VibeForma\\mcp.cmd"
    }
  }
}
```

Сервер читает `location.json`, чтобы узнать фактический порт, и `config.json`, чтобы взять токен, — ничего не нужно вписывать вручную. Он даёт три инструмента:

| Инструмент | Что делает |
|---|---|
| `vibeforma_capabilities` | Те же факты, что `GET /capabilities` |
| `vibeforma_transcribe_file` | Ставит файл в очередь через `/jobs` и возвращает текст, когда задание готово; принимает `prompt`, `word_timestamps` и `clip_timestamps` |
| `vibeforma_job_status` | Состояние, прогресс и применённый контракт задания в очереди |

Локальный API должен быть включён: без него сервер отвечает понятным отказом. Сам сервис остаётся доступен только на loopback — MCP-сервер не открывает порт и никуда не отправляет токен. В «Настройки → Подключение» показаны адрес, запускатель и готовый блок подключения с кнопками копирования.

## Минимальная интеграция

1. Прочитайте `location.json`.
2. Если `file_mode` — `true` и есть `pipe`, запустите CLI с `--json` и разберите stdout.
3. Иначе, если `api` — `on`, прочитайте `http_token` из `config.json` и вызовите `base_url` с этим токеном.
4. Если `file_mode` — `false`, подождите и повторите: сервис ещё загружает модель.
5. Держите файлы на локальных дисках; сетевые пути отклоняются.

```powershell
$loc = Get-Content "$env:LOCALAPPDATA\VibeForma\location.json" | ConvertFrom-Json
if ($loc.file_mode -and $loc.pipe) {
  & $loc.launcher --transcribe "D:\audio\note.wav" --format txt --json
} elseif ($loc.api -eq "on") {
  $cfg = Get-Content $loc.config | ConvertFrom-Json
  Invoke-RestMethod -Uri ($loc.base_url + "/audio/transcriptions") `
    -Method Post -Headers @{ "X-VibeForma-Token" = $cfg.http_token } `
    -Form @{ file = Get-Item "D:\audio\note.wav"; response_format = "json" }
}
```

## Границы безопасности

- Канал — на пользователя и только для владельца; другая учётная запись не подключится.
- HTTP API слушает только `127.0.0.1` и требует токен на каждом запросе.
- В `location.json` нет секрета; токен остаётся в `config.json`.
- Файловые задачи принимают локальные фиксированные и съёмные диски, но не UNC-ресурсы.
- Ничего не отправляется: распознавание, декодирование и запись расшифровки локальны.

## Что дальше

- [Командная строка](/ru/cli/) — полный контракт флагов и кодов выхода.
- [Локальный API](/ru/local-api/) — endpoints, токен и коды статусов.
- [Транскрибация файлов](/ru/file-transcription/) — очередь, пакеты и лимиты.
- [VibeForma в FormaMind](/ru/formamind/) — продуктовая интеграция, которой служит эта поверхность.
- [Плагин для DeepSeek Harness](/ru/dsh-plugin/) — готовая интеграция: голосовой ввод в чате харнеса.
