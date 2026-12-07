# Резервная копия установщиков Via Proxy

Архив трёх оригинальных установщиков macOS с nickvels.ru, сохранённых 7 декабря 2026 года. Файлы сохранены побайтно. Каждый содержит оригинальный Mach‑O-релей для Apple Silicon и Intel. В `mac-codex-app.sh` также сохранён вшитый инструмент оформления иконки.

| Скрипт | Назначение |
| --- | --- |
| [mac-codex-app.sh](mac-codex-app.sh) | Codex Desktop |
| [mac-antigravity.sh](mac-antigravity.sh) | Antigravity и Antigravity IDE |
| [mac-desktop.sh](mac-desktop.sh) | Claude Desktop |

## Использование

Клонируйте приватный репозиторий с помощью GitHub CLI:

```bash
gh repo clone leary1337/via-proxy-backup
cd via-proxy-backup
shasum -a 256 -c SHA256SUMS
```

Запустите один из сохранённых скриптов для нужного приложения:

```bash
bash ./mac-codex-app.sh
bash ./mac-antigravity.sh
bash ./mac-desktop.sh
```

Удаление выполняется тем же локальным скриптом с аргументом `off`. Например, `bash ./mac-codex-app.sh off`. Оригинальные подсказки могут всё ещё печатать ссылки на nickvels.ru. Для запуска и удаления используйте файлы из этого архива.

Скрипты запускают вшитый бинарник и используют введённый вами прокси. Скачивание установщика с nickvels.ru при локальном запуске не требуется. Встроенные проверки по-прежнему обращаются к внешним сервисам. Параметры и пароли рабочего прокси в репозиторий не включены.

SHA-256 распакованного релея во всех трёх скриптах — `f92a2b0858056f1e5b45e227d1d5a248ce9e39a0ebdda7ab19e9f18ccdc7e7e5`.
