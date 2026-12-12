[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# Bibliotecas del motor C#

[Espacios de nombres de C#](ES-CSharp-Using-Index)

Los scripts se ejecutan en .NET 10. Los ensamblados disponibles dependen del proceso que solicita la compilación. El cliente autónomo, la sesión en segundo plano y el editor sin conexión pueden proporcionar referencias distintas.

Para las acciones del juego, usa la API pública `UO.*` de `ClassicUO.CSharp.dll`. El editor sin conexión puede comprobar la sintaxis y los tipos. Las acciones del juego requieren una sesión activa. `InjectionScript.dll` contiene la capa de compatibilidad `InjectionScript.Runtime`.

- [Comandos de juego `UO`](ES-Runtime-API-Alphabetical-Index)
- [Ensamblados y NuGet](ES-CSharp-Libraries-NuGet)

El motor importa automáticamente estos espacios de nombres en los scripts `.csx`.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` habilita los nombres de los ensamblados ya referenciados. Para agregar una DLL, usa `#r` si el host lo admite o añade una referencia en el archivo `.csproj`. Una directiva `using` suele ser suficiente para `System.Globalization` y `System.Text.RegularExpressions`.

## Ejemplo con la biblioteca estándar

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

Imprime `123` en la salida del script.

## Ensamblados internos de la distribución

`cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll` y `ClassicUO.Utility.dll` pertenecen al cliente y al motor. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll` y `ClassicUO.SessionTools.dll` sirven a Manager, las sesiones en segundo plano y el editor. Sus tipos internos pueden cambiar entre versiones.

## Documentación de las bibliotecas

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
