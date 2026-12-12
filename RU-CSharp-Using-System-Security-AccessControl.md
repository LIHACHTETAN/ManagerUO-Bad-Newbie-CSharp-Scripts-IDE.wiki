[Українська](CSharp-Using-System-Security-AccessControl) · [Русский](RU-CSharp-Using-System-Security-AccessControl) · [English](EN-CSharp-Using-System-Security-AccessControl) · [Deutsch](DE-CSharp-Using-System-Security-AccessControl) · [Français](FR-CSharp-Using-System-Security-AccessControl) · [Italiano](IT-CSharp-Using-System-Security-AccessControl) · [Español](ES-CSharp-Using-System-Security-AccessControl) · [繁體中文](ZH-TW-CSharp-Using-System-Security-AccessControl) · [日本語](JA-CSharp-Using-System-Security-AccessControl) · [한국어](KO-CSharp-Using-System-Security-AccessControl)

# `using System.Security.AccessControl;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Списки доступа Windows, права и правила разрешений.

Основной тип `AccessControlType`.

## Когда использовать

Используйте `AccessControlType` в правиле доступа Windows, чтобы задать разрешение или запрет для конкретной учётной записи.

## Подключение в движке

- Явная директива `using System.Security.AccessControl;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- Сборка перенаправляет типы в другую DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

## Короткий пример · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

## См. также

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
