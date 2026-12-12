[Українська](CSharp-Using-System-Numerics) · [Русский](RU-CSharp-Using-System-Numerics) · [English](EN-CSharp-Using-System-Numerics) · [Deutsch](DE-CSharp-Using-System-Numerics) · [Français](FR-CSharp-Using-System-Numerics) · [Italiano](IT-CSharp-Using-System-Numerics) · [Español](ES-CSharp-Using-System-Numerics) · [繁體中文](ZH-TW-CSharp-Using-System-Numerics) · [日本語](JA-CSharp-Using-System-Numerics) · [한국어](KO-CSharp-Using-System-Numerics)

# `using System.Numerics;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Великі цілі, комплексні числа й числові вектори.

Основний тип `BigInteger`.

## Коли використовувати

Для лічильника чи розрахунку, результат якого може вийти за межі `long`, використовуйте `BigInteger` і перевіряйте межі перед перетворенням назад.

## Підключення в рушії

- Явна директива `using System.Numerics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- Збірка перенаправляє типи до іншої DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

## Дивіться також

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
