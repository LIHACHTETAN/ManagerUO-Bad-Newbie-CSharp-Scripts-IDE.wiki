[Українська](CSharp-Using-System-Security) · [Русский](RU-CSharp-Using-System-Security) · [English](EN-CSharp-Using-System-Security) · [Deutsch](DE-CSharp-Using-System-Security) · [Français](FR-CSharp-Using-System-Security) · [Italiano](IT-CSharp-Using-System-Security) · [Español](ES-CSharp-Using-System-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Security) · [日本語](JA-CSharp-Using-System-Security) · [한국어](KO-CSharp-Using-System-Security)

# `using System.Security;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Винятки безпеки та історичні контракти довіри.

Основний тип `SecurityException`.

## Коли використовувати

Перехоплюйте `SecurityException`, коли бібліотека повідомляє про заборонений доступ і застосунок має показати зрозумілу помилку або записати її в журнал.

## Підключення в рушії

- Явна директива `using System.Security;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

## Дивіться також

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
