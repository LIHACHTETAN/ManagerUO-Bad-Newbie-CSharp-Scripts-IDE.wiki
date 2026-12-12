[Українська](CSharp-Using-System-ComponentModel-Design) · [Русский](RU-CSharp-Using-System-ComponentModel-Design) · [English](EN-CSharp-Using-System-ComponentModel-Design) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design) · [Français](FR-CSharp-Using-System-ComponentModel-Design) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design) · [Español](ES-CSharp-Using-System-ComponentModel-Design) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design) · [日本語](JA-CSharp-Using-System-ComponentModel-Design) · [한국어](KO-CSharp-Using-System-ComponentModel-Design)

# `using System.ComponentModel.Design;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Сервисы и средства обнаружения для редакторов компонентов.

Основной тип `ServiceContainer`.

## Когда использовать

Регистрация помощника в контейнере сервисов, освобождаемом при закрытии редактора.

## Подключение в движке

- Явная директива `using System.ComponentModel.Design;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`

## Короткий пример · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

## См. также

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`
