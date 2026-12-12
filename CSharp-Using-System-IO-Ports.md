[Українська](CSharp-Using-System-IO-Ports) · [Русский](RU-CSharp-Using-System-IO-Ports) · [English](EN-CSharp-Using-System-IO-Ports) · [Deutsch](DE-CSharp-Using-System-IO-Ports) · [Français](FR-CSharp-Using-System-IO-Ports) · [Italiano](IT-CSharp-Using-System-IO-Ports) · [Español](ES-CSharp-Using-System-IO-Ports) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Ports) · [日本語](JA-CSharp-Using-System-IO-Ports) · [한국어](KO-CSharp-Using-System-IO-Ports)

# `using System.IO.Ports;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Налаштування доступу до послідовних COM-пристроїв.

Основний тип `SerialPort`.

## Коли використовувати

Створіть `SerialPort` для локального послідовного пристрою і встановіть швидкість, парність та інші параметри відповідно до його документації перед відкриттям порту.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.IO.Ports;`
- Збірки `System.IO.Ports.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.Ports.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

## Дивіться також

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
