[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad та менеджер

Робочі сценарії мають розширення `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

В автономному Full-клієнті обраний AutoLoad зберігається у профілі персонажа. У менеджері список Scripts зберігається у конкретному профілі. Додавання файлу до редактора само по собі не записує його в набір наступного запуску.

Скрипт виконується у сесії, якій належить профіль. Закриття ігрового вигляду або IDE не повинно змішувати стан різних персонажів.

## Приклад AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

Скрипт завершується після останнього оператора. Щоб зберегти фонове виконання, напишіть цикл з очікуванням та умовами завершення. Зупинка профілю та Stop скасовують його виконання.
