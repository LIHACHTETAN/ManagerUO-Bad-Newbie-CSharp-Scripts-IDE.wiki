[Українська](CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Русский](RU-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [English](EN-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Deutsch](DE-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Français](FR-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Italiano](IT-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Español](ES-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [日本語](JA-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [한국어](KO-CSharp-Using-System-Security-Authentication-ExtendedProtection)

# `using System.Security.Authentication.ExtendedProtection;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Привязка канала и расширенные политики аутентификации.

Основной тип `ExtendedProtectionPolicy`.

## Когда использовать

Проверяйте `ExtendedProtectionPolicy` при сопровождении службы Windows с интегрированной аутентификацией, чтобы выяснить требования к привязке канала.

## Подключение в движке

- Явная директива `using System.Security.Authentication.ExtendedProtection;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Короткий пример · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

## См. также

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
