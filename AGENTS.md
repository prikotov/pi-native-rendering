# AGENTS.md — для ИИ-агентов, разрабатывающих этот репозиторий

## Что это за проект

**pi-native-rendering** — навык-методика встроенного рендеринга pi: mermaid, LaTeX,
GFM-таблицы, инлайн-картинки, кликабельные ссылки (OSC 8). Перенос из task-orchestrator.

Файлы: `SKILL.md` (методика), `README.md`, `AGENTS.md`, `CHANGELOG.md`,
`tests/docs/skill-md.php` (структура), `tests/fresh-session.md` (порог готовности).

Навык локальный: симлинк в `.agents/skills/`. Публикация — по запросу. Имя без `-core`
(методика рендеринга, не ядро данных). Скриптов нет — guidance по выводу контента.

## Правила развития

- Изменение SKILL.md → hash (`skill-creator/scripts/hash.php --write`), version/updated, CHANGELOG.
- **Порог готовности: тест свежей сессией** (`skill-creator/scripts/test-session.php`),
  `tests/fresh-session.md` без `{{…}}` и с PASS.
- `description` — routing этого навыка (≤1024), без имён других навыков.
- Правила кликабельности (OSC 8, file://, угловые скобки) — ядро навыка; не ослаблять.
- Guardrails: не слать диаграммы во внешние рендер-сервисы; не линковать /tmp в документацию.