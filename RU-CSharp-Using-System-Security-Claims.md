[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Утверждения, удостоверения и субъекты для проверки доступа.

Основной тип `Claim`.

## Когда использовать

После успешной проверки личности используйте `Claim` и `ClaimsIdentity` для представления подтверждённого имени или другого свойства пользователя.

## Подключение в движке

- Явная директива `using System.Security.Claims;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Security.Claims.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Claims.dll`

## Короткий пример · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## См. также

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
