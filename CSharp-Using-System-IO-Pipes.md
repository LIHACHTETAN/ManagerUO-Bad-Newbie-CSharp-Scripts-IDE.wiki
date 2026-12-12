[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Іменовані й анонімні канали для зв’язку процесів.

Основний тип `NamedPipeClientStream`.

## Коли використовувати

Використовуйте `NamedPipeClientStream`, коли клієнтському процесу треба під’єднатися до локальної служби за погодженим ім’ям каналу.

## Підключення в рушії

- Явна директива `using System.IO.Pipes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.IO.Pipes.dll`
- Збірка перенаправляє типи до іншої DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## Мінімальний приклад · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## Дивіться також

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
