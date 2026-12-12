[Українська](CSharp-Using-System-Buffers) · [Русский](RU-CSharp-Using-System-Buffers) · [English](EN-CSharp-Using-System-Buffers) · [Deutsch](DE-CSharp-Using-System-Buffers) · [Français](FR-CSharp-Using-System-Buffers) · [Italiano](IT-CSharp-Using-System-Buffers) · [Español](ES-CSharp-Using-System-Buffers) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers) · [日本語](JA-CSharp-Using-System-Buffers) · [한국어](KO-CSharp-Using-System-Buffers)

# `using System.Buffers;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Пули пам’яті й абстракції буферів для роботи через Span.

Основний тип `ArrayPool<T>`.

## Коли використовувати

Оренда тимчасового масиву під час розбору даних. Повертайте масив навіть при помилці.

## Підключення в рушії

- Явна директива `using System.Buffers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Memory.dll`, `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

## Дивіться також

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`
