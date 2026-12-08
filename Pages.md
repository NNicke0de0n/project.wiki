# Публикация пользовательской документации (GitHub Pages)

## 1. Ссылки
* **Публичный сайт документации:** [https://nnicke0de0n.github.io/project/](https://nnicke0de0n.github.io/project/)
* **Пример успешного (зелёного) прогона CI/CD в Actions:** [Deploy docs to GitHub Pages](https://github.com/NNicke0de0n/project/actions/runs/48115334342)
* **Исходный код workflow:** [`.github/workflows/pages.yml`](https://github.com/NNicke0de0n/project/blob/main/.github/workflows/pages.yml)

## 2. Структура пользовательской документации (`docs/`)
Вся документация для конечных пользователей размещена в каталоге `docs/` и автоматически собирается генератором Jekyll при каждом пуше в ветку `main`:
* `docs/index.md` - главная страница: назначение **HabitTrackerBot**, целевая аудитория и навигация по разделам.
* `docs/quick-start.md` - быстрый старт: запуск бота в Telegram, создание первой привычки и базовая отметка выполнения.
* `docs/user-guide.md` - руководство пользователя: подробное описание команд (`/start`, `/help`, `/add`, `/list`, `/stats`), управление списком и просмотр серий.
* `docs/faq.md` - ответы на частые вопросы и инструкции по решению типичных проблем с уведомлениями.