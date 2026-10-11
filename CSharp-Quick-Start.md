[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# Перший C#-скрипт

1. Відкрийте C# Scripts IDE у повній редакції або у вибраній сесії менеджера.
2. Створіть файл та збережіть його з розширенням `.csx`.
3. Перевірте файл через Validate, а потім запустіть через Run.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

Код виконується зверху донизу. Створювати клас `Program` або метод `Main` не потрібно. Назва `Main` у списку менеджера позначає точку запуску файлу.

`UO` відноситься до персонажа поточної сесії. `WaitAsync` виконує очікуване, що скасовується; `Args` містить аргументи запуску; `Cancellation` - токен зупинки.

Пауза зберігає стан виконання. Зупинка завершує сценарій на контрольованій точці виконання. Закриття редактора та зупинка скрипта – різні дії.

[Приклади](Examples-and-Recipes) · [AutoLoad](AutoLoad-and-Macros)
