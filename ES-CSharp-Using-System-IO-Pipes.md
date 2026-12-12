[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Proporciona canalizaciones anónimas y con nombre para la comunicación entre procesos locales.

Tipo representativo `NamedPipeClientStream`.

## Cuándo usarlo

Usa `NamedPipeClientStream` cuando un proceso cliente se conecta a un servicio local mediante un nombre de canal acordado.

## Disponibilidad en el motor

- Directiva explícita `using System.IO.Pipes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.Pipes.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## Ejemplo breve · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## Temas relacionados

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
