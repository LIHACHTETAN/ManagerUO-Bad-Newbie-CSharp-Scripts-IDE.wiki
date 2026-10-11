[Українська](CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Русский](RU-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [English](EN-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Deutsch](DE-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Français](FR-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Italiano](IT-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [Español](ES-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [繁體中文](ZH-TW-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [日本語](JA-CSharp-Keyword-unmanaged-function-pointer-calling-convention) · [한국어](KO-CSharp-Keyword-unmanaged-function-pointer-calling-convention)

# C#: `unmanaged` – Funktionszeiger-Aufrufkonvention

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

„unmanaged“ für den Typ „delegate*“ gibt eine nicht verwaltete Aufrufkonvention an. Ohne Auflistung kommt die Plattformvereinbarung zur Anwendung; Cdecl kann explizit in eckigen Klammern angegeben werden. Eine statische C#-Methode mit UnmanagedCallersOnly wird über einen kompatiblen nicht verwalteten Zeiger anstelle eines normalen verwalteten Aufrufs aufgerufen. Das Projekt erlaubt unsichere Blöcke.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    delegate* unmanaged[Cdecl]<int, int> twice = &Tools.Twice;
    System.Console.WriteLine(twice(4));
}
static class Tools { [System.Runtime.InteropServices.UnmanagedCallersOnly(CallConvs = new[] { typeof(System.Runtime.CompilerServices.CallConvCdecl) })] public static int Twice(int value) => value * 2; }
```

Aktivieren Sie `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` im Projekt. Der Zeiger ist nur im gezeigten Bereich gültig.

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
delegate* unmanaged<int, int> operation = &Transform;
delegate* unmanaged[Cdecl]<int, int> callback = &TransformCdecl;
```

## Ein Anruf mit einer nicht verwalteten Plattformvereinbarung

Datei `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

Datei `Program.cs`:

```csharp
using System;
using System.Runtime.InteropServices;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* unmanaged<int, int> doubleValue = &DoubleValue;
        Console.WriteLine(doubleValue(12));
    }
    [UnmanagedCallersOnly]
    private static int DoubleValue(int value) => value * 2;
}
```

Ergebnis:

```text
24
```

## Ein Rückruf mit einer explizit angegebenen Cdecl-Konvention

Datei `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

</Project>
```

Datei `Program.cs`:

```csharp
using System;
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

internal static unsafe class Program
{
    public static void Main()
    {
        delegate* unmanaged[Cdecl]<int, int, int> callback = &Difference;
        int result = InvokeCallback(callback, 14, 5);
        Console.WriteLine(result);
    }
    private static int InvokeCallback(delegate* unmanaged[Cdecl]<int, int, int> callback,
        int left, int right) => callback(left, right);
    [UnmanagedCallersOnly(CallConvs = new[] { typeof(CallConvCdecl) })]
    private static int Difference(int left, int right) => left - right;
}
```

Ergebnis:

```text
9
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#function-pointers).
