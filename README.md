# pi-native-rendering

Навык-методика встроенного рендеринга pi: mermaid-схемы, LaTeX-формулы, GFM-таблицы,
инлайн-картинки и кликабельные ссылки (OSC 8).

Главное: ссылка на файл-отчёт должна быть `[подпись](<file:///абсолютный/путь>)` —
голый/относительный путь не кликабелен. Угловые скобки обязательны при пробелах в пути.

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