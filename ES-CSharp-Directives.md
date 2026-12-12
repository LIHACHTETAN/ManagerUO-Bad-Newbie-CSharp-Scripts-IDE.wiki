[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Directivas, versión de idioma y opciones de compilación.

El compilador Roslyn 5.9 incluido resuelve `LanguageVersion.Latest` como C# 14 para archivos `.cs` y `.csx` individuales del motor. Para `.csproj`, el motor usa el valor de `LangVersion` que el SDK evalúa para ese proyecto. El comando `dotnet run --file` procesa las directivas `#:` de aplicaciones basadas en archivos. [Características de C# 14](ES-CSharp-14-Examples) · [Opciones del compilador](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

Las directivas comienzan con `#` al principio de la línea: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Controlan la compilación o el diagnóstico. `#region` organiza el editor, pero no crea un alcance.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Resultado:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

```csharp
#nullable enable
string? name = null;
UO.Print(name ?? "unknown");
```

```csharp
#if DEBUG
UO.Print("Debug configuration");
#else
UO.Print("Regular configuration");
#endif
```

Un proyecto típico define `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` y otras propiedades en `.csproj`. La sintaxis la determina el compilador y el API disponible también lo determina la plataforma de destino y las dependencias.

De las características modernas de C#, son importantes las cadenas sin formato, expresiones de colección, constructores primarios, patrones de lista, `required`, capacidades de referencia avanzadas, extensiones y propiedades con `field`. Para conocer los términos exactos de una versión particular, utilice la historia oficial del idioma; Las capacidades de vista previa se habilitan mediante un parámetro de proyecto independiente.

Documentación oficial: [Directivas, versión de idioma y opciones de compilación - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
