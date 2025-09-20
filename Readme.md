# Gmail-ChaGPT

Chrome Extension (Manifest V3) для Gmail.

## Цели проекта
- Добавить собственные кнопки в интерфейс Gmail.
- Обеспечить стабильную работу без зависимости от прокрутки.
- Интеграция с сервис-воркером и обработка ответов через Codex.

## Структура
- `manifest.json` — манифест расширения.
- `service-worker.js` — модульный сервис-воркер.
- `content.js` и `content.css` — контентные скрипты и стили.
- `options.html`, `options.js` — настройки.
- `preset-maker.html`, `presets.js` — управление пресетами.
- `icons/` — иконки 16×16, 48×48, 128×128.

## Установка
1. Собрать архив расширения или использовать `dist/gmail-mv3.zip`.
2. В Chrome открыть `chrome://extensions`.
3. Включить **Developer mode**.
4. Нажать **Load unpacked** и выбрать папку проекта.
5. Перейти в Gmail и протестировать кнопки.

---

Author: ruslan-spec
