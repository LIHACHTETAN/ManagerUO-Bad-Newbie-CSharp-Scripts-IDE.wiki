[Українська](CSharp-Using-ClassicUO-Network-Socket) · [Русский](RU-CSharp-Using-ClassicUO-Network-Socket) · [English](EN-CSharp-Using-ClassicUO-Network-Socket) · [Deutsch](DE-CSharp-Using-ClassicUO-Network-Socket) · [Français](FR-CSharp-Using-ClassicUO-Network-Socket) · [Italiano](IT-CSharp-Using-ClassicUO-Network-Socket) · [Español](ES-CSharp-Using-ClassicUO-Network-Socket) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Network-Socket) · [日本語](JA-CSharp-Using-ClassicUO-Network-Socket) · [한국어](KO-CSharp-Using-ClassicUO-Network-Socket)

# `using ClassicUO.Network.Socket;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Transporttypen für die Socket-Schicht des Clients.

Beispieltyp `SocketWrapperType`.

## Wann verwenden

Lies die unterstützten Transportnamen für einen Diagnosebericht aus.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Network.Socket;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
