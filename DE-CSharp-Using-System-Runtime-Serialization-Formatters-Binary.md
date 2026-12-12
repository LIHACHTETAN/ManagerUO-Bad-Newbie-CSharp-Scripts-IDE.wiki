[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Kennzeichnet die obsolete BinaryFormatter-API für Migrationsarbeiten.

Beispieltyp `BinaryFormatter`.

## Wann verwenden

Suchen Sie bei der Migration eines alten Formats nach `BinaryFormatter` und planen Sie einen unterstützten Ersatz mit explizitem Schema.

Die integrierten Serialisierungsmethoden von BinaryFormatter lösen unter .NET 10 PlatformNotSupportedException aus.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.Formatters.Binary;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Runtime.Serialization.Formatters.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Runtime.Serialization.Formatters.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## Verwandte Themen

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
