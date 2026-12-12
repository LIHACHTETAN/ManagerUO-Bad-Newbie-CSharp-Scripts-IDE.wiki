[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Именованные и анонимные каналы для связи процессов.

Основной тип `NamedPipeClientStream`.

## Когда использовать

Используйте `NamedPipeClientStream`, когда клиентскому процессу нужно подключиться к локальной службе по согласованному имени канала.

## Подключение в движке

- Явная директива `using System.IO.Pipes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.IO.Pipes.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## Короткий пример · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## См. также

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
