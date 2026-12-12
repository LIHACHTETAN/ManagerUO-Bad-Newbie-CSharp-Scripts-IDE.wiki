[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Directives, language version and compilation options

The bundled Roslyn 5.9 compiler resolves `LanguageVersion.Latest` to C# 14 for individual `.cs` and `.csx` files in the scripting engine. For `.csproj` files, the engine takes the SDK’s evaluated `LangVersion` for the project. The `dotnet run --file` command handles file-based `#:` directives. [C# 14 features](EN-CSharp-14-Examples) · [Compiler options](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

Directives start with `#` at the beginning of the line: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. They control compilation or diagnostics. `#region` organizes the editor, but does not create a scope.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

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

Result:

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

A typical project defines `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` and other properties in `.csproj`. The syntax is determined by the compiler, and the available API is also determined by the target platform and dependencies.

Of the modern features of C#, raw strings, collection expressions, primary constructors, list patterns, `required`, advanced ref capabilities, extensions and properties with `field` are important. For exact terms of a particular version, use the official history of the language; preview capabilities are enabled by a separate project parameter.

Official documentation: [Directives, language version and compilation options - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
