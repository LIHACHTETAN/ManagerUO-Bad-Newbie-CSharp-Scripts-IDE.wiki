[Українська](CSharp-Using-System-Diagnostics-Tracing) · [Русский](RU-CSharp-Using-System-Diagnostics-Tracing) · [English](EN-CSharp-Using-System-Diagnostics-Tracing) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Tracing) · [Français](FR-CSharp-Using-System-Diagnostics-Tracing) · [Italiano](IT-CSharp-Using-System-Diagnostics-Tracing) · [Español](ES-CSharp-Using-System-Diagnostics-Tracing) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Tracing) · [日本語](JA-CSharp-Using-System-Diagnostics-Tracing) · [한국어](KO-CSharp-Using-System-Diagnostics-Tracing)

# `using System.Diagnostics.Tracing;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Публікація структурованих подій, слухачі й дані подій.

Основний тип `EventSource`.

## Коли використовувати

Надсилання іменованої події в інструмент діагностики за наявності активного слухача.

## Підключення в рушії

- Явна директива `using System.Diagnostics.Tracing;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

## Мінімальний приклад · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

## Дивіться також

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`
