[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: окна, журналы и карта

Manager, Full_Client и Client работают с одним игровым сеансом. Закрытие игрового окна не завершает сеанс. Окна, выбранные панели, фильтры и черновики сохраняются в папке Game Manager. Восстановление черновика не отправляет его автоматически.

Игровой чат содержит сообщения сервера, речь, крик, группу, гильдию и альянс; категории переключаются галочками. Журнал скриптов объединяет вывод, отладку и ошибки запусков, включая UO.Print, UO.AddToSystemJournal и UO.AddToSystemJournalEx. Диагностика недописанного кода при редактировании остаётся в Problems IDE.

Каждому журналу задаётся количество последних строк, например 50 или 100. Новые строки вытесняют старейшие. 0 отключает дополнительное сокращение; защитный предел — 2000 строк на персонажа. В режиме всех персонажей окно тоже показывает последние N строк, а их истории хранятся раздельно. Настройки сохраняются после перезапуска; команда очистки игрового журнала не вызывается.

Карта Manager показывает только последнюю точку смерти каждого персонажа. Следующая смерть заменяет предыдущую точку. Переключение профилей, слоёв и перезапуск не возвращают старые отметки.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](RU-Home) · [C#](RU-CSharp-Language-Manual) · [UO API](RU-UO-API-by-Topic)
