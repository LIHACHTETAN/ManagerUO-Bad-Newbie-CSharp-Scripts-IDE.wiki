[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Исторические объекты свидетельств для политик доверия .NET Framework.

Основной тип `Evidence`.

## Когда использовать

Проверяйте `Evidence` при аудите старого механизма Code Access Security, особенно там, где политика зависела от происхождения сборки.

## Подключение в движке

- Явная директива `using System.Security.Policy;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Security.AccessControl.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## Короткий пример · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## См. также

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
