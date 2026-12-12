[Українська](CSharp-Using-System-Threading) · [Русский](RU-CSharp-Using-System-Threading) · [English](EN-CSharp-Using-System-Threading) · [Deutsch](DE-CSharp-Using-System-Threading) · [Français](FR-CSharp-Using-System-Threading) · [Italiano](IT-CSharp-Using-System-Threading) · [Español](ES-CSharp-Using-System-Threading) · [繁體中文](ZH-TW-CSharp-Using-System-Threading) · [日本語](JA-CSharp-Using-System-Threading) · [한국어](KO-CSharp-Using-System-Threading)

# `using System.Threading;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Proporciona primitivas de cancelación, sincronización y coordinación de subprocesos.

Tipo representativo `CancellationTokenSource`.

## Cuándo usarlo

Pasa `CancellationTokenSource.Token` a una operación larga para detenerla al cerrar una ventana o pulsar Cancelar.

## Disponibilidad en el motor

- Se importa automáticamente en .csx `using System.Threading;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

## Ejemplo breve · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

## Temas relacionados

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
