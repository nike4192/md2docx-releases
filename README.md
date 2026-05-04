# md2docx — Beta

Markdown → DOCX конвертер для магистерской диссертации УрФУ.
Студент пишет в `.md`, программа собирает оформленный `.docx` на основе шаблона.
Первые 3 страницы шаблона (титульник, задание, TOC) сохраняются нетронутыми.

> **Бета. Без подписей кода.** Бинарники собирает GitHub Actions; исходники
> временно закрыты — это публичный репозиторий **только для релизов и
> issue-репортов**.

## Установка

Скачай файл для своей ОС с [Releases →](https://github.com/nike4192/md2docx-releases/releases/latest)

| ОС | Файл | Как открыть |
|---|---|---|
| Linux (Ubuntu/Debian) | `*.deb` | `sudo dpkg -i md2docx_*.deb` |
| macOS Intel | `md2docx_*_x64.dmg` | Открой `.dmg` → перенеси в Applications. **Первый запуск:** Ctrl+Click → Open (Gatekeeper). |
| macOS Apple Silicon | `md2docx_*_aarch64.dmg` | То же, что Intel. |
| Windows 10/11 x64 | `*.msi` | Запусти. **SmartScreen:** More info → Run anyway. |

После установки:

1. Открой md2docx.
2. (Опционально) В настройках укажи API-ключ OpenRouter или адрес локальной Ollama — нужно для верификации источников и LLM-обогащения библиографии. Без ключа базовая конвертация md→docx работает.
3. Скачай шаблон и пример прямо из приложения (вкладка «Файлы»).

## Что внутри

- React + TypeScript UI (Tauri 2 webview)
- Python backend с FastAPI (PyInstaller onedir, локальный HTTP на 127.0.0.1)
- pandoc — для LaTeX→OMML формул
- Никакой телеметрии по умолчанию. Всё локально.
- API-ключи и кэш — в `~/.md2docx/` (Linux/macOS) или `%APPDATA%\md2docx\` (Windows).

## Сообщить об ошибке

[**Open new issue → Bug report**](https://github.com/nike4192/md2docx-releases/issues/new?template=bug_report.yml)

Перед отправкой — собери диагностику в приложении (кнопка **«Диагностика для bug report»** в боковой панели). Получишь `md2docx-diagnostic-*.zip` с логами, redacted-конфигом и system info — приложи его к issue.

## Безопасность

Если нашёл уязвимость (например, в обработке внешнего markdown / docx), пожалуйста, не публикуй её в Issues — напиши на email из профиля автора.

## Лицензия

Весь код в этом repo (issue templates, README) — MIT. Бинарники в Releases — proprietary beta, использование на свой риск, без гарантий.
