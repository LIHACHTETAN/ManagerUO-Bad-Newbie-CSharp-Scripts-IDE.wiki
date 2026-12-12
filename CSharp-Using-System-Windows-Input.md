[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Контракт команд для прив’язки дій в інтерфейсі.

Основний тип `ICommand`.

## Коли використовувати

Прив’яжіть `ICommand` до кнопки в сумісному UI, коли та сама дія має визначати можливість запуску через `CanExecute`.

## Підключення в рушії

- Явна директива `using System.Windows.Input;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ObjectModel.dll`
- Збірка перенаправляє типи до іншої DLL `System.ObjectModel.dll`

## Мінімальний приклад · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## Дивіться також

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
