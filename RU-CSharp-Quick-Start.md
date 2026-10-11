[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# Первый C#-скрипт

1. Откройте C# Scripts IDE в полной редакции или в выбранной сессии менеджера.
2. Создайте файл и сохраните его с расширением `.csx`.
3. Проверьте файл через Validate, затем запустите через Run.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

Код выполняется сверху вниз. Создавать класс `Program` или метод `Main` не требуется. Название `Main` в списке менеджера обозначает точку запуска файла.

`UO` относится к персонажу текущей сессии. `WaitAsync` выполняет отменяемое ожидание; `Args` содержит аргументы запуска; `Cancellation` — токен остановки.

Пауза сохраняет состояние выполнения. Остановка завершает сценарий на контролируемой точке выполнения. Закрытие редактора и остановка скрипта — разные действия.

[Примеры](RU-Examples-and-Recipes) · [AutoLoad](RU-AutoLoad-and-Macros)
