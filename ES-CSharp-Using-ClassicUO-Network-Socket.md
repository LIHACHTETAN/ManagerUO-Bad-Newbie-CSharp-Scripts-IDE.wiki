[Українська](CSharp-Using-ClassicUO-Network-Socket) · [Русский](RU-CSharp-Using-ClassicUO-Network-Socket) · [English](EN-CSharp-Using-ClassicUO-Network-Socket) · [Deutsch](DE-CSharp-Using-ClassicUO-Network-Socket) · [Français](FR-CSharp-Using-ClassicUO-Network-Socket) · [Italiano](IT-CSharp-Using-ClassicUO-Network-Socket) · [Español](ES-CSharp-Using-ClassicUO-Network-Socket) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Network-Socket) · [日本語](JA-CSharp-Using-ClassicUO-Network-Socket) · [한국어](KO-CSharp-Using-ClassicUO-Network-Socket)

# `using ClassicUO.Network.Socket;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Tipos de transporte para la capa de sockets del cliente.

Tipo representativo `SocketWrapperType`.

## Cuándo usarlo

Consulta los nombres de los transportes en un informe de diagnóstico.

## Disponibilidad en el motor

- Directiva explícita `using ClassicUO.Network.Socket;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `cuo.dll`

## Ejemplo breve · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

## Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
