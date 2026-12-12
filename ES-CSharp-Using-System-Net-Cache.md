[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene las directivas de caché para la API WebRequest heredada.

Tipo representativo `HttpRequestCachePolicy`.

## Cuándo usarlo

Usa `HttpRequestCachePolicy` para diagnosticar cuándo se recargan recursos en una integración antigua con `WebRequest`.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.Cache;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## Temas relacionados

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
