[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene los componentes del protocolo de la canalización interna del adaptador del cliente.

Tipo representativo `PacketTypes`.

## Cuándo usarlo

Revisa `PacketTypes` al mantener ambos extremos del canal interno del adaptador y comprobar que coincidan sus tipos de mensaje.

## Disponibilidad en el motor

- Directiva explícita `using CUO_APINetPipes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuoapi.dll`

## Ejemplo breve · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
