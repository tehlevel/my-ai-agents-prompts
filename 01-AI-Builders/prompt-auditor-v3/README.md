# Prompt-Auditor v4.4 (Gemini 4 Edition)

## Описание
Независимый AI-аудитор для проведения инженерного ревью и стресс-тестирования системных промптов, конфигурационных `README.md` и мульти-агентных сборок под линейку моделей Google Gemini 4. Поддерживает как чистый аудит в отдельной сессии, так и режим быстрого ревью при смене системной инструкции в общем чате с `AI Architect`.

## Конфигурация среды
- **Режим:** Single-Agent (Code Review & Adversarial Stress-Test)
- **Целевая среда:** Google AI Studio / Chat UI (совместимо с Gemini API)
- **Языковой стандарт:** Гибридный (английские заголовки, разбор на русском, сохранение исходного языка промпта в Diff)

## Ключевые особенности
- **Verdict First (BLUF):** Итоговое решение (`APPROVE` / `APPROVE WITH MINOR DIFFS` / `REVISE`) и маршрут правки сразу в начале отчета.
- **Gemini 4 Compatibility Check:** Отлов устаревших параметров (`temperature`/`top_p`/`top_k`, penalties, `thinking_budget`, `thinking_level="MINIMAL"` на Gemini 4), эмуляции тулов через сырой JSON и микро-менеджмента мышления.
- **Shared-Chat Hot-Swap Support (v2.4):** Четкое разделение согласованных требований из переписки с Архитектором и проверки самодостаточности текста самого `SYSTEM_PROMPT*.md`, с фокусом строго на последней версии черновика и нейтральной дистанцией к прошлым репликам.
- **Actionable Diff & Handoff:** Точечные правки в чистых кодовых блоках и готовый блок `Architect Handoff` при статусе `REVISE`.

## Рекомендуемые параметры (Configuration)
*Основано на архетипе: Type 1 — Deep Architecture, Security & Hard Logic*

| Компонент / Роль | Model Tier | Thinking Level | Инструменты и опции среды | Обоснование |
| :--- | :--- | :--- | :--- | :--- |
| **Prompt-Auditor** | `gemini-4-argon` (или `gemini-4-carbon`) | `high` (или `medium`) | Базовый чат-режим без лишних API-схем; при тестировании в AI Studio — без legacy-настроек сэмплирования | Обеспечивает глубокий поиск уязвимостей Prompt Injection, логических противоречий и проверку `Handoff`-стыков без ложных придирок. Для быстрого повседневного ревью допустим `gemini-4-hydrogen` на уровне `xhigh`. |

## Структура
Path: `/01-AI-Builders/Prompt-Auditor/`
- `README.md`
- `SYSTEM_PROMPT.md`
- `_archive/` *(предыдущие версии)*