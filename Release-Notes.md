# Release Notes

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

## 55.0.28 — финальный архив проверен локально

[Изменения, SHA-256, состав и результаты проверок](Release-v55.0.28). GitHub Release пока остаётся черновиком; ZIP на GitHub не загружен.

## Производительность Basic

- изолированные рабочие контексты выполнения;
- подготовленный кэш исходного текста;
- кооперативная передача управления;
- ограниченная работа на игровом потоке;
- уменьшение кратковременного зависания клиента при запуске Basic-макроса.

## Полная инициализация файла

Открытие и изменение документа запускает анализ всего текста. `SUB Main()`, процедуры, функции, параметры и Problems доступны без прокрутки до конца файла.

## Редакторы макросов

Редакторы Basic Example и связанных действий используют читаемый тёмный фон, светлый текст, заметный caret и нормальное выделение.

## AutoLoad и макросы

- выбор AutoLoad-файла в Basic IDE;
- сохранение выбора отдельно для персонажа;
- действие **Basic Auto Load**;
- **Basic Example** как полный `SUB Main()` в профиле макросов;
- новые скрипты IDE сохраняются в `Autoload\Scripts`.

## Состав сборки

- `Project_Manager`, `Project_Full`, `Project_Client` — исходники;
- `Manager`, `Full_Client`, `Client` — готовые программы;
- `SOURCE_MANIFEST.json`, `MANAGER_MANIFEST.json` и `START-HERE.txt` — манифесты и инструкция.

Локальный отчёт `FINAL_VERIFICATION.json` сохранён рядом с финальным ZIP. Общие сведения о проверках: [Тестирование и проверка](Testing-and-Verification).
