[Українська](CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Русский](RU-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [English](EN-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Deutsch](DE-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Français](FR-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Italiano](IT-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Español](ES-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [日本語](JA-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [한국어](KO-CSharp-Using-System-Security-Authentication-ExtendedProtection)

# `using System.Security.Authentication.ExtendedProtection;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Describe la vinculación de canales y las directivas de autenticación extendida.

Tipo representativo `ExtendedProtectionPolicy`.

## Cuándo usarlo

Consulta `ExtendedProtectionPolicy` para comprobar si la autenticación integrada de Windows requiere vinculación de canal.

## Disponibilidad en el motor

- Directiva explícita `using System.Security.Authentication.ExtendedProtection;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Ejemplo breve · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

## Temas relacionados

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
