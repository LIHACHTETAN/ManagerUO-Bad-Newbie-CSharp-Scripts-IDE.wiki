[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Твердження, посвідчення й суб’єкти для перевірки доступу.

Основний тип `Claim`.

## Коли використовувати

Після успішної перевірки особи використовуйте `Claim` і `ClaimsIdentity` для представлення підтвердженого імені або іншої ознаки користувача.

## Підключення в рушії

- Явна директива `using System.Security.Claims;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Security.Claims.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Claims.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## Дивіться також

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
