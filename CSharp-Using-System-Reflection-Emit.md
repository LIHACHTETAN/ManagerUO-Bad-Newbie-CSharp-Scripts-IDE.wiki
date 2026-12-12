[Українська](CSharp-Using-System-Reflection-Emit) · [Русский](RU-CSharp-Using-System-Reflection-Emit) · [English](EN-CSharp-Using-System-Reflection-Emit) · [Deutsch](DE-CSharp-Using-System-Reflection-Emit) · [Français](FR-CSharp-Using-System-Reflection-Emit) · [Italiano](IT-CSharp-Using-System-Reflection-Emit) · [Español](ES-CSharp-Using-System-Reflection-Emit) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Emit) · [日本語](JA-CSharp-Using-System-Reflection-Emit) · [한국어](KO-CSharp-Using-System-Reflection-Emit)

# `using System.Reflection.Emit;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Створення методів під час виконання й генерація IL.

Основний тип `DynamicMethod`.

## Коли використовувати

У рушії з підтримкою генерації коду використовуйте `DynamicMethod`, коли простий делегат потрібно побудувати з IL під час виконання та викликати багаторазово.

## Підключення в рушії

- Явна директива `using System.Reflection.Emit;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

## Мінімальний приклад · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

## Дивіться також

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
