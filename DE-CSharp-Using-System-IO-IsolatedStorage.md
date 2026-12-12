[Українська](CSharp-Using-System-IO-IsolatedStorage) · [Русский](RU-CSharp-Using-System-IO-IsolatedStorage) · [English](EN-CSharp-Using-System-IO-IsolatedStorage) · [Deutsch](DE-CSharp-Using-System-IO-IsolatedStorage) · [Français](FR-CSharp-Using-System-IO-IsolatedStorage) · [Italiano](IT-CSharp-Using-System-IO-IsolatedStorage) · [Español](ES-CSharp-Using-System-IO-IsolatedStorage) · [繁體中文](ZH-TW-CSharp-Using-System-IO-IsolatedStorage) · [日本語](JA-CSharp-Using-System-IO-IsolatedStorage) · [한국어](KO-CSharp-Using-System-IO-IsolatedStorage)

# `using System.IO.IsolatedStorage;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Organisiert den Anwendungsspeicher anhand definierter Isolationsbereiche.

Beispieltyp `IsolatedStorageFile`.

## Wann verwenden

Nutzen Sie `IsolatedStorageScope` in Kompatibilitätscode, der einen eigenen Dateispeicher pro Benutzer oder Assembly beibehält.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.IsolatedStorage;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.IsolatedStorage.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.IsolatedStorage.dll`

## Kurzes Beispiel · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

## Verwandte Themen

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
