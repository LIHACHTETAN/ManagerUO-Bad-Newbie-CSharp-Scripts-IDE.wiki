[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Reproduce sonidos WAV y sonidos del sistema de Windows.

Tipo representativo `SoundPlayer`.

## Cuándo usarlo

Configura `SoundPlayer.SoundLocation` para una notificación breve WAV de Windows que la aplicación reproducirá por separado.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Media;`
- Ensamblados `System.Windows.Extensions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Windows.Extensions.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## Temas relacionados

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
