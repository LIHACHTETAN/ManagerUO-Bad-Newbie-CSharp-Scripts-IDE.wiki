[Українська](CSharp-Using-System-Security-Principal) · [Русский](RU-CSharp-Using-System-Security-Principal) · [English](EN-CSharp-Using-System-Security-Principal) · [Deutsch](DE-CSharp-Using-System-Security-Principal) · [Français](FR-CSharp-Using-System-Security-Principal) · [Italiano](IT-CSharp-Using-System-Security-Principal) · [Español](ES-CSharp-Using-System-Security-Principal) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Principal) · [日本語](JA-CSharp-Using-System-Security-Principal) · [한국어](KO-CSharp-Using-System-Security-Principal)

# `using System.Security.Principal;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Посвідчення, імена й належність до ролей.

Основний тип `GenericPrincipal`.

## Коли використовувати

Використовуйте `GenericPrincipal.IsInRole`, коли підсистемі авторизації вже передали перевірену ідентичність і перелік ролей для перевірки доступу.

## Підключення в рушії

- Явна директива `using System.Security.Principal;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

## Дивіться також

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
