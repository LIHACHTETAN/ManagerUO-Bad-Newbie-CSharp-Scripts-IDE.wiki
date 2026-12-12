[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Деревья выражений для запросов и составных правил.

Основной тип `Expression`.

## Когда использовать

Храните условие как `Expression<Func<…>>`, если его должен разобрать построитель запросов или если правило нужно сформировать до компиляции делегата.

## Подключение в движке

- Явная директива `using System.Linq.Expressions;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Linq.Expressions.dll`
- Сборка перенаправляет типы в другую DLL `System.Linq.Expressions.dll`

## Короткий пример · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## См. также

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
