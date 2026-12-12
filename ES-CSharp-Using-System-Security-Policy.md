[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene objetos de evidencia antiguos utilizados por las directivas de confianza de .NET Framework.

Tipo representativo `Evidence`.

## Cuándo usarlo

Revisa `Evidence` si una directiva de acceso del código antigua decidía según el origen del ensamblado.

## Disponibilidad en el motor

- Directiva explícita `using System.Security.Policy;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Security.AccessControl.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## Temas relacionados

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
