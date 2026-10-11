[Українська](Security-and-Server-Rules) · [Русский](RU-Security-and-Server-Rules) · [English](EN-Security-and-Server-Rules) · [Deutsch](DE-Security-and-Server-Rules) · [Français](FR-Security-and-Server-Rules) · [Italiano](IT-Security-and-Server-Rules) · [Español](ES-Security-and-Server-Rules) · [繁體中文](ZH-TW-Security-and-Server-Rules) · [日本語](JA-Security-and-Server-Rules) · [한국어](KO-Security-and-Server-Rules)

# Безпека та правила сервера


## Правила шарду


- прочитайте правила сервера;
- уточніть допустимі види макросів;
- не використовуйте скрипт, якщо його законність на шарді неясна;
- враховуйте ризик блокування облікового запису.

## Облікові дані

Ніколи не додавайте в GitHub:

- логін та пароль;
- готові особисті профілі;
- settings-файли без очищення;
- журнали з адресами, serial чи іменами;
- скрипти із секретами;
- приватні ключі та токени.

Використовуйте `.gitignore` та перевіряйте staged changes перед кожним push.

## Сторонні файли

Ігрові дані Ultima Online та комерційні шрифти не можна автоматично вважати дозволеними для розповсюдження. Публікуйте лише те, на що ви маєте право, та зберігайте ліцензії сторонніх бібліотек.

## Перевірка бінарних релізів

- публікуйте SHA-256 поряд з ZIP;
- не замінюйте файл релізу без зміни версії;
- зберігайте звіт тестів;
- збирайте реліз із чистого вихідного дерева;
- перевіряйте розпакований ZIP, а не тільки staging-папку.

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes)
