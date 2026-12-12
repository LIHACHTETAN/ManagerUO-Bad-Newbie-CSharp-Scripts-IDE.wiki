[Українська](CSharp-Using-System-Reflection-Emit) · [Русский](RU-CSharp-Using-System-Reflection-Emit) · [English](EN-CSharp-Using-System-Reflection-Emit) · [Deutsch](DE-CSharp-Using-System-Reflection-Emit) · [Français](FR-CSharp-Using-System-Reflection-Emit) · [Italiano](IT-CSharp-Using-System-Reflection-Emit) · [Español](ES-CSharp-Using-System-Reflection-Emit) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Emit) · [日本語](JA-CSharp-Using-System-Reflection-Emit) · [한국어](KO-CSharp-Using-System-Reflection-Emit)

# `using System.Reflection.Emit;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Создание методов во время выполнения и генерация IL.

Основной тип `DynamicMethod`.

## Когда использовать

На рантайме с поддержкой генерации кода используйте `DynamicMethod`, когда простой делегат нужно собрать из IL во время выполнения и затем вызывать повторно.

## Подключение в движке

- Явная директива `using System.Reflection.Emit;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

## Короткий пример · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

## См. также

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
