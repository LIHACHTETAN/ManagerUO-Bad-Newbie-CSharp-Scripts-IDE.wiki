[Українська](CSharp-Using-System-Linq-Expressions-Interpreter) · [Русский](RU-CSharp-Using-System-Linq-Expressions-Interpreter) · [English](EN-CSharp-Using-System-Linq-Expressions-Interpreter) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions-Interpreter) · [Français](FR-CSharp-Using-System-Linq-Expressions-Interpreter) · [Italiano](IT-CSharp-Using-System-Linq-Expressions-Interpreter) · [Español](ES-CSharp-Using-System-Linq-Expressions-Interpreter) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions-Interpreter) · [日本語](JA-CSharp-Using-System-Linq-Expressions-Interpreter) · [한국어](KO-CSharp-Using-System-Linq-Expressions-Interpreter)

# `using System.Linq.Expressions.Interpreter;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Инфраструктура интерпретатора деревьев выражений.

Основной тип `LightLambda`.

## Когда использовать

Когда среда ограничивает генерацию кода, запускайте совместимое дерево через `Compile(preferInterpretation: true)` и проверяйте поведение на целевом рантайме.

## Подключение в движке

- Явная директива `using System.Linq.Expressions.Interpreter;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`

## Короткий пример · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

## См. также

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
