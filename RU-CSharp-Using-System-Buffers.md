[Українська](CSharp-Using-System-Buffers) · [Русский](RU-CSharp-Using-System-Buffers) · [English](EN-CSharp-Using-System-Buffers) · [Deutsch](DE-CSharp-Using-System-Buffers) · [Français](FR-CSharp-Using-System-Buffers) · [Italiano](IT-CSharp-Using-System-Buffers) · [Español](ES-CSharp-Using-System-Buffers) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers) · [日本語](JA-CSharp-Using-System-Buffers) · [한국어](KO-CSharp-Using-System-Buffers)

# `using System.Buffers;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Пулы памяти и абстракции буферов для работы через Span.

Основной тип `ArrayPool<T>`.

## Когда использовать

Аренда временного массива при разборе данных. Возвращайте массив даже при ошибке.

## Подключение в движке

- Явная директива `using System.Buffers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Memory.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

## См. также

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`
