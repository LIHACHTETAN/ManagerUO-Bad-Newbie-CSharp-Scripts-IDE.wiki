[Українська](CSharp-Using-System-Security-Permissions) · [Русский](RU-CSharp-Using-System-Security-Permissions) · [English](EN-CSharp-Using-System-Security-Permissions) · [Deutsch](DE-CSharp-Using-System-Security-Permissions) · [Français](FR-CSharp-Using-System-Security-Permissions) · [Italiano](IT-CSharp-Using-System-Security-Permissions) · [Español](ES-CSharp-Using-System-Security-Permissions) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Permissions) · [日本語](JA-CSharp-Using-System-Security-Permissions) · [한국어](KO-CSharp-Using-System-Security-Permissions)

# `using System.Security.Permissions;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Атрибути старої системи Code Access Security.

Основний тип `SecurityPermissionAttribute`.

## Коли використовувати

Шукайте `SecurityPermissionAttribute` під час перенесення .NET Framework, щоб знайти код, який покладався на старі дозволи Code Access Security.

## Підключення в рушії

- Явна директива `using System.Security.Permissions;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

## Дивіться також

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
