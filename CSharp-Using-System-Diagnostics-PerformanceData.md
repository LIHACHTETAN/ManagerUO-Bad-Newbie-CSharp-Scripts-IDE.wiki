[Українська](CSharp-Using-System-Diagnostics-PerformanceData) · [Русский](RU-CSharp-Using-System-Diagnostics-PerformanceData) · [English](EN-CSharp-Using-System-Diagnostics-PerformanceData) · [Deutsch](DE-CSharp-Using-System-Diagnostics-PerformanceData) · [Français](FR-CSharp-Using-System-Diagnostics-PerformanceData) · [Italiano](IT-CSharp-Using-System-Diagnostics-PerformanceData) · [Español](ES-CSharp-Using-System-Diagnostics-PerformanceData) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-PerformanceData) · [日本語](JA-CSharp-Using-System-Diagnostics-PerformanceData) · [한국어](KO-CSharp-Using-System-Diagnostics-PerformanceData)

# `using System.Diagnostics.PerformanceData;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Набори й типи даних показників продуктивності Windows.

Основний тип `CounterSetInstanceType`.

## Коли використовувати

Вибір режиму екземплярів лічильників у діагностичному постачальнику Windows. Приклад використовує лише метадані.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Diagnostics.PerformanceData;`
- Збірки `System.Diagnostics.PerformanceCounter.dll`
- Збірка перенаправляє типи до іншої DLL `System.Diagnostics.PerformanceCounter.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

## Дивіться також

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`
