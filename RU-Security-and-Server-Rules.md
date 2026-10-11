[Українська](Security-and-Server-Rules) · [Русский](RU-Security-and-Server-Rules) · [English](EN-Security-and-Server-Rules) · [Deutsch](DE-Security-and-Server-Rules) · [Français](FR-Security-and-Server-Rules) · [Italiano](IT-Security-and-Server-Rules) · [Español](ES-Security-and-Server-Rules) · [繁體中文](ZH-TW-Security-and-Server-Rules) · [日本語](JA-Security-and-Server-Rules) · [한국어](KO-Security-and-Server-Rules)

# Безопасность и правила сервера


## Правила шарда


- прочитайте правила сервера;
- уточните допустимые виды макросов;
- не используйте скрипт, если его законность на шарде неясна;
- учитывайте риск блокировки учётной записи.

## Учётные данные

Никогда не добавляйте в GitHub:

- логин и пароль;
- готовые личные профили;
- settings-файлы без очистки;
- журналы с адресами, serial или именами;
- скрипты с секретами;
- приватные ключи и токены.

Используйте `.gitignore` и проверяйте staged changes перед каждым push.

## Сторонние файлы

Игровые данные Ultima Online и коммерческие шрифты нельзя автоматически считать разрешёнными для распространения. Публикуйте только то, на что у вас есть право, и сохраняйте лицензии сторонних библиотек.

## Проверка бинарных релизов

- публикуйте SHA-256 рядом с ZIP;
- не заменяйте файл релиза без изменения версии;
- храните отчёт тестов;
- собирайте релиз из чистого исходного дерева;
- проверяйте распакованный ZIP, а не только staging-папку.

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [API](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes)
