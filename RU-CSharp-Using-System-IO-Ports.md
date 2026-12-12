[Українська](CSharp-Using-System-IO-Ports) · [Русский](RU-CSharp-Using-System-IO-Ports) · [English](EN-CSharp-Using-System-IO-Ports) · [Deutsch](DE-CSharp-Using-System-IO-Ports) · [Français](FR-CSharp-Using-System-IO-Ports) · [Italiano](IT-CSharp-Using-System-IO-Ports) · [Español](ES-CSharp-Using-System-IO-Ports) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Ports) · [日本語](JA-CSharp-Using-System-IO-Ports) · [한국어](KO-CSharp-Using-System-IO-Ports)

# `using System.IO.Ports;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Настройка доступа к последовательным COM-устройствам.

Основной тип `SerialPort`.

## Когда использовать

Создайте `SerialPort` для локального последовательного устройства и установите скорость, чётность и другие параметры по его документации перед открытием порта.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.IO.Ports;`
- Сборки `System.IO.Ports.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.Ports.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

## См. также

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
