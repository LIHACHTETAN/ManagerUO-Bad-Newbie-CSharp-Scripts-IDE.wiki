# Установка

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## Требования

- Windows x64;
- распакованный финальный архив сборки;
- легально полученные игровые данные Ultima Online;
- доступ к выбранному игровому серверу.

Готовый клиент собран как NativeAOT-приложение. Устанавливать .NET SDK для его обычного запуска не требуется.

## Установка готового клиента

1. Распакуйте архив в отдельную папку с правом записи.
2. Выберите `client` для полной редакции или `client-without-yoko` для редакции без Yoko.
3. Запустите `ClassicUO.exe`.
4. Укажите путь к каталогу игровых данных, если клиент запросит его.
5. Настройте сервер, порт, учётную запись и профиль обычным способом.

## Проверка архива

Сравните SHA-256 скачанного ZIP со значением в опубликованном рядом файле `.sha256.txt`.

В PowerShell:

```powershell
Get-FileHash .\ClassicUO-BadNewbie-YokoInjection.zip -Algorithm SHA256
```

## Первый запуск Yoko

В полной редакции:

1. откройте настройки **Yoko Injection**;
2. выберите AutoLoad-файл для текущего персонажа;
3. откройте Yoko IDE;
4. создайте или откройте скрипт;
5. запускайте процедуру `SUB Main()` через команду **Run Script**.

Подробнее: [быстрый старт](Scripting-Quick-Start) и [AutoLoad](AutoLoad-and-Macros).

## Обновление

Перед заменой клиента сохраните резервную копию собственных:

- профилей и настроек;
- AutoLoad-файлов;
- `Autoload\Scripts`;
- пользовательских шрифтов.

Не копируйте поверх новой версии старые исполняемые файлы, библиотеки IDE или сгенерированные зависимости: это может вернуть артефакты предыдущей сборки.

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
