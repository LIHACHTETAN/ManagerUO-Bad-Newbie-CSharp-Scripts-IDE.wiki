[Українська](CSharp-Using-System-Numerics) · [Русский](RU-CSharp-Using-System-Numerics) · [English](EN-CSharp-Using-System-Numerics) · [Deutsch](DE-CSharp-Using-System-Numerics) · [Français](FR-CSharp-Using-System-Numerics) · [Italiano](IT-CSharp-Using-System-Numerics) · [Español](ES-CSharp-Using-System-Numerics) · [繁體中文](ZH-TW-CSharp-Using-System-Numerics) · [日本語](JA-CSharp-Using-System-Numerics) · [한국어](KO-CSharp-Using-System-Numerics)

# `using System.Numerics;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Большие целые, комплексные числа и числовые векторы.

Основной тип `BigInteger`.

## Когда использовать

Для счётчика или вычисления, результат которого может выйти за границы `long`, используйте `BigInteger` и проверяйте границы перед обратным преобразованием.

## Подключение в движке

- Явная директива `using System.Numerics;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- Сборка перенаправляет типы в другую DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

## См. также

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
