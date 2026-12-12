[Українська](CSharp-Using-System-ComponentModel-Design-Serialization) · [Русский](RU-CSharp-Using-System-ComponentModel-Design-Serialization) · [English](EN-CSharp-Using-System-ComponentModel-Design-Serialization) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design-Serialization) · [Français](FR-CSharp-Using-System-ComponentModel-Design-Serialization) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design-Serialization) · [Español](ES-CSharp-Using-System-ComponentModel-Design-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design-Serialization) · [日本語](JA-CSharp-Using-System-ComponentModel-Design-Serialization) · [한국어](KO-CSharp-Using-System-ComponentModel-Design-Serialization)

# `using System.ComponentModel.Design.Serialization;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Описание способа восстановления значения компонента для редакторов.

Основной тип `InstanceDescriptor`.

## Когда использовать

Фиксация конструктора TimeSpan при экспорте свойств редактора.

## Подключение в движке

- Явная директива `using System.ComponentModel.Design.Serialization;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

## Короткий пример · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

## См. также

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`
