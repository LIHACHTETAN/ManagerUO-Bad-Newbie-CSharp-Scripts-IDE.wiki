[Українська](CSharp-Using-System-Security-AccessControl) · [Русский](RU-CSharp-Using-System-Security-AccessControl) · [English](EN-CSharp-Using-System-Security-AccessControl) · [Deutsch](DE-CSharp-Using-System-Security-AccessControl) · [Français](FR-CSharp-Using-System-Security-AccessControl) · [Italiano](IT-CSharp-Using-System-Security-AccessControl) · [Español](ES-CSharp-Using-System-Security-AccessControl) · [繁體中文](ZH-TW-CSharp-Using-System-Security-AccessControl) · [日本語](JA-CSharp-Using-System-Security-AccessControl) · [한국어](KO-CSharp-Using-System-Security-AccessControl)

# `using System.Security.AccessControl;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Списки доступу Windows, права й правила дозволів.

Основний тип `AccessControlType`.

## Коли використовувати

Використовуйте `AccessControlType` у Windows-правилі доступу, щоб задати дію дозволу або заборони для конкретного облікового запису.

## Підключення в рушії

- Явна директива `using System.Security.AccessControl;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- Збірка перенаправляє типи до іншої DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

## Дивіться також

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
