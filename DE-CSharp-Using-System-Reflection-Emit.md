[Українська](CSharp-Using-System-Reflection-Emit) · [Русский](RU-CSharp-Using-System-Reflection-Emit) · [English](EN-CSharp-Using-System-Reflection-Emit) · [Deutsch](DE-CSharp-Using-System-Reflection-Emit) · [Français](FR-CSharp-Using-System-Reflection-Emit) · [Italiano](IT-CSharp-Using-System-Reflection-Emit) · [Español](ES-CSharp-Using-System-Reflection-Emit) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Emit) · [日本語](JA-CSharp-Using-System-Reflection-Emit) · [한국어](KO-CSharp-Using-System-Reflection-Emit)

# `using System.Reflection.Emit;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Erstellt Methoden zur Laufzeit und erzeugt IL für generierten Code.

Beispieltyp `DynamicMethod`.

## Wann verwenden

Erzeugen Sie auf einer Laufzeit mit dynamischem Code per `DynamicMethod` einen kleinen IL-Delegaten für wiederholte Aufrufe.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection.Emit;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

## Verwandte Themen

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
