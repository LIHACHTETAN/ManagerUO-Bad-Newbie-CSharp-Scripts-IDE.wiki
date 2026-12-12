[Українська](CSharp-Using-System-Security-Permissions) · [Русский](RU-CSharp-Using-System-Security-Permissions) · [English](EN-CSharp-Using-System-Security-Permissions) · [Deutsch](DE-CSharp-Using-System-Security-Permissions) · [Français](FR-CSharp-Using-System-Security-Permissions) · [Italiano](IT-CSharp-Using-System-Security-Permissions) · [Español](ES-CSharp-Using-System-Security-Permissions) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Permissions) · [日本語](JA-CSharp-Using-System-Security-Permissions) · [한국어](KO-CSharp-Using-System-Security-Permissions)

# `using System.Security.Permissions;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene atributos antiguos de seguridad de acceso del código utilizados en ensamblados heredados.

Tipo representativo `SecurityPermissionAttribute`.

## Cuándo usarlo

Busca `SecurityPermissionAttribute` al migrar desde .NET Framework para detectar dependencias de la seguridad de acceso del código antigua.

## Disponibilidad en el motor

- Directiva explícita `using System.Security.Permissions;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

## Temas relacionados

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
