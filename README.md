# pi-native-rendering

Навык-методика встроенного рендеринга pi: mermaid-схемы, LaTeX-формулы, GFM-таблицы,
инлайн-картинки и кликабельные ссылки (OSC 8).

Главное: ссылка на файл-отчёт должна быть `[report.html](<file:///абсолютный/путь>)` —
голый/относительный путь не кликабелен. Угловые скобки обязательны при пробелах в пути.

## Скриншоты

Живой рендер pi в терминале (ghostty, 4K) — агент рисует сам, ничего запускать не нужно.

**Формула (LaTeX)** — XIRR и метод Ньютона, `$$`-блоки на отдельных строках:

![Формула XIRR в pi: сумма, дроби, метод Ньютона](docs/formula-xirr.webp)

**Sequence-диаграмма** — спор двух ролей через `subagent`, два раунда и синтез:

![Sequence-диаграмма спора ролей](docs/sequence.webp)

**Flowchart** — схема решения с ромбами, цветами и пунктирными рёбрами:

![Flowchart ребалансировки](docs/flowchart.webp)

**Картинка PNG инлайн** — matplotlib-диаграмма по абсолютному `file://`-пути:

![Pie PNG, отрендеренный инлайн](docs/pie-png.webp)

**Mermaid-pie в TUI** — блоки с легендой и процентами:

![Mermaid-pie: блоки и легенда](docs/pie-tui.webp)

**SVG-картинка** — pi голый SVG не показывает; SVG конвертируется в PNG и рендерится инлайн, файл по кликабельной ссылке:

![Mindmap спора: SVG сконвертирован в PNG](docs/svg-mindmap.webp)

## Установка

```bash
ln -s /path/to/pi-native-rendering /path/to/project/.agents/skills/pi-native-rendering
```

## Тесты

```bash
php tests/run.php
```

## Лицензия

MIT