[Українська](CSharp-Using-System-Reflection) · [Русский](RU-CSharp-Using-System-Reflection) · [English](EN-CSharp-Using-System-Reflection) · [Deutsch](DE-CSharp-Using-System-Reflection) · [Français](FR-CSharp-Using-System-Reflection) · [Italiano](IT-CSharp-Using-System-Reflection) · [Español](ES-CSharp-Using-System-Reflection) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection) · [日本語](JA-CSharp-Using-System-Reflection) · [한국어](KO-CSharp-Using-System-Reflection)

# `using System.Reflection;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Инспекция типов CLR, атрибутов, конструкторов и членов.

Основной тип `BindingFlags`.

## Когда использовать

Когда нужно найти свойство у типа, известного только во время выполнения, используйте `GetProperty` с точными `BindingFlags` и обработайте отсутствие совпадения.

## Подключение в движке

- Явная директива `using System.Reflection;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- Сборка перенаправляет типы в другую DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

## См. также

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
