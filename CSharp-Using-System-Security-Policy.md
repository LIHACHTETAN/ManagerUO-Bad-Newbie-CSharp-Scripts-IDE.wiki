[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Історичні об’єкти свідчень для політик довіри .NET Framework.

Основний тип `Evidence`.

## Коли використовувати

Перевіряйте `Evidence` під час аудиту старого механізму Code Access Security, зокрема там, де політика залежала від походження збірки.

## Підключення в рушії

- Явна директива `using System.Security.Policy;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Security.AccessControl.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## Дивіться також

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
