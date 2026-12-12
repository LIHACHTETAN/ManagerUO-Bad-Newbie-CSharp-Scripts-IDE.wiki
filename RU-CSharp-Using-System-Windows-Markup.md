[Українська](CSharp-Using-System-Windows-Markup) · [Русский](RU-CSharp-Using-System-Windows-Markup) · [English](EN-CSharp-Using-System-Windows-Markup) · [Deutsch](DE-CSharp-Using-System-Windows-Markup) · [Français](FR-CSharp-Using-System-Windows-Markup) · [Italiano](IT-CSharp-Using-System-Windows-Markup) · [Español](ES-CSharp-Using-System-Windows-Markup) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Markup) · [日本語](JA-CSharp-Using-System-Windows-Markup) · [한국어](KO-CSharp-Using-System-Windows-Markup)

# `using System.Windows.Markup;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Метаданные для средств сериализации значений XAML.

Основной тип `ValueSerializerAttribute`.

## Когда использовать

Проверяйте `ValueSerializerAttribute`, когда инструмент XAML должен найти назначенный для типа механизм преобразования значения в текстовое представление.

## Подключение в движке

- Явная директива `using System.Windows.Markup;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ObjectModel.dll`
- Сборка перенаправляет типы в другую DLL `System.ObjectModel.dll`

## Короткий пример · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## См. также

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
