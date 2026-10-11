[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad и менеджер

Рабочие сценарии имеют расширение `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

В автономном Full-клиенте выбранный AutoLoad сохраняется в профиле персонажа. В менеджере список Scripts хранится в конкретном профиле. Добавление файла в редактор само по себе не записывает его в набор следующего запуска.

Скрипт выполняется в сессии, которой принадлежит профиль. Закрытие игрового вида или IDE не должно смешивать состояние разных персонажей.

## Пример AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

Скрипт завершается после последнего оператора. Чтобы сохранить фоновое выполнение, напишите цикл с ожиданием и условиями завершения. Остановка профиля и Stop отменяют его выполнение.
