[Українська](CSharp-Using-System-Collections-Generic) · [Русский](RU-CSharp-Using-System-Collections-Generic) · [English](EN-CSharp-Using-System-Collections-Generic) · [Deutsch](DE-CSharp-Using-System-Collections-Generic) · [Français](FR-CSharp-Using-System-Collections-Generic) · [Italiano](IT-CSharp-Using-System-Collections-Generic) · [Español](ES-CSharp-Using-System-Collections-Generic) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Generic) · [日本語](JA-CSharp-Using-System-Collections-Generic) · [한국어](KO-CSharp-Using-System-Collections-Generic)

# `using System.Collections.Generic;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Типизированные списки, словари, множества, очереди и их интерфейсы.

Основной тип `Dictionary<TKey,TValue>`.

## Когда использовать

Связь идентификатора предмета с именем и безопасная обработка отсутствующих ключей через TryGetValue.

## Подключение в движке

- Автоматически импортируется в .csx `using System.Collections.Generic;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Collections.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Collections.Generic;

System.Console.WriteLine(typeof(Dictionary<string,int>).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Collections.Generic;

var names = new Dictionary<int, string> { [1] = "Iron" };
if (names.TryGetValue(1, out var name)) Console.WriteLine(name);
```

## См. также

- [Microsoft Learn · System.Collections.Generic](https://learn.microsoft.com/dotnet/api/system.collections.generic?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-10.0`
