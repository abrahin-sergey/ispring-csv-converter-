---
name: convert-win1251
description: "Перекодирует CSV из UTF-8 в windows-1251"
---
# Когда использовать
После успешной валидации.

# Шаги
1. Проверь наличие `work/questions_utf8.csv`.
2. Выполни `iconv -f UTF-8 -t WINDOWS-1251 work/questions_utf8.csv > exports/questions_win1251.csv`.
3. Проверь, что файл не пустой.
4. Верни путь к финальному файлу.