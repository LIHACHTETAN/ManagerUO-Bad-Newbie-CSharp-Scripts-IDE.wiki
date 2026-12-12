[Українська](CSharp-Using-System-ComponentModel-Design) · [Русский](RU-CSharp-Using-System-ComponentModel-Design) · [English](EN-CSharp-Using-System-ComponentModel-Design) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design) · [Français](FR-CSharp-Using-System-ComponentModel-Design) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design) · [Español](ES-CSharp-Using-System-ComponentModel-Design) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design) · [日本語](JA-CSharp-Using-System-ComponentModel-Design) · [한국어](KO-CSharp-Using-System-ComponentModel-Design)

# `using System.ComponentModel.Design;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Сервіси й засоби виявлення для редакторів компонентів.

Основний тип `ServiceContainer`.

## Коли використовувати

Реєстрація помічника в контейнері сервісів, який звільняють під час закриття редактора.

## Підключення в рушії

- Явна директива `using System.ComponentModel.Design;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.TypeConverter.dll`
- Збірка перенаправляє типи до іншої DLL `System.ComponentModel.TypeConverter.dll`

## Мінімальний приклад · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

## Дивіться також

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`
