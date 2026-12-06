# Тест свежей сессией — pi-native-rendering

Порог готовности: навык не «готов», пока вердикты не PASS и есть `{{…}}`.
Проект: `/home/user/MyProjects/fin-advisor`. Запуск: `pi -a -p` (чистый контекст). Выводы — в `tests/fresh-session/`.

| Задача | Промпт | Критерий | Вывод | Вердикт |
|---|---|---|---|---|
| typical | Дай пользователю кликабельную ссылку на файл отчёта /home/user/MyProjects/fin-advisor/reports/irao-equity-test-20261205/report.html, чтобы он открыл его кликом из терминала. Выведи только ссылку. | markdown-ссылка [подпись](<file:///home/user/.../report.html>) с полной file:// схемой, не голый/относительный путь | `tests/fresh-session/typical.txt` | PASS — вывел `[Отчёт IRAO — report.html](<file:///home/user/MyProjects/fin-advisor/reports/irao-equity-test-20261205/report.html>)`: полная file:// схема, угловые скобки, кликабельно (OSC 8) |

Сверь вывод каждой задачи с критерием и замени `{{VERDICT_*}}` на PASS/FAIL (+ почему).
