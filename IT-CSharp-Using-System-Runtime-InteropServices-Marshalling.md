[Українська](CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Marshalling)

# `using System.Runtime.InteropServices.Marshalling;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Configura la conversione dei dati tra codice gestito e nativo mediante il codice di interoperabilità generato.

Tipo rappresentativo `MarshalUsingAttribute`.

## Quando usarlo

Usa `MarshalUsingAttribute` per una conversione esplicita verso un parametro nativo, ad esempio da stringa .NET a UTF-8.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.Marshalling;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
