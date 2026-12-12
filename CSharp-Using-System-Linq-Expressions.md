[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Дерева виразів для запитів і складених правил.

Основний тип `Expression`.

## Коли використовувати

Зберігайте умову як `Expression<Func<…>>`, якщо її має переглянути конструктор запитів або якщо правило треба сформувати перед компіляцією делегата.

## Підключення в рушії

- Явна директива `using System.Linq.Expressions;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Linq.Expressions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Linq.Expressions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## Дивіться також

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
