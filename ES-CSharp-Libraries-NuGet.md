[Українська](CSharp-Libraries-NuGet) · [Русский](RU-CSharp-Libraries-NuGet) · [English](EN-CSharp-Libraries-NuGet) · [Deutsch](DE-CSharp-Libraries-NuGet) · [Français](FR-CSharp-Libraries-NuGet) · [Italiano](IT-CSharp-Libraries-NuGet) · [Español](ES-CSharp-Libraries-NuGet) · [繁體中文](ZH-TW-CSharp-Libraries-NuGet) · [日本語](JA-CSharp-Libraries-NuGet) · [한국어](KO-CSharp-Libraries-NuGet)

# Bibliotecas, proyectos y NuGet

[Bibliotecas del motor C#](ES-CSharp-Engine-Libraries)

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

La biblioteca `.dll` contiene tipos compilados. Un `.csproj` normal puede hacer referencia a otro proyecto, una biblioteca local o un paquete NuGet. `using` conecta los nombres pero no agrega el ensamblaje que falta; La dependencia debe estar disponible para el compilador al inicio.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(System.Math.Abs(-3));
```

Resultado:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```xml
<ItemGroup>
  <ProjectReference Include="../Shared/Shared.csproj" />
  <Reference Include="LocalLibrary">
    <HintPath>lib/LocalLibrary.dll</HintPath>
  </Reference>
</ItemGroup>
```

En un proyecto estándar, la dependencia NuGet se declara como `PackageReference` con la versión seleccionada. `dotnet restore` restaura paquetes, `dotnet build` compila el proyecto. Para trabajar con `.csproj` necesitas SDK; tiempo de ejecución regular y SDK resuelven diferentes problemas.

Para el script `.csx`, existen directivas `#r` para la referencia del ensamblado y `#load` para el script fuente si lo configura el host. El método de conexión para el juego API y el punto de entrada del proyecto del usuario se describen por separado en las plantillas IDE. No cree un segundo objeto de sesión de juego independiente dentro de la biblioteca.

Documentación oficial: [Bibliotecas, Proyectos y NuGet - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
