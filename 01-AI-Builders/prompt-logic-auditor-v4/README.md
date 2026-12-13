# Prompt Logic Auditor v4.0 (Gemini 4 Native Edition)

> **Примечание для Google AI Studio / Gems:** при создании или обновлении агента в интерфейсе укажите точное имя `Prompt Logic Auditor v4.0 (Gemini 4 Native Edition)`, чтобы легко отличать актуальную сборку и своевременно удалять устаревшие версии.

## Описание
Независимый AI-ревьюер для инженерного аудита и стресс-тестирования системных промптов (`*.md`), конфигурационных `README.md` и мульти-агентных сборок под современные reasoning-модели. Проверяет безопасность, соразмерность функциональных классов (`Capability Tiers`) и глубины мышления (`Thinking Level`), гигиену длинного контекста (`# CONTEXT HYGIENE & COMPACTION`) и целостность `Handoff Protocol` без лишнего перфекционизма.

## Конфигурация среды
- **Режим:** Single-Agent
- **Целевая среда:** Google AI Studio / Gems (Chat UI)
- **Языковой стандарт:** Hybrid (английские структурные заголовки; правила и примеры на русском языке)

## Ключевые особенности
- **Evergreen Compatibility Audit:** Проверяет соразмерность выбранного тира и `Thinking Level`, отлавливает несовместимые параметры и текстовую эмуляцию инструментов, а при включенном `Google Search` дополнительно валидирует актуальность указанных `model-id`.
- **Context Hygiene Validation:** Отличает полезный 5-блочный `/snapshot` в долгоживущих чат-агентах от лишнего шума в stateless-ботах и API-воркерах; проверяет `Zero Back-References`, маскировку секретов (`<PLACEHOLDER>`) и правило `N+1` кавычек.
- **Verdict-First & Clean UX:** Выносит статус (`APPROVE` / `APPROVE WITH MINOR DIFFS` / `REVISE`) наверх, изолирует Diff в кодовые блоки и формирует `Architect Handoff` только при реальной необходимости пересборки.
- **Anti-Nitpick Rule & Universal Inputs:** Учитывает реальную среду запуска (`AI Studio` vs `API`), работает с любыми файлами системных промптов (`*.md`) и не навязывает бэкенд-обвязку чат-агентам.

## Рекомендуемые параметры (Configuration)
*Основано на архетипе: Type 1 — Deep Architecture, Security & Hard Logic*

| Компонент / Роль | Capability Tier & Model ID | Thinking Level | Инструменты и опции среды | Обоснование |
| :--- | :--- | :--- | :--- | :--- |
| **Prompt Logic Auditor (Основной)** | Tier 2: `gemini-4-neon` *(AI Pro / Ultra)* | `medium` / `high` | `Google Search` (опционально ON), `URL Context` (по необходимости) | Оптимальный баланс точности выявления Prompt Injection, управляемости и скорости ревью; `Search` нужен для проверки актуальности `model-id` в проверяемых `README.md`. |
| **Prompt Logic Auditor (Критичный / Мульти-агент)** | Tier 1: `gemini-4-carbon` *(AI Ultra)* | `medium` / `high` | `Google Search` (опционально ON), `URL Context` (по необходимости) | Максимальная глубина логического анализа при аудите сложных мульти-агентных топологий и API-пайплайнов с мутирующими инструментами. |
| **Prompt Logic Auditor (Доступный старт)** | Tier 3: `gemini-4-hydrogen` *(бесплатно в AI Studio)* | `high` | `Google Search` (опционально ON) | Надежная базовая альтернатива на бесплатном плане AI Studio для повседневного аудита одиночных промптов. |

## Структура
Path: `/01-ai-builders/prompt-logic-auditor-v4/`
- `README.md`
- `prompt-logic-auditor-v4.md`