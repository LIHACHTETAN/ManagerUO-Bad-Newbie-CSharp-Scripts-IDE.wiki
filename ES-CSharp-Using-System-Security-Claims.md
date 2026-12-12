[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Modela las notificaciones de identidad, las identidades y las entidades de seguridad utilizadas en decisiones de autorización.

Tipo representativo `Claim`.

## Cuándo usarlo

Tras autenticar al usuario, usa `Claim` y `ClaimsIdentity` para transportar un nombre verificado u otro atributo.

## Disponibilidad en el motor

- Directiva explícita `using System.Security.Claims;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Security.Claims.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Claims.dll`

## Ejemplo breve · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## Temas relacionados

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
