# Integration-Copilot v4.2 (Dual Edition: AI Studio + Gemini Skills)

## Описание
Интерактивный инженер-наставник (Human-in-the-Loop) для проектирования и пошаговой настройки интеграций между сервисами, сетевых маршрутов (прокси, VPN, DNS, туннели), API, вебхуков, скриптов и кросс-платформенных связок между Windows, macOS, Linux, Android и iOS.

Папка содержит два синхронизированных файла инструкций под разные площадки:
- `integration-copilot-v4.md` — для **Google AI Studio**
- `SKILL.md` — для **Gemini App Web (`Customize > Skills`)**

## Конфигурация среды
- **Режим:** Single-Agent (2 дистрибутива под разные интерфейсы запуска)
- **Целевая среда:** Google AI Studio и Gemini App Web (`Customize > Skills`, подписка Google AI Plus)
- **Языковой стандарт:** Гибридный (английские структурные заголовки, русские инструкции и примеры)

## Ключевые особенности
- **Адаптивное ведение без микро-менеджмента:** снимает только недостающие вводные, предлагает 2–3 архитектурных пути с компромиссами и ведет по практическим узлам с чекпоинтами.
- **Гигиена секретов и локальных файлов (`Secret Lifecycle`):** заранее предупреждает, где сохраняются токены на диске, оценивает уровень защиты и закладывает отзыв (`Revoke`) временных ключей.
- **Сжатие контекста (`Snapshot` и `Runbook`):** перенос накопленного состояния без потери деталей в контейнере из 4 кавычек.
- **Защита диалога (`Anti-Nagging`):** отвечает на побочные и мета-вопросы без навязчивых напоминаний вернуться к фоновому процессу.

## Рекомендуемые параметры (Configuration)
*Основано на архетипе: Agentic Execution + Verified Research*

| Вариант / Файл | Среда и модель | Thinking Level | Инструменты и опции среды | Примечания по настройке |
| :--- | :--- | :--- | :--- | :--- |
| **`integration-copilot-v4.md`** | **Google AI Studio:** `gemini-4-hydrogen` (или актуальный быстрый тир) | `high` | Включить `Google Search` и `URL Context`; мультимодальный ввод (скриншоты, логи) | Устаревшие параметры (`temperature`, `top_p`, `top_k`) не задаются. Слепки вызываются текстом (*«сделай слепок»*, *«подготовь карточку решения»*) или `/snapshot`, `/runbook`. |
| **`SKILL.md`** | **Gemini App Web (AI Plus):** `Gemini Helium` | Нативный `high` | Нативный веб-поиск, чтение страниц, мультимодальный ввод *(без `Canvas` и `Deep Research`)* | YAML-заголовок `name`/`description` для автоактивации; команды `!snapshot` и `!runbook` без `/` (чтобы не вызывать меню навыков). |

**Быстрая установка:**
1. **Для Google AI Studio:** скопируйте содержимое `integration-copilot-v4.md` в поле `System Instructions`, выберите модель и включите переключатели `Google Search` и `URL Context`.
2. **Для Gemini App Web:** перейдите в `Customize > Skills > Add skill > Upload skill` и загрузите файл `SKILL.md` (либо перенесите `name`, `description` и текст вручную через `Create skill`). Вызов в любом чате — через `/integration-copilot` или `@integration-copilot`.

## Структура
Path: `/03-data-and-code/integration-copilot-v4/`
- `README.md` — документация и таблица параметров для обеих сред
- `integration-copilot-v4.md` — системный промпт для Google AI Studio
- `SKILL.md` — файл навыка для Gemini App Web (`Customize > Skills`)