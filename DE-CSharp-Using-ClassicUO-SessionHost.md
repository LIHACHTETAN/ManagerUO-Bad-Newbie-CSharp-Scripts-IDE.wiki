[Українська](CSharp-Using-ClassicUO-SessionHost) · [Русский](RU-CSharp-Using-ClassicUO-SessionHost) · [English](EN-CSharp-Using-ClassicUO-SessionHost) · [Deutsch](DE-CSharp-Using-ClassicUO-SessionHost) · [Français](FR-CSharp-Using-ClassicUO-SessionHost) · [Italiano](IT-CSharp-Using-ClassicUO-SessionHost) · [Español](ES-CSharp-Using-ClassicUO-SessionHost) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-SessionHost) · [日本語](JA-CSharp-Using-ClassicUO-SessionHost) · [한국어](KO-CSharp-Using-ClassicUO-SessionHost)

# `using ClassicUO.SessionHost;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Öffentliche Einstiegstypen für Sitzungswerkzeuge im Host.

Beispieltyp `SessionTools`.

## Wann verwenden

Ermittle, welche Prozessbaugruppe SessionTools bereitstellt.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.SessionHost;`
- Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.SessionHost.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
