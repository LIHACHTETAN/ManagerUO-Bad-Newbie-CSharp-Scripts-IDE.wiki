[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: вікна, журнали та карта

Manager, Full_Client і Client працюють з одним ігровим сеансом. Закриття ігрового вікна не завершує сеанс. Вікна, вибрані панелі, фільтри та чернетки зберігаються в папці Game Manager. Відновлення чернетки не надсилає її автоматично.

Ігровий чат містить повідомлення сервера, мову, крик, групу, гільдію й альянс; категорії перемикаються прапорцями. Журнал скриптів об’єднує вивід, налагодження й помилки запусків, зокрема UO.Print, UO.AddToSystemJournal і UO.AddToSystemJournalEx. Діагностика незавершеного коду під час редагування залишається в Problems IDE.

Кожному журналу задається кількість останніх рядків, наприклад 50 або 100. Нові рядки витісняють найстаріші. 0 вимикає додаткове скорочення; захисна межа — 2000 рядків на персонажа. У режимі всіх персонажів вікно також показує останні N рядків, але їхні історії зберігаються окремо. Налаштування переживають перезапуск; ігровий журнал не очищується командами.

Карта Manager показує лише найновішу точку смерті кожного персонажа. Наступна смерть замінює попередню точку. Перемикання профілів, шарів і перезапуск не повертають старі позначки.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](Home) · [C#](CSharp-Language-Manual) · [UO API](UO-API-by-Topic)
