[Українська](CSharp-Using-System-Security-Principal) · [Русский](RU-CSharp-Using-System-Security-Principal) · [English](EN-CSharp-Using-System-Security-Principal) · [Deutsch](DE-CSharp-Using-System-Security-Principal) · [Français](FR-CSharp-Using-System-Security-Principal) · [Italiano](IT-CSharp-Using-System-Security-Principal) · [Español](ES-CSharp-Using-System-Security-Principal) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Principal) · [日本語](JA-CSharp-Using-System-Security-Principal) · [한국어](KO-CSharp-Using-System-Security-Principal)

# `using System.Security.Principal;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Удостоверения, имена и принадлежность к ролям.

Основной тип `GenericPrincipal`.

## Когда использовать

Используйте `GenericPrincipal.IsInRole`, когда подсистеме авторизации уже передали подтверждённую личность и список ролей для проверки доступа.

## Подключение в движке

- Явная директива `using System.Security.Principal;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

## Короткий пример · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

## См. также

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
