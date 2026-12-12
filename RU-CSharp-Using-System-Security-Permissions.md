[Українська](CSharp-Using-System-Security-Permissions) · [Русский](RU-CSharp-Using-System-Security-Permissions) · [English](EN-CSharp-Using-System-Security-Permissions) · [Deutsch](DE-CSharp-Using-System-Security-Permissions) · [Français](FR-CSharp-Using-System-Security-Permissions) · [Italiano](IT-CSharp-Using-System-Security-Permissions) · [Español](ES-CSharp-Using-System-Security-Permissions) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Permissions) · [日本語](JA-CSharp-Using-System-Security-Permissions) · [한국어](KO-CSharp-Using-System-Security-Permissions)

# `using System.Security.Permissions;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Атрибуты старой системы Code Access Security.

Основной тип `SecurityPermissionAttribute`.

## Когда использовать

Ищите `SecurityPermissionAttribute` при миграции с .NET Framework, чтобы найти код, опиравшийся на старые разрешения Code Access Security.

## Подключение в движке

- Явная директива `using System.Security.Permissions;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Короткий пример · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

## См. также

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
