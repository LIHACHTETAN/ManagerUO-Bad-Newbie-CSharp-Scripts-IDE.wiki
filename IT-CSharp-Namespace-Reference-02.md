# Spazi dei nomi C# 2

<a name="entry-csharp-using-system-drawing-drawing2d"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d)

<a name="entry-csharp-using-system-drawing-drawing2d-using-systemdrawingdrawing2d"></a>
## `using System.Drawing.Drawing2D;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-drawing2d-scopo"></a>
### Scopo

Tracciati, trasformazioni e opzioni di rendering 2D per Windows GDI+.

Tipo rappresentativo `SmoothingMode`.

<a name="entry-csharp-using-system-drawing-drawing2d-quando-usarlo"></a>
### Quando usarlo

Scegli l’antialiasing prima di disegnare forme vettoriali con System.Drawing.Common.

<a name="entry-csharp-using-system-drawing-drawing2d-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Drawing.Drawing2D;`
- Assembly `System.Drawing.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-drawing2d-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

<a name="entry-csharp-using-system-drawing-drawing2d-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

<a name="entry-csharp-using-system-drawing-drawing2d-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-imaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-imaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging)

<a name="entry-csharp-using-system-drawing-imaging-using-systemdrawingimaging"></a>
## `using System.Drawing.Imaging;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-imaging-scopo"></a>
### Scopo

Disposizione dei pixel, codec e tipi di trasformazione delle immagini.

Tipo rappresentativo `PixelFormat`.

<a name="entry-csharp-using-system-drawing-imaging-quando-usarlo"></a>
### Quando usarlo

Scegli un formato con canali separati per alfa, rosso, verde e blu.

<a name="entry-csharp-using-system-drawing-imaging-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Drawing.Imaging;`
- Assembly `System.Drawing.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-imaging-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

<a name="entry-csharp-using-system-drawing-imaging-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

<a name="entry-csharp-using-system-drawing-imaging-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-printing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-printing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing)

<a name="entry-csharp-using-system-drawing-printing-using-systemdrawingprinting"></a>
## `using System.Drawing.Printing;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-printing-scopo"></a>
### Scopo

Impaginazione, impostazioni e processi di stampa di Windows.

Tipo rappresentativo `Duplex`.

<a name="entry-csharp-using-system-drawing-printing-quando-usarlo"></a>
### Quando usarlo

Specifica il lato di rilegatura o la stampa su un solo lato prima di accedere alla stampante.

<a name="entry-csharp-using-system-drawing-printing-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Drawing.Printing;`
- Assembly `System.Drawing.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-drawing-printing-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

<a name="entry-csharp-using-system-drawing-printing-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

<a name="entry-csharp-using-system-drawing-printing-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-text"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text)

<a name="entry-csharp-using-system-drawing-text-using-systemdrawingtext"></a>
## `using System.Drawing.Text;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-text-scopo"></a>
### Scopo

Suggerimenti di rendering del testo e raccolte di font di GDI+.

Tipo rappresentativo `TextRenderingHint`.

<a name="entry-csharp-using-system-drawing-text-quando-usarlo"></a>
### Quando usarlo

Scegli l’antialiasing di una didascalia in un’applicazione di disegno Windows.

<a name="entry-csharp-using-system-drawing-text-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Drawing.Text;`
- Assembly `System.Drawing.Common.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-text-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

<a name="entry-csharp-using-system-drawing-text-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

<a name="entry-csharp-using-system-drawing-text-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing)

<a name="entry-csharp-using-system-drawing-using-systemdrawing"></a>
## `using System.Drawing;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-scopo"></a>
### Scopo

Geometria 2D e colore. L’esempio usa le primitive portabili.

Tipo rappresentativo `Rectangle`.

<a name="entry-csharp-using-system-drawing-quando-usarlo"></a>
### Quando usarlo

Verifica se un punto ricade nel rettangolo dell’interfaccia prima di disegnare o instradare l’input.

<a name="entry-csharp-using-system-drawing-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Drawing;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

<a name="entry-csharp-using-system-drawing-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

<a name="entry-csharp-using-system-drawing-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

<a name="entry-csharp-using-system-drawing-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`


<a name="entry-csharp-using-system-dynamic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic)

<a name="entry-csharp-using-system-dynamic-using-systemdynamic"></a>
## `using System.Dynamic;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-dynamic-scopo"></a>
### Scopo

Astrazioni di binding dinamico e oggetti estendibili.

Tipo rappresentativo `ExpandoObject`.

<a name="entry-csharp-using-system-dynamic-quando-usarlo"></a>
### Quando usarlo

Crea un oggetto temporaneo i cui membri vengono aggiunti a runtime da un adattatore di compatibilità.

<a name="entry-csharp-using-system-dynamic-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Dynamic;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Linq.Expressions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-dynamic-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

<a name="entry-csharp-using-system-dynamic-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

<a name="entry-csharp-using-system-dynamic-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`


<a name="entry-csharp-using-system-formats-asn1"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1)

<a name="entry-csharp-using-system-formats-asn1-using-systemformatsasn1"></a>
## `using System.Formats.Asn1;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-asn1-scopo"></a>
### Scopo

Lettori e scrittori binari ASN.1 per BER, CER e DER.

Tipo rappresentativo `AsnReader`.

<a name="entry-csharp-using-system-formats-asn1-quando-usarlo"></a>
### Quando usarlo

Decodifica un campo intero DER da un certificato locale o da dati di prova.

<a name="entry-csharp-using-system-formats-asn1-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Formats.Asn1;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Formats.Asn1.dll`

<a name="entry-csharp-using-system-formats-asn1-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

<a name="entry-csharp-using-system-formats-asn1-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

<a name="entry-csharp-using-system-formats-asn1-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`


<a name="entry-csharp-using-system-formats-tar"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar)

<a name="entry-csharp-using-system-formats-tar-using-systemformatstar"></a>
## `using System.Formats.Tar;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-tar-scopo"></a>
### Scopo

Lettura e scrittura di intestazioni ed elementi negli archivi TAR.

Tipo rappresentativo `TarWriter`.

<a name="entry-csharp-using-system-formats-tar-quando-usarlo"></a>
### Quando usarlo

Crea un piccolo archivio in memoria prima di salvarne o trasferirne i byte.

<a name="entry-csharp-using-system-formats-tar-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Formats.Tar;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Formats.Tar.dll`

<a name="entry-csharp-using-system-formats-tar-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

<a name="entry-csharp-using-system-formats-tar-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

<a name="entry-csharp-using-system-formats-tar-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`


<a name="entry-csharp-using-system-io-compression"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression)

<a name="entry-csharp-using-system-io-compression-using-systemiocompression"></a>
## `using System.IO.Compression;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-compression-scopo"></a>
### Scopo

Comprime i flussi e crea o legge archivi ZIP.

Tipo rappresentativo `ZipArchive`.

<a name="entry-csharp-using-system-io-compression-quando-usarlo"></a>
### Quando usarlo

Per riunire più file in uno ZIP, assegna un nome a ogni voce con `ZipArchive.CreateEntry` e chiudi l’archivio con `Dispose` per completarne la scrittura.

<a name="entry-csharp-using-system-io-compression-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.IO.Compression;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

<a name="entry-csharp-using-system-io-compression-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

<a name="entry-csharp-using-system-io-compression-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

<a name="entry-csharp-using-system-io-compression-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-enumeration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration)

<a name="entry-csharp-using-system-io-enumeration-using-systemioenumeration"></a>
## `using System.IO.Enumeration;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-enumeration-scopo"></a>
### Scopo

Verifica i nomi dei file rispetto a modelli e supporta l’enumerazione personalizzata delle directory.

Tipo rappresentativo `FileSystemName`.

<a name="entry-csharp-using-system-io-enumeration-quando-usarlo"></a>
### Quando usarlo

Durante la scansione di una directory, usa `FileSystemName.MatchesSimpleExpression` per selezionare i nomi `.csx` e imposta la distinzione tra maiuscole e minuscole secondo le regole del progetto.

<a name="entry-csharp-using-system-io-enumeration-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.IO.Enumeration;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-io-enumeration-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

<a name="entry-csharp-using-system-io-enumeration-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

<a name="entry-csharp-using-system-io-enumeration-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-isolatedstorage"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage)

<a name="entry-csharp-using-system-io-isolatedstorage-using-systemioisolatedstorage"></a>
## `using System.IO.IsolatedStorage;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-isolatedstorage-scopo"></a>
### Scopo

Organizza l’archiviazione delle applicazioni in base agli ambiti di isolamento.

Tipo rappresentativo `IsolatedStorageFile`.

<a name="entry-csharp-using-system-io-isolatedstorage-quando-usarlo"></a>
### Quando usarlo

Usa `IsolatedStorageScope` nel codice di compatibilità che mantiene un archivio di file separato per utente o per assembly.

<a name="entry-csharp-using-system-io-isolatedstorage-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.IO.IsolatedStorage;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.IsolatedStorage.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.IsolatedStorage.dll`

<a name="entry-csharp-using-system-io-isolatedstorage-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

<a name="entry-csharp-using-system-io-isolatedstorage-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

<a name="entry-csharp-using-system-io-isolatedstorage-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-memorymappedfiles"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles)

<a name="entry-csharp-using-system-io-memorymappedfiles-using-systemiomemorymappedfiles"></a>
## `using System.IO.MemoryMappedFiles;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-memorymappedfiles-scopo"></a>
### Scopo

Mappa una regione in memoria per accedere ai dati binari tramite offset.

Tipo rappresentativo `MemoryMappedFile`.

<a name="entry-csharp-using-system-io-memorymappedfiles-quando-usarlo"></a>
### Quando usarlo

Usa una vista mappata per accedere ripetutamente a campi binari a offset noti, verificando che l’intervallo richiesto rientri nella vista.

<a name="entry-csharp-using-system-io-memorymappedfiles-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.IO.MemoryMappedFiles;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.MemoryMappedFiles.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.MemoryMappedFiles.dll`

<a name="entry-csharp-using-system-io-memorymappedfiles-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

<a name="entry-csharp-using-system-io-memorymappedfiles-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

<a name="entry-csharp-using-system-io-memorymappedfiles-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-packaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging)

<a name="entry-csharp-using-system-io-packaging-using-systemiopackaging"></a>
## `using System.IO.Packaging;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-packaging-scopo"></a>
### Scopo

Legge o scrive pacchetti composti da parti e relazioni, come i contenitori Open XML.

Tipo rappresentativo `Package`.

<a name="entry-csharp-using-system-io-packaging-quando-usarlo"></a>
### Quando usarlo

Usa `Package` per trovare o creare relazioni tra le parti di un documento Open XML.

<a name="entry-csharp-using-system-io-packaging-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.IO.Packaging;`
- Assembly `System.IO.Packaging.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Packaging.dll`

<a name="entry-csharp-using-system-io-packaging-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

<a name="entry-csharp-using-system-io-packaging-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

<a name="entry-csharp-using-system-io-packaging-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipelines"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines)

<a name="entry-csharp-using-system-io-pipelines-using-systemiopipelines"></a>
## `using System.IO.Pipelines;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipelines-scopo"></a>
### Scopo

Collega produttori e consumatori di sequenze di byte con buffer.

Tipo rappresentativo `Pipe`.

<a name="entry-csharp-using-system-io-pipelines-quando-usarlo"></a>
### Quando usarlo

Usa `Pipe` quando un componente produce blocchi di byte analizzati gradualmente da un altro, poi segnala i byte consumati con `AdvanceTo`.

<a name="entry-csharp-using-system-io-pipelines-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.IO.Pipelines;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.Pipelines.dll`

<a name="entry-csharp-using-system-io-pipelines-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

<a name="entry-csharp-using-system-io-pipelines-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

<a name="entry-csharp-using-system-io-pipelines-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes)

<a name="entry-csharp-using-system-io-pipes-using-systemiopipes"></a>
## `using System.IO.Pipes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipes-scopo"></a>
### Scopo

Fornisce pipe anonime e denominate per la comunicazione tra processi locali.

Tipo rappresentativo `NamedPipeClientStream`.

<a name="entry-csharp-using-system-io-pipes-quando-usarlo"></a>
### Quando usarlo

Usa `NamedPipeClientStream` quando un processo client si connette a un servizio locale tramite un nome di pipe concordato.

<a name="entry-csharp-using-system-io-pipes-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.IO.Pipes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.Pipes.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

<a name="entry-csharp-using-system-io-pipes-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

<a name="entry-csharp-using-system-io-pipes-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

<a name="entry-csharp-using-system-io-pipes-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-ports"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports)

<a name="entry-csharp-using-system-io-ports-using-systemioports"></a>
## `using System.IO.Ports;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-ports-scopo"></a>
### Scopo

Configura l’accesso ai dispositivi seriali tramite porte COM.

Tipo rappresentativo `SerialPort`.

<a name="entry-csharp-using-system-io-ports-quando-usarlo"></a>
### Quando usarlo

Configura un dispositivo seriale locale con `SerialPort` e verifica baud rate, parità e altre impostazioni nella documentazione prima di aprire la porta.

<a name="entry-csharp-using-system-io-ports-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.IO.Ports;`
- Assembly `System.IO.Ports.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Ports.dll`

<a name="entry-csharp-using-system-io-ports-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

<a name="entry-csharp-using-system-io-ports-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

<a name="entry-csharp-using-system-io-ports-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions-interpreter"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter)

<a name="entry-csharp-using-system-linq-expressions-interpreter-using-systemlinqexpressionsinterpreter"></a>
## `using System.Linq.Expressions.Interpreter;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-interpreter-scopo"></a>
### Scopo

Contiene l’infrastruttura dell’interprete per gli alberi di espressioni.

Tipo rappresentativo `LightLambda`.

<a name="entry-csharp-using-system-linq-expressions-interpreter-quando-usarlo"></a>
### Quando usarlo

Se la generazione di codice è limitata, usa `Compile(preferInterpretation: true)` su un albero compatibile e verifica il comportamento nel runtime di destinazione.

<a name="entry-csharp-using-system-linq-expressions-interpreter-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Linq.Expressions.Interpreter;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-interpreter-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions)

<a name="entry-csharp-using-system-linq-expressions-using-systemlinqexpressions"></a>
## `using System.Linq.Expressions;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-scopo"></a>
### Scopo

Costruisce alberi di espressioni ispezionabili per query o regole dinamiche.

Tipo rappresentativo `Expression`.

<a name="entry-csharp-using-system-linq-expressions-quando-usarlo"></a>
### Quando usarlo

Usa `Expression<Func<…>>` per una condizione che il generatore di query deve ispezionare o che costruisci prima di compilarla in un delegato.

<a name="entry-csharp-using-system-linq-expressions-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Linq.Expressions;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Linq.Expressions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

<a name="entry-csharp-using-system-linq-expressions-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

<a name="entry-csharp-using-system-linq-expressions-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-media"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-media)

<a name="entry-csharp-using-system-media-using-systemmedia"></a>
## `using System.Media;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-media-scopo"></a>
### Scopo

Riproduce suoni WAV e segnali acustici di sistema di Windows.

Tipo rappresentativo `SoundPlayer`.

<a name="entry-csharp-using-system-media-quando-usarlo"></a>
### Quando usarlo

Imposta `SoundPlayer.SoundLocation` per una breve notifica WAV di Windows che l’applicazione riprodurrà separatamente.

<a name="entry-csharp-using-system-media-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Media;`
- Assembly `System.Windows.Extensions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-media-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

<a name="entry-csharp-using-system-media-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

<a name="entry-csharp-using-system-media-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-cache"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache)

<a name="entry-csharp-using-system-net-cache-using-systemnetcache"></a>
## `using System.Net.Cache;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-cache-scopo"></a>
### Scopo

Contiene i criteri di cache della precedente API WebRequest.

Tipo rappresentativo `HttpRequestCachePolicy`.

<a name="entry-csharp-using-system-net-cache-quando-usarlo"></a>
### Quando usarlo

Usa `HttpRequestCachePolicy` per diagnosticare il ricaricamento delle risorse in una vecchia integrazione `WebRequest`.

<a name="entry-csharp-using-system-net-cache-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Cache;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

<a name="entry-csharp-using-system-net-cache-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

<a name="entry-csharp-using-system-net-cache-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

<a name="entry-csharp-using-system-net-cache-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-headers"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers)

<a name="entry-csharp-using-system-net-http-headers-using-systemnethttpheaders"></a>
## `using System.Net.Http.Headers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-headers-scopo"></a>
### Scopo

Analizza e formatta le intestazioni HTTP tipizzate.

Tipo rappresentativo `MediaTypeHeaderValue`.

<a name="entry-csharp-using-system-net-http-headers-quando-usarlo"></a>
### Quando usarlo

Usa `MediaTypeHeaderValue` per leggere separatamente tipo di supporto e codifica dei caratteri da un’intestazione `Content-Type` ricevuta.

<a name="entry-csharp-using-system-net-http-headers-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http.Headers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-headers-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

<a name="entry-csharp-using-system-net-http-headers-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

<a name="entry-csharp-using-system-net-http-headers-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json)

<a name="entry-csharp-using-system-net-http-json-using-systemnethttpjson"></a>
## `using System.Net.Http.Json;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-json-scopo"></a>
### Scopo

Serializza il corpo delle richieste HTTP e deserializza le risposte JSON.

Tipo rappresentativo `JsonContent`.

<a name="entry-csharp-using-system-net-http-json-quando-usarlo"></a>
### Quando usarlo

Usa `JsonContent.Create` per convertire dati tipizzati in un corpo HTTP JSON e controllare il risultato prima dell’invio.

<a name="entry-csharp-using-system-net-http-json-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http.Json;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.Json.dll`

<a name="entry-csharp-using-system-net-http-json-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

<a name="entry-csharp-using-system-net-http-json-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

<a name="entry-csharp-using-system-net-http-json-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics)

<a name="entry-csharp-using-system-net-http-metrics-using-systemnethttpmetrics"></a>
## `using System.Net.Http.Metrics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-metrics-scopo"></a>
### Scopo

Aggiunge etichette di contesto alle metriche del client HTTP.

Tipo rappresentativo `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-quando-usarlo"></a>
### Quando usarlo

Usa `HttpMetricsEnrichmentContext` per aggiungere una metrica HTTP con etichetta a bassa cardinalità, come il nome della funzionalità.

<a name="entry-csharp-using-system-net-http-metrics-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http.Metrics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-metrics-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

<a name="entry-csharp-using-system-net-http-metrics-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

<a name="entry-csharp-using-system-net-http-metrics-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http)

<a name="entry-csharp-using-system-net-http-using-systemnethttp"></a>
## `using System.Net.Http;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-scopo"></a>
### Scopo

Crea richieste HTTP e legge le risposte con supporto per l’annullamento e lo streaming.

Tipo rappresentativo `HttpClient`.

<a name="entry-csharp-using-system-net-http-quando-usarlo"></a>
### Quando usarlo

Crea un `HttpRequestMessage` per impostare metodo, URL o intestazioni prima di inviarlo tramite un `HttpClient` riutilizzato.

<a name="entry-csharp-using-system-net-http-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

<a name="entry-csharp-using-system-net-http-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

<a name="entry-csharp-using-system-net-http-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mail"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail)

<a name="entry-csharp-using-system-net-mail-using-systemnetmail"></a>
## `using System.Net.Mail;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mail-scopo"></a>
### Scopo

Rappresenta indirizzi e-mail, messaggi, allegati e il trasporto SMTP precedente.

Tipo rappresentativo `MailMessage`.

<a name="entry-csharp-using-system-net-mail-quando-usarlo"></a>
### Quando usarlo

Usa `MailMessage` per preparare destinatari, oggetto e corpo di una notifica e mostrarne l’anteprima prima dell’invio.

<a name="entry-csharp-using-system-net-mail-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Mail;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Mail.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-mail-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

<a name="entry-csharp-using-system-net-mail-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

<a name="entry-csharp-using-system-net-mail-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime)

<a name="entry-csharp-using-system-net-mime-using-systemnetmime"></a>
## `using System.Net.Mime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mime-scopo"></a>
### Scopo

Descrive i tipi di contenuto MIME, la disposizione degli allegati e le codifiche di trasferimento.

Tipo rappresentativo `ContentType`.

<a name="entry-csharp-using-system-net-mime-quando-usarlo"></a>
### Quando usarlo

Analizza la dichiarazione MIME di un allegato di testo con `ContentType` e conserva a parte il valore `charset`.

<a name="entry-csharp-using-system-net-mime-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Mime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Mail.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Mail.dll`

<a name="entry-csharp-using-system-net-mime-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

<a name="entry-csharp-using-system-net-mime-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

<a name="entry-csharp-using-system-net-mime-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-networkinformation"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation)

<a name="entry-csharp-using-system-net-networkinformation-using-systemnetnetworkinformation"></a>
## `using System.Net.NetworkInformation;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-networkinformation-scopo"></a>
### Scopo

Rappresenta gli indirizzi delle interfacce di rete e ottiene statistiche locali.

Tipo rappresentativo `PhysicalAddress`.

<a name="entry-csharp-using-system-net-networkinformation-quando-usarlo"></a>
### Quando usarlo

Usa `PhysicalAddress.Parse` in uno strumento diagnostico per convalidare un indirizzo MAC noto e controlla la lunghezza in byte.

<a name="entry-csharp-using-system-net-networkinformation-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.NetworkInformation;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-networkinformation-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

<a name="entry-csharp-using-system-net-networkinformation-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

<a name="entry-csharp-using-system-net-networkinformation-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer-collaboration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-using-systemnetpeertopeercollaboration"></a>
## `using System.Net.PeerToPeer.Collaboration;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-scopo"></a>
### Scopo

Contiene le autorizzazioni storiche per la collaborazione peer-to-peer.

Tipo rappresentativo `PeerCollaborationPermission`.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-quando-usarlo"></a>
### Quando usarlo

Consulta `PeerCollaborationPermission` quando esamini una vecchia integrazione Windows per contatti e inviti tra peer.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Net.PeerToPeer.Collaboration;`
- Assembly `System.Security.Permissions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-collaboration-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer)

<a name="entry-csharp-using-system-net-peertopeer-using-systemnetpeertopeer"></a>
## `using System.Net.PeerToPeer;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-scopo"></a>
### Scopo

Contiene metadati obsoleti per le autorizzazioni PNRP degli assembly storici.

Tipo rappresentativo `PnrpPermission`.

<a name="entry-csharp-using-system-net-peertopeer-quando-usarlo"></a>
### Quando usarlo

Controlla `PnrpScope` durante il porting di codice .NET Framework che registrava nomi dei peer tramite PNRP.

<a name="entry-csharp-using-system-net-peertopeer-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Net.PeerToPeer;`
- Assembly `System.Security.Permissions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

<a name="entry-csharp-using-system-net-peertopeer-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-quic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic)

<a name="entry-csharp-using-system-net-quic-using-systemnetquic"></a>
## `using System.Net.Quic;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-quic-scopo"></a>
### Scopo

Rappresenta le connessioni QUIC e i flussi che vi sono multiplexati.

Tipo rappresentativo `QuicConnection`.

<a name="entry-csharp-using-system-net-quic-quando-usarlo"></a>
### Quando usarlo

Controlla `QuicConnection.IsSupported` prima di scegliere QUIC e prevedi un altro trasporto se la piattaforma non lo supporta.

<a name="entry-csharp-using-system-net-quic-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Quic;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Quic.dll`

<a name="entry-csharp-using-system-net-quic-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

<a name="entry-csharp-using-system-net-quic-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

<a name="entry-csharp-using-system-net-quic-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security)

<a name="entry-csharp-using-system-net-security-using-systemnetsecurity"></a>
## `using System.Net.Security;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-security-scopo"></a>
### Scopo

Configura TLS e l’autenticazione dei flussi protetti.

Tipo rappresentativo `SslClientAuthenticationOptions`.

<a name="entry-csharp-using-system-net-security-quando-usarlo"></a>
### Quando usarlo

Se l’applicazione gestisce direttamente il TLS client tramite `SslStream`, imposta il nome DNS previsto del server in `SslClientAuthenticationOptions.TargetHost`.

<a name="entry-csharp-using-system-net-security-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Security;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-net-security-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

<a name="entry-csharp-using-system-net-security-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

<a name="entry-csharp-using-system-net-security-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-serversentevents"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents)

<a name="entry-csharp-using-system-net-serversentevents-using-systemnetserversentevents"></a>
## `using System.Net.ServerSentEvents;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-serversentevents-scopo"></a>
### Scopo

Analizza e formatta flussi Server-Sent Events.

Tipo rappresentativo `SseParser`.

<a name="entry-csharp-using-system-net-serversentevents-quando-usarlo"></a>
### Quando usarlo

Usa `SseParser` per leggere un evento completo alla volta se il server mantiene aperto un flusso `text/event-stream`.

<a name="entry-csharp-using-system-net-serversentevents-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.ServerSentEvents;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.ServerSentEvents.dll`

<a name="entry-csharp-using-system-net-serversentevents-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

<a name="entry-csharp-using-system-net-serversentevents-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

<a name="entry-csharp-using-system-net-serversentevents-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-sockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets)

<a name="entry-csharp-using-system-net-sockets-using-systemnetsockets"></a>
## `using System.Net.Sockets;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-sockets-scopo"></a>
### Scopo

Rappresenta gli endpoint di trasporto e i client o server a basso livello basati su socket.

Tipo rappresentativo `Socket`.

<a name="entry-csharp-using-system-net-sockets-quando-usarlo"></a>
### Quando usarlo

Usa `Socket` per un protocollo che richiede controllo esplicito su famiglia di indirizzi, tipo di flusso e I/O TCP.

<a name="entry-csharp-using-system-net-sockets-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.Sockets;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

<a name="entry-csharp-using-system-net-sockets-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

<a name="entry-csharp-using-system-net-sockets-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

<a name="entry-csharp-using-system-net-sockets-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-websockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets)

<a name="entry-csharp-using-system-net-websockets-using-systemnetwebsockets"></a>
## `using System.Net.WebSockets;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-websockets-scopo"></a>
### Scopo

Definisce sessioni, frame e stati di chiusura WebSocket.

Tipo rappresentativo `ClientWebSocket`.

<a name="entry-csharp-using-system-net-websockets-quando-usarlo"></a>
### Quando usarlo

In un client di aggiornamenti in tempo reale, consulta `ClientWebSocket.State` per decidere se leggere dalla connessione bidirezionale o chiuderla.

<a name="entry-csharp-using-system-net-websockets-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net.WebSockets;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

<a name="entry-csharp-using-system-net-websockets-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

<a name="entry-csharp-using-system-net-websockets-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

<a name="entry-csharp-using-system-net-websockets-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net)

<a name="entry-csharp-using-system-net-using-systemnet"></a>
## `using System.Net;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-scopo"></a>
### Scopo

Rappresenta indirizzi IP, endpoint, cookie e configurazioni di connessione.

Tipo rappresentativo `IPAddress`.

<a name="entry-csharp-using-system-net-quando-usarlo"></a>
### Quando usarlo

Per un servizio di test che accetta solo connessioni locali, scegli `IPAddress.Loopback` e una porta in un `IPEndPoint`.

<a name="entry-csharp-using-system-net-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Net;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

<a name="entry-csharp-using-system-net-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

<a name="entry-csharp-using-system-net-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-numerics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics)

<a name="entry-csharp-using-system-numerics-using-systemnumerics"></a>
## `using System.Numerics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-numerics-scopo"></a>
### Scopo

Fornisce interi di dimensioni arbitrarie, numeri complessi e vettori numerici.

Tipo rappresentativo `BigInteger`.

<a name="entry-csharp-using-system-numerics-quando-usarlo"></a>
### Quando usarlo

Usa `BigInteger` per valori oltre `long` e verifica l’intervallo prima di convertirli in un intero di dimensione fissa.

<a name="entry-csharp-using-system-numerics-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Numerics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-numerics-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

<a name="entry-csharp-using-system-numerics-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

<a name="entry-csharp-using-system-numerics-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-emit"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit)

<a name="entry-csharp-using-system-reflection-emit-using-systemreflectionemit"></a>
## `using System.Reflection.Emit;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-emit-scopo"></a>
### Scopo

Crea metodi in fase di esecuzione ed emette IL per il codice generato.

Tipo rappresentativo `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-quando-usarlo"></a>
### Quando usarlo

In un runtime che supporta codice dinamico, usa `DynamicMethod` per creare da IL un piccolo delegato da richiamare più volte.

<a name="entry-csharp-using-system-reflection-emit-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Reflection.Emit;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

<a name="entry-csharp-using-system-reflection-emit-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

<a name="entry-csharp-using-system-reflection-emit-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

<a name="entry-csharp-using-system-reflection-emit-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata-ecma335"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-using-systemreflectionmetadataecma335"></a>
## `using System.Reflection.Metadata.Ecma335;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-scopo"></a>
### Scopo

Crea o decodifica tabelle e token di metadati conformi a ECMA-335.

Tipo rappresentativo `MetadataBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-quando-usarlo"></a>
### Quando usarlo

Usa `MetadataBuilder.GetOrAddString` per ottenere un handle nell’heap delle stringhe per una riga di metadati .NET.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Reflection.Metadata.Ecma335;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-metadata-ecma335-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata)

<a name="entry-csharp-using-system-reflection-metadata-using-systemreflectionmetadata"></a>
## `using System.Reflection.Metadata;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-scopo"></a>
### Scopo

Legge o crea metadati gestiti senza eseguire l’assembly di destinazione.

Tipo rappresentativo `BlobBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-quando-usarlo"></a>
### Quando usarlo

Usa `BlobBuilder` in uno strumento per assembly per creare la sequenza esatta di byte di un blob di metadati.

<a name="entry-csharp-using-system-reflection-metadata-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Reflection.Metadata;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-reflection-metadata-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

<a name="entry-csharp-using-system-reflection-metadata-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-portableexecutable"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable)

<a name="entry-csharp-using-system-reflection-portableexecutable-using-systemreflectionportableexecutable"></a>
## `using System.Reflection.PortableExecutable;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-portableexecutable-scopo"></a>
### Scopo

Ispeziona le intestazioni PE e CLR nei file eseguibili e nelle DLL.

Tipo rappresentativo `PEReader`.

<a name="entry-csharp-using-system-reflection-portableexecutable-quando-usarlo"></a>
### Quando usarlo

Controlla con `PEReader.HasMetadata` se una DLL su disco contiene metadati .NET prima di ispezionare le tabelle.

<a name="entry-csharp-using-system-reflection-portableexecutable-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Reflection.PortableExecutable;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-portableexecutable-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection)

<a name="entry-csharp-using-system-reflection-using-systemreflection"></a>
## `using System.Reflection;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-scopo"></a>
### Scopo

Ispeziona i tipi, gli attributi, i costruttori e i membri CLR.

Tipo rappresentativo `BindingFlags`.

<a name="entry-csharp-using-system-reflection-quando-usarlo"></a>
### Quando usarlo

Cerca una proprietà di un tipo noto a runtime con `GetProperty` e `BindingFlags` espliciti, gestendo l’assenza di corrispondenze.

<a name="entry-csharp-using-system-reflection-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Reflection;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-reflection-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

<a name="entry-csharp-using-system-reflection-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

<a name="entry-csharp-using-system-reflection-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-resources"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources)

<a name="entry-csharp-using-system-resources-using-systemresources"></a>
## `using System.Resources;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-resources-scopo"></a>
### Scopo

Legge, scrive e seleziona risorse compilate localizzate.

Tipo rappresentativo `ResourceWriter`.

<a name="entry-csharp-using-system-resources-quando-usarlo"></a>
### Quando usarlo

Usa `ResourceWriter` per convertire coppie chiave-valore, come le stringhe dell’interfaccia, in dati binari `.resources`.

<a name="entry-csharp-using-system-resources-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Resources;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-resources-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

<a name="entry-csharp-using-system-resources-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

<a name="entry-csharp-using-system-resources-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices)

<a name="entry-csharp-using-system-runtime-compilerservices-using-systemruntimecompilerservices"></a>
## `using System.Runtime.CompilerServices;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-compilerservices-scopo"></a>
### Scopo

Espone attributi e utilità usati dal compilatore e dal runtime.

Tipo rappresentativo `CallerMemberNameAttribute`.

<a name="entry-csharp-using-system-runtime-compilerservices-quando-usarlo"></a>
### Quando usarlo

Applica `[CallerMemberName]` a un parametro facoltativo per passare automaticamente al logger il nome del membro chiamante.

<a name="entry-csharp-using-system-runtime-compilerservices-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.CompilerServices;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-compilerservices-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-compilerservices-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

<a name="entry-csharp-using-system-runtime-compilerservices-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-constrainedexecution"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution)

<a name="entry-csharp-using-system-runtime-constrainedexecution-using-systemruntimeconstrainedexecution"></a>
## `using System.Runtime.ConstrainedExecution;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-constrainedexecution-scopo"></a>
### Scopo

Contiene i contratti di affidabilità storici e i marcatori di esecuzione vincolata.

Tipo rappresentativo `Cer`.

<a name="entry-csharp-using-system-runtime-constrainedexecution-quando-usarlo"></a>
### Quando usarlo

Durante il porting da .NET Framework, verifica `Cer` e le vecchie annotazioni di affidabilità rispetto alle garanzie del runtime di destinazione.

<a name="entry-csharp-using-system-runtime-constrainedexecution-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.ConstrainedExecution;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-constrainedexecution-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-exceptionservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices)

<a name="entry-csharp-using-system-runtime-exceptionservices-using-systemruntimeexceptionservices"></a>
## `using System.Runtime.ExceptionServices;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-exceptionservices-scopo"></a>
### Scopo

Trasmette le informazioni di un’eccezione preservando i dettagli della sua propagazione.

Tipo rappresentativo `ExceptionDispatchInfo`.

<a name="entry-csharp-using-system-runtime-exceptionservices-quando-usarlo"></a>
### Quando usarlo

Usa `ExceptionDispatchInfo.Capture` per rilanciare in seguito un’eccezione conservando le informazioni dello stack originale.

<a name="entry-csharp-using-system-runtime-exceptionservices-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.ExceptionServices;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exceptionservices-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

<a name="entry-csharp-using-system-runtime-exceptionservices-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

<a name="entry-csharp-using-system-runtime-exceptionservices-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-comtypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-using-systemruntimeinteropservicescomtypes"></a>
## `using System.Runtime.InteropServices.ComTypes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-scopo"></a>
### Scopo

Rappresenta interfacce e layout COM per l’interoperabilità con Windows.

Tipo rappresentativo `STATSTG`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-quando-usarlo"></a>
### Quando usarlo

Leggi con `STATSTG.cbSize` la dimensione del flusso restituita da un componente COM Windows tramite `IStream.Stat`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.ComTypes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-java"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java)

<a name="entry-csharp-using-system-runtime-interopservices-java-using-systemruntimeinteropservicesjava"></a>
## `using System.Runtime.InteropServices.Java;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-java-scopo"></a>
### Scopo

Fornisce l’infrastruttura CLR per attraversare il confine con il runtime Java.

Tipo rappresentativo `JavaMarshal`.

<a name="entry-csharp-using-system-runtime-interopservices-java-quando-usarlo"></a>
### Quando usarlo

Consulta `JavaMarshal` se un adattatore deve passare valori tra .NET e Java su un runtime dotato del bridge.

<a name="entry-csharp-using-system-runtime-interopservices-java-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.Java;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-java-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-javascript"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-using-systemruntimeinteropservicesjavascript"></a>
## `using System.Runtime.InteropServices.JavaScript;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-scopo"></a>
### Scopo

Collega .NET e JavaScript nei browser o nei runtime WebAssembly supportati.

Tipo rappresentativo `JSImportAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-quando-usarlo"></a>
### Quando usarlo

Applica `JSImport` alla dichiarazione parziale corrispondente per chiamare una funzione di un modulo JavaScript importato da un’app .NET nel browser.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.JavaScript;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Runtime.InteropServices.JavaScript.dll`

<a name="entry-csharp-using-system-runtime-interopservices-javascript-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-marshalling"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-using-systemruntimeinteropservicesmarshalling"></a>
## `using System.Runtime.InteropServices.Marshalling;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-scopo"></a>
### Scopo

Configura la conversione dei dati tra codice gestito e nativo mediante il codice di interoperabilità generato.

Tipo rappresentativo `MarshalUsingAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-quando-usarlo"></a>
### Quando usarlo

Usa `MarshalUsingAttribute` per una conversione esplicita verso un parametro nativo, ad esempio da stringa .NET a UTF-8.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.Marshalling;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-objectivec"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-using-systemruntimeinteropservicesobjectivec"></a>
## `using System.Runtime.InteropServices.ObjectiveC;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-scopo"></a>
### Scopo

Contiene i tipi di interoperabilità Objective-C con tracciamento per le piattaforme Apple.

Tipo rappresentativo `ObjectiveCTrackedTypeAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-quando-usarlo"></a>
### Quando usarlo

Consulta `ObjectiveCTrackedTypeAttribute` quando esamini i tipi tracciati dal runtime di interoperabilità Objective-C su Apple.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.ObjectiveC;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-swift"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift)

<a name="entry-csharp-using-system-runtime-interopservices-swift-using-systemruntimeinteropservicesswift"></a>
## `using System.Runtime.InteropServices.Swift;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-swift-scopo"></a>
### Scopo

Rappresenta i valori passati secondo la convenzione di chiamata Swift.

Tipo rappresentativo `SwiftError`.

<a name="entry-csharp-using-system-runtime-interopservices-swift-quando-usarlo"></a>
### Quando usarlo

Usa `SwiftError` quando una dichiarazione nativa al confine dell’ABI Swift deve rappresentarne il parametro di errore dedicato.

<a name="entry-csharp-using-system-runtime-interopservices-swift-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices.Swift;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-swift-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices)

<a name="entry-csharp-using-system-runtime-interopservices-using-systemruntimeinteropservices"></a>
## `using System.Runtime.InteropServices;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-scopo"></a>
### Scopo

Fornisce dettagli della piattaforma e descrive l’interoperabilità tra codice gestito e nativo.

Tipo rappresentativo `RuntimeInformation`.

<a name="entry-csharp-using-system-runtime-interopservices-quando-usarlo"></a>
### Quando usarlo

Usa `RuntimeInformation.ProcessArchitecture` per selezionare la build nativa adatta all’architettura del processo in esecuzione.

<a name="entry-csharp-using-system-runtime-interopservices-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-interopservices-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

<a name="entry-csharp-using-system-runtime-interopservices-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-arm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-using-systemruntimeintrinsicsarm"></a>
## `using System.Runtime.Intrinsics.Arm;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-scopo"></a>
### Scopo

Espone istruzioni vettoriali e di elaborazione specifiche di ARM.

Tipo rappresentativo `AdvSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-quando-usarlo"></a>
### Quando usarlo

Controlla `AdvSimd.IsSupported` prima del percorso ARM SIMD e mantieni una variante portabile per gli altri dispositivi.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Intrinsics.Arm;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-arm-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-wasm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-using-systemruntimeintrinsicswasm"></a>
## `using System.Runtime.Intrinsics.Wasm;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-scopo"></a>
### Scopo

Espone istruzioni SIMD compattate per le destinazioni WebAssembly.

Tipo rappresentativo `PackedSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-quando-usarlo"></a>
### Quando usarlo

Controlla `PackedSimd.IsSupported` prima di usare i vettori compattati in una build WebAssembly.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Intrinsics.Wasm;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-x86"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-using-systemruntimeintrinsicsx86"></a>
## `using System.Runtime.Intrinsics.X86;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-scopo"></a>
### Scopo

Espone istruzioni vettoriali e di elaborazione per x86 e x64.

Tipo rappresentativo `Avx2`.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-quando-usarlo"></a>
### Quando usarlo

Usa `Avx2.IsSupported` per selezionare un ciclo AVX2 misurato e mantieni la variante portabile.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Intrinsics.X86;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-x86-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics)

<a name="entry-csharp-using-system-runtime-intrinsics-using-systemruntimeintrinsics"></a>
## `using System.Runtime.Intrinsics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-scopo"></a>
### Scopo

Crea valori vettoriali di larghezza fissa per operazioni parallele sui dati.

Tipo rappresentativo `Vector128`.

<a name="entry-csharp-using-system-runtime-intrinsics-quando-usarlo"></a>
### Quando usarlo

Usa `Vector128` se le misurazioni mostrano che un ciclo critico trae vantaggio dall’elaborazione simultanea di elementi della stessa larghezza.

<a name="entry-csharp-using-system-runtime-intrinsics-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Intrinsics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

<a name="entry-csharp-using-system-runtime-intrinsics-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-loader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader)

<a name="entry-csharp-using-system-runtime-loader-using-systemruntimeloader"></a>
## `using System.Runtime.Loader;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-loader-scopo"></a>
### Scopo

Separa i contesti di caricamento degli assembly e le regole di risoluzione.

Tipo rappresentativo `AssemblyLoadContext`.

<a name="entry-csharp-using-system-runtime-loader-quando-usarlo"></a>
### Quando usarlo

Usa `AssemblyLoadContext.GetLoadContext` per scoprire quale contesto ha caricato un assembly in un’app con plugin.

<a name="entry-csharp-using-system-runtime-loader-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Loader;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-loader-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

<a name="entry-csharp-using-system-runtime-loader-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

<a name="entry-csharp-using-system-runtime-loader-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-remoting"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting)

<a name="entry-csharp-using-system-runtime-remoting-using-systemruntimeremoting"></a>
## `using System.Runtime.Remoting;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-remoting-scopo"></a>
### Scopo

Contiene tipi di compatibilità storici, come ObjectHandle.

Tipo rappresentativo `ObjectHandle`.

<a name="entry-csharp-using-system-runtime-remoting-quando-usarlo"></a>
### Quando usarlo

Usa `ObjectHandle.Unwrap` nel codice di compatibilità se la precedente interfaccia di attivazione restituisce ancora un valore incapsulato.

<a name="entry-csharp-using-system-runtime-remoting-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Remoting;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-remoting-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

<a name="entry-csharp-using-system-runtime-remoting-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

<a name="entry-csharp-using-system-runtime-remoting-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-datacontracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-using-systemruntimeserializationdatacontracts"></a>
## `using System.Runtime.Serialization.DataContracts;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-scopo"></a>
### Scopo

Contiene l’infrastruttura per i metadati dei contratti dati.

Tipo rappresentativo `DataContract`.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-quando-usarlo"></a>
### Quando usarlo

Esamina `DataContract` per diagnosticare l’implementazione del serializzatore o la compatibilità con la rappresentazione del contratto.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.DataContracts;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.DataContractSerialization.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.DataContractSerialization.dll`

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters-binary"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-using-systemruntimeserializationformattersbinary"></a>
## `using System.Runtime.Serialization.Formatters.Binary;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-scopo"></a>
### Scopo

Identifica l’API obsoleta BinaryFormatter ai fini della migrazione.

Tipo rappresentativo `BinaryFormatter`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-quando-usarlo"></a>
### Quando usarlo

Durante la migrazione di un formato legacy, individua `BinaryFormatter` e pianifica un sostituto supportato con uno schema esplicito.

I metodi di serializzazione incorporati in BinaryFormatter generano PlatformNotSupportedException in .NET 10.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.Formatters.Binary;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Runtime.Serialization.Formatters.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters)

<a name="entry-csharp-using-system-runtime-serialization-formatters-using-systemruntimeserializationformatters"></a>
## `using System.Runtime.Serialization.Formatters;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-scopo"></a>
### Scopo

Contiene enumerazioni di compatibilità provenienti dalle precedenti API dei formattatori.

Tipo rappresentativo `TypeFilterLevel`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-quando-usarlo"></a>
### Quando usarlo

Durante la migrazione dei dati legacy, interpreta `TypeFilterLevel` come una configurazione del vecchio formattatore.

<a name="entry-csharp-using-system-runtime-serialization-formatters-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.Formatters;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Runtime.Serialization.Formatters.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json)

<a name="entry-csharp-using-system-runtime-serialization-json-using-systemruntimeserializationjson"></a>
## `using System.Runtime.Serialization.Json;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-json-scopo"></a>
### Scopo

Legge e scrive JSON nel codice basato su contratti dati.

Tipo rappresentativo `DataContractJsonSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-json-quando-usarlo"></a>
### Quando usarlo

Usa `DataContractJsonSerializer` per mantenere la compatibilità con un client che dipende già dalla sua rappresentazione JSON.

<a name="entry-csharp-using-system-runtime-serialization-json-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.Json;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.DataContractSerialization.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

<a name="entry-csharp-using-system-runtime-serialization-json-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-json-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

<a name="entry-csharp-using-system-runtime-serialization-json-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization)

<a name="entry-csharp-using-system-runtime-serialization-using-systemruntimeserialization"></a>
## `using System.Runtime.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-scopo"></a>
### Scopo

Serializza oggetti con contratti dati espliciti e supporta risolutori personalizzati.

Tipo rappresentativo `DataContractSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-quando-usarlo"></a>
### Quando usarlo

Usa `DataContractSerializer` per scambiare nei due sensi un valore tipizzato fra componenti con lo stesso contratto dati XML.

<a name="entry-csharp-using-system-runtime-serialization-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-serialization-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

<a name="entry-csharp-using-system-runtime-serialization-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-versioning"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning)

<a name="entry-csharp-using-system-runtime-versioning-using-systemruntimeversioning"></a>
## `using System.Runtime.Versioning;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-versioning-scopo"></a>
### Scopo

Identifica framework di destinazione, piattaforme e requisiti di compatibilità.

Tipo rappresentativo `TargetFrameworkAttribute`.

<a name="entry-csharp-using-system-runtime-versioning-quando-usarlo"></a>
### Quando usarlo

Usa `FrameworkName` per leggere dai metadati di un assembly la famiglia e la versione del framework di destinazione.

<a name="entry-csharp-using-system-runtime-versioning-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Versioning;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-versioning-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-versioning-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

<a name="entry-csharp-using-system-runtime-versioning-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime)

<a name="entry-csharp-using-system-runtime-using-systemruntime"></a>
## `using System.Runtime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-scopo"></a>
### Scopo

Espone le caratteristiche di CLR e le impostazioni del garbage collector.

Tipo rappresentativo `GCSettings`.

<a name="entry-csharp-using-system-runtime-quando-usarlo"></a>
### Quando usarlo

Registra nel report delle prestazioni la modalità GC effettiva del processo con `GCSettings.IsServerGC`.

<a name="entry-csharp-using-system-runtime-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Runtime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

<a name="entry-csharp-using-system-runtime-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

<a name="entry-csharp-using-system-runtime-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-accesscontrol"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol)

<a name="entry-csharp-using-system-security-accesscontrol-using-systemsecurityaccesscontrol"></a>
## `using System.Security.AccessControl;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-accesscontrol-scopo"></a>
### Scopo

Rappresenta gli elenchi di controllo degli accessi, le regole e i diritti di accesso di Windows.

Tipo rappresentativo `AccessControlType`.

<a name="entry-csharp-using-system-security-accesscontrol-quando-usarlo"></a>
### Quando usarlo

Scegli un `AccessControlType` per consentire o negare l’accesso a un account in una regola di Windows.

<a name="entry-csharp-using-system-security-accesscontrol-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.AccessControl;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

<a name="entry-csharp-using-system-security-accesscontrol-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

<a name="entry-csharp-using-system-security-accesscontrol-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

<a name="entry-csharp-using-system-security-accesscontrol-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication-extendedprotection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-using-systemsecurityauthenticationextendedprotection"></a>
## `using System.Security.Authentication.ExtendedProtection;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-scopo"></a>
### Scopo

Descrive l’associazione al canale e i criteri di autenticazione estesa.

Tipo rappresentativo `ExtendedProtectionPolicy`.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-quando-usarlo"></a>
### Quando usarlo

Consulta `ExtendedProtectionPolicy` per verificare se l’autenticazione integrata di Windows richiede l’associazione al canale.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Authentication.ExtendedProtection;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-extendedprotection-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication)

<a name="entry-csharp-using-system-security-authentication-using-systemsecurityauthentication"></a>
## `using System.Security.Authentication;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-scopo"></a>
### Scopo

Definisce gli errori di autenticazione e gli identificatori di protocollo.

Tipo rappresentativo `SslProtocols`.

<a name="entry-csharp-using-system-security-authentication-quando-usarlo"></a>
### Quando usarlo

Usa `SslProtocols.None` per lasciare che la piattaforma negozi la versione TLS secondo i suoi criteri.

<a name="entry-csharp-using-system-security-authentication-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Authentication;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

<a name="entry-csharp-using-system-security-authentication-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

<a name="entry-csharp-using-system-security-authentication-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-claims"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims)

<a name="entry-csharp-using-system-security-claims-using-systemsecurityclaims"></a>
## `using System.Security.Claims;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-claims-scopo"></a>
### Scopo

Rappresenta attestazioni, identità e principal di sicurezza per le decisioni di autorizzazione.

Tipo rappresentativo `Claim`.

<a name="entry-csharp-using-system-security-claims-quando-usarlo"></a>
### Quando usarlo

Dopo l’autenticazione, usa `Claim` e `ClaimsIdentity` per trasportare un nome verificato o un altro attributo utente.

<a name="entry-csharp-using-system-security-claims-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Claims;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Security.Claims.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Claims.dll`

<a name="entry-csharp-using-system-security-claims-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

<a name="entry-csharp-using-system-security-claims-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

<a name="entry-csharp-using-system-security-claims-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-pkcs"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs)

<a name="entry-csharp-using-system-security-cryptography-pkcs-using-systemsecuritycryptographypkcs"></a>
## `using System.Security.Cryptography.Pkcs;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-pkcs-scopo"></a>
### Scopo

Rappresenta i messaggi CMS/PKCS #7 firmati o in busta digitale.

Tipo rappresentativo `SignedCms`.

<a name="entry-csharp-using-system-security-cryptography-pkcs-quando-usarlo"></a>
### Quando usarlo

Usa `SignedCms` per verificare la firma dei dati ricevuti in un contenitore CMS o PKCS#7.

<a name="entry-csharp-using-system-security-cryptography-pkcs-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Security.Cryptography.Pkcs;`
- Assembly `System.Security.Cryptography.Pkcs.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Cryptography.Pkcs.dll`

<a name="entry-csharp-using-system-security-cryptography-pkcs-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-x509certificates"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-using-systemsecuritycryptographyx509certificates"></a>
## `using System.Security.Cryptography.X509Certificates;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-scopo"></a>
### Scopo

Legge e gestisce certificati X.509, richieste e catene di certificati.

Tipo rappresentativo `X509Certificate2`.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-quando-usarlo"></a>
### Quando usarlo

Usa `X500DistinguishedName` per rappresentare o ispezionare il soggetto X.509 prima della convalida del certificato.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Cryptography.X509Certificates;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Security.Cryptography.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-security-cryptography-x509certificates-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-xml"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml)

<a name="entry-csharp-using-system-security-cryptography-xml-using-systemsecuritycryptographyxml"></a>
## `using System.Security.Cryptography.Xml;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-xml-scopo"></a>
### Scopo

Fornisce formati per la firma e la cifratura dei documenti XML.

Tipo rappresentativo `SignedXml`.

<a name="entry-csharp-using-system-security-cryptography-xml-quando-usarlo"></a>
### Quando usarlo

Usa un oggetto `Reference` con un identificatore di elemento se la firma XML copre una parte specifica del documento.

<a name="entry-csharp-using-system-security-cryptography-xml-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Security.Cryptography.Xml;`
- Assembly `System.Security.Cryptography.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

<a name="entry-csharp-using-system-security-cryptography-xml-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

<a name="entry-csharp-using-system-security-cryptography-xml-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

<a name="entry-csharp-using-system-security-cryptography-xml-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography)

<a name="entry-csharp-using-system-security-cryptography-using-systemsecuritycryptography"></a>
## `using System.Security.Cryptography;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-scopo"></a>
### Scopo

Fornisce funzioni di hashing, valori casuali sicuri e primitive di cifratura.

Tipo rappresentativo `SHA256`.

<a name="entry-csharp-using-system-security-cryptography-quando-usarlo"></a>
### Quando usarlo

Calcola l’impronta dei byte con `SHA256.HashData` e confrontala con un valore atteso da una fonte attendibile.

<a name="entry-csharp-using-system-security-cryptography-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Cryptography;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

<a name="entry-csharp-using-system-security-cryptography-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

<a name="entry-csharp-using-system-security-cryptography-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

<a name="entry-csharp-using-system-security-cryptography-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-permissions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions)

<a name="entry-csharp-using-system-security-permissions-using-systemsecuritypermissions"></a>
## `using System.Security.Permissions;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-permissions-scopo"></a>
### Scopo

Contiene i vecchi attributi di sicurezza per l’accesso al codice usati dagli assembly storici.

Tipo rappresentativo `SecurityPermissionAttribute`.

<a name="entry-csharp-using-system-security-permissions-quando-usarlo"></a>
### Quando usarlo

Cerca `SecurityPermissionAttribute` durante una migrazione da .NET Framework per trovare dipendenze dalla vecchia sicurezza per l’accesso al codice.

<a name="entry-csharp-using-system-security-permissions-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Permissions;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-permissions-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

<a name="entry-csharp-using-system-security-permissions-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

<a name="entry-csharp-using-system-security-permissions-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-policy"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy)

<a name="entry-csharp-using-system-security-policy-using-systemsecuritypolicy"></a>
## `using System.Security.Policy;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-policy-scopo"></a>
### Scopo

Contiene gli oggetti di evidenza storici delle policy di attendibilità di .NET Framework.

Tipo rappresentativo `Evidence`.

<a name="entry-csharp-using-system-security-policy-quando-usarlo"></a>
### Quando usarlo

Esamina `Evidence` se una vecchia policy di accesso al codice decideva in base alla provenienza dell’assembly.

<a name="entry-csharp-using-system-security-policy-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Policy;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Security.AccessControl.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-policy-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-principal"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal)

<a name="entry-csharp-using-system-security-principal-using-systemsecurityprincipal"></a>
## `using System.Security.Principal;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-principal-scopo"></a>
### Scopo

Rappresenta identità, nomi e appartenenze ai ruoli.

Tipo rappresentativo `GenericPrincipal`.

<a name="entry-csharp-using-system-security-principal-quando-usarlo"></a>
### Quando usarlo

Usa `GenericPrincipal.IsInRole` per autorizzare un’identità già verificata in base ai ruoli attendibili.

<a name="entry-csharp-using-system-security-principal-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security.Principal;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-system-security-principal-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

<a name="entry-csharp-using-system-security-principal-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

<a name="entry-csharp-using-system-security-principal-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security)

<a name="entry-csharp-using-system-security-using-systemsecurity"></a>
## `using System.Security;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-scopo"></a>
### Scopo

Contiene eccezioni comuni di sicurezza e contratti di attendibilità storici.

Tipo rappresentativo `SecurityException`.

<a name="entry-csharp-using-system-security-quando-usarlo"></a>
### Quando usarlo

Intercetta `SecurityException` se l’applicazione deve mostrare o registrare un rifiuto di accesso dalla libreria.

<a name="entry-csharp-using-system-security-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Security;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

<a name="entry-csharp-using-system-security-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

<a name="entry-csharp-using-system-security-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-servicemodel-syndication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-servicemodel-syndication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication)

<a name="entry-csharp-using-system-servicemodel-syndication-using-systemservicemodelsyndication"></a>
## `using System.ServiceModel.Syndication;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-servicemodel-syndication-scopo"></a>
### Scopo

Rappresenta i feed RSS e Atom e i relativi elementi.

Tipo rappresentativo `SyndicationFeed`.

<a name="entry-csharp-using-system-servicemodel-syndication-quando-usarlo"></a>
### Quando usarlo

Crea un `SyndicationFeed` per pubblicare annunci o aggiornamenti delle versioni in RSS o Atom.

<a name="entry-csharp-using-system-servicemodel-syndication-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.ServiceModel.Syndication;`
- Assembly `System.ServiceModel.Syndication.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ServiceModel.Syndication.dll`

<a name="entry-csharp-using-system-servicemodel-syndication-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

<a name="entry-csharp-using-system-servicemodel-syndication-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

<a name="entry-csharp-using-system-servicemodel-syndication-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-serviceprocess"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-serviceprocess) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess)

<a name="entry-csharp-using-system-serviceprocess-using-systemserviceprocess"></a>
## `using System.ServiceProcess;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-serviceprocess-scopo"></a>
### Scopo

Interroga i servizi Windows e fornisce interfacce per controllarli.

Tipo rappresentativo `ServiceController`.

<a name="entry-csharp-using-system-serviceprocess-quando-usarlo"></a>
### Quando usarlo

Usa `ServiceController` in uno strumento di amministrazione Windows per individuare un servizio installato dal nome di sistema.

<a name="entry-csharp-using-system-serviceprocess-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.ServiceProcess;`
- Assembly `System.ServiceProcess.ServiceController.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

<a name="entry-csharp-using-system-serviceprocess-esempio-breve--cs"></a>
### Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

<a name="entry-csharp-using-system-serviceprocess-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

<a name="entry-csharp-using-system-serviceprocess-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-encodings-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web)

<a name="entry-csharp-using-system-text-encodings-web-using-systemtextencodingsweb"></a>
## `using System.Text.Encodings.Web;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-encodings-web-scopo"></a>
### Scopo

Esegue l’escape del testo destinato a HTML, JavaScript e URL.

Tipo rappresentativo `HtmlEncoder`.

<a name="entry-csharp-using-system-text-encodings-web-quando-usarlo"></a>
### Quando usarlo

Codifica il testo semplice con `HtmlEncoder` affinché un carattere come `<` appaia come testo in HTML.

<a name="entry-csharp-using-system-text-encodings-web-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text.Encodings.Web;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Encodings.Web.dll`

<a name="entry-csharp-using-system-text-encodings-web-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

<a name="entry-csharp-using-system-text-encodings-web-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

<a name="entry-csharp-using-system-text-encodings-web-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-nodes"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes)

<a name="entry-csharp-using-system-text-json-nodes-using-systemtextjsonnodes"></a>
## `using System.Text.Json.Nodes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-nodes-scopo"></a>
### Scopo

Fornisce un albero JSON modificabile per aggiornamenti mirati.

Tipo rappresentativo `JsonObject`.

<a name="entry-csharp-using-system-text-json-nodes-quando-usarlo"></a>
### Quando usarlo

Usa `JsonObject` per aggiornare un campo in memoria prima di riscrivere l’intera struttura JSON.

<a name="entry-csharp-using-system-text-json-nodes-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json.Nodes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-nodes-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

<a name="entry-csharp-using-system-text-json-nodes-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

<a name="entry-csharp-using-system-text-json-nodes-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema)

<a name="entry-csharp-using-system-text-json-schema-using-systemtextjsonschema"></a>
## `using System.Text.Json.Schema;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-schema-scopo"></a>
### Scopo

Esporta uno schema JSON che descrive un contratto di serializzazione .NET.

Tipo rappresentativo `JsonSchemaExporter`.

<a name="entry-csharp-using-system-text-json-schema-quando-usarlo"></a>
### Quando usarlo

Usa `JsonSchemaExporter` per documentare o convalidare la struttura JSON di un tipo con le opzioni correnti del serializzatore.

<a name="entry-csharp-using-system-text-json-schema-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json.Schema;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-schema-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

<a name="entry-csharp-using-system-text-json-schema-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

<a name="entry-csharp-using-system-text-json-schema-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization-metadata"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata)

<a name="entry-csharp-using-system-text-json-serialization-metadata-using-systemtextjsonserializationmetadata"></a>
## `using System.Text.Json.Serialization.Metadata;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-metadata-scopo"></a>
### Scopo

Personalizza il contratto ricavato tramite reflection e usato dal serializzatore JSON.

Tipo rappresentativo `DefaultJsonTypeInfoResolver`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-quando-usarlo"></a>
### Quando usarlo

Usa `DefaultJsonTypeInfoResolver` se la diagnosi o la personalizzazione richiede il contratto del tipo per `JsonSerializer`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json.Serialization.Metadata;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-metadata-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization)

<a name="entry-csharp-using-system-text-json-serialization-using-systemtextjsonserialization"></a>
## `using System.Text.Json.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-scopo"></a>
### Scopo

Controlla i nomi JSON, i convertitori e i contratti creati tramite generazione del codice sorgente.

Tipo rappresentativo `JsonPropertyNameAttribute`.

<a name="entry-csharp-using-system-text-json-serialization-quando-usarlo"></a>
### Quando usarlo

Imposta `JsonPropertyName` se un campo JSON deve conservare il nome esterno anche dopo aver rinominato la proprietà C#.

<a name="entry-csharp-using-system-text-json-serialization-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

<a name="entry-csharp-using-system-text-json-serialization-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json)

<a name="entry-csharp-using-system-text-json-using-systemtextjson"></a>
## `using System.Text.Json;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-scopo"></a>
### Scopo

Legge JSON strutturato e serializza oggetti .NET comuni.

Tipo rappresentativo `JsonDocument`.

<a name="entry-csharp-using-system-text-json-quando-usarlo"></a>
### Quando usarlo

Usa `JsonDocument` per leggere alcune proprietà JSON e rilascialo dopo l’ispezione.

<a name="entry-csharp-using-system-text-json-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text.Json;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

<a name="entry-csharp-using-system-text-json-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

<a name="entry-csharp-using-system-text-json-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-unicode"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode)

<a name="entry-csharp-using-system-text-unicode-using-systemtextunicode"></a>
## `using System.Text.Unicode;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-unicode-scopo"></a>
### Scopo

Definisce i blocchi Unicode e le funzioni per elaborare direttamente il testo UTF-8.

Tipo rappresentativo `UnicodeRanges`.

<a name="entry-csharp-using-system-text-unicode-quando-usarlo"></a>
### Quando usarlo

Usa `UnicodeRanges` per consentire un intervallo specifico nel codificatore, ad esempio il latino di base.

<a name="entry-csharp-using-system-text-unicode-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text.Unicode;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-text-unicode-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

<a name="entry-csharp-using-system-text-unicode-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

<a name="entry-csharp-using-system-text-unicode-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text)

<a name="entry-csharp-using-system-text-using-systemtext"></a>
## `using System.Text;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-scopo"></a>
### Scopo

Compone e codifica il testo e gestisce i valori scalari Unicode.

Tipo rappresentativo `StringBuilder`.

<a name="entry-csharp-using-system-text-quando-usarlo"></a>
### Quando usarlo

Usa `StringBuilder` per costruire un report con molte aggiunte e ottieni la stringa finale dopo il ciclo.

<a name="entry-csharp-using-system-text-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Text;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

<a name="entry-csharp-using-system-text-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

<a name="entry-csharp-using-system-text-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-text-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-channels"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels)

<a name="entry-csharp-using-system-threading-channels-using-systemthreadingchannels"></a>
## `using System.Threading.Channels;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-channels-scopo"></a>
### Scopo

Fornisce code asincrone tra produttori e consumatori con o senza limiti di capacità.

Tipo rappresentativo `Channel`.

<a name="entry-csharp-using-system-threading-channels-quando-usarlo"></a>
### Quando usarlo

Usa `Channel.CreateBounded` se i produttori possono essere più rapidi dei consumatori e occorre limitare gli elementi in attesa in memoria.

<a name="entry-csharp-using-system-threading-channels-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Threading.Channels;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Threading.Channels.dll`

<a name="entry-csharp-using-system-threading-channels-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

<a name="entry-csharp-using-system-threading-channels-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

<a name="entry-csharp-using-system-threading-channels-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-dataflow"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow)

<a name="entry-csharp-using-system-threading-tasks-dataflow-using-systemthreadingtasksdataflow"></a>
## `using System.Threading.Tasks.Dataflow;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-dataflow-scopo"></a>
### Scopo

Collega le fasi di elaborazione asincrona mediante blocchi configurabili.

Tipo rappresentativo `BufferBlock<int>`.

<a name="entry-csharp-using-system-threading-tasks-dataflow-quando-usarlo"></a>
### Quando usarlo

Usa `BufferBlock<T>` fra fasi asincrone quando i messaggi intermedi devono attendere la fase successiva.

<a name="entry-csharp-using-system-threading-tasks-dataflow-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Threading.Tasks.Dataflow;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Threading.Tasks.Dataflow.dll`

<a name="entry-csharp-using-system-threading-tasks-dataflow-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-sources"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources)

<a name="entry-csharp-using-system-threading-tasks-sources-using-systemthreadingtaskssources"></a>
## `using System.Threading.Tasks.Sources;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-sources-scopo"></a>
### Scopo

Contiene sorgenti di basso livello per fornire e pianificare i risultati di ValueTask.

Tipo rappresentativo `ManualResetValueTaskSourceCore<int>`.

<a name="entry-csharp-using-system-threading-tasks-sources-quando-usarlo"></a>
### Quando usarlo

In una sorgente `ValueTask` riutilizzabile, inserisci `Version` nel token e chiama `Reset` dopo la lettura del risultato.

<a name="entry-csharp-using-system-threading-tasks-sources-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Threading.Tasks.Sources;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-threading-tasks-sources-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-sources-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

<a name="entry-csharp-using-system-threading-tasks-sources-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading)

<a name="entry-csharp-using-system-threading-using-systemthreading"></a>
## `using System.Threading;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-scopo"></a>
### Scopo

Fornisce primitive per l’annullamento, la sincronizzazione e il coordinamento dei thread.

Tipo rappresentativo `CancellationTokenSource`.

<a name="entry-csharp-using-system-threading-quando-usarlo"></a>
### Quando usarlo

Passa `CancellationTokenSource.Token` a un’operazione lunga che deve fermarsi alla chiusura della finestra o all’annullamento.

<a name="entry-csharp-using-system-threading-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Importato automaticamente in .csx `using System.Threading;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

<a name="entry-csharp-using-system-threading-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

<a name="entry-csharp-using-system-threading-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

<a name="entry-csharp-using-system-threading-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-timers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers)

<a name="entry-csharp-using-system-timers-using-systemtimers"></a>
## `using System.Timers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-timers-scopo"></a>
### Scopo

Pianifica eventi singoli o ricorrenti alla scadenza dell’intervallo di un timer.

Tipo rappresentativo `Timer`.

<a name="entry-csharp-using-system-timers-quando-usarlo"></a>
### Quando usarlo

Imposta `AutoReset = false` in `System.Timers.Timer` per una singola chiamata diagnostica dopo un intervallo.

<a name="entry-csharp-using-system-timers-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Timers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.TypeConverter.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-timers-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

<a name="entry-csharp-using-system-timers-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

<a name="entry-csharp-using-system-timers-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-transactions"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions)

<a name="entry-csharp-using-system-transactions-using-systemtransactions"></a>
## `using System.Transactions;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-transactions-scopo"></a>
### Scopo

Raggruppa le operazioni in una transazione che viene confermata o annullata come unità.

Tipo rappresentativo `TransactionScope`.

<a name="entry-csharp-using-system-transactions-quando-usarlo"></a>
### Quando usarlo

Usa `TransactionScope` se operazioni correlate in uno store transazionale devono riuscire insieme e chiama `Complete` al termine.

<a name="entry-csharp-using-system-transactions-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Transactions;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Transactions.Local.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

<a name="entry-csharp-using-system-transactions-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

<a name="entry-csharp-using-system-transactions-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

<a name="entry-csharp-using-system-transactions-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-web)

<a name="entry-csharp-using-system-web-using-systemweb"></a>
## `using System.Web;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-web-scopo"></a>
### Scopo

Contiene utilità Web per codificare URL, HTML e stringhe di query.

Tipo rappresentativo `HttpUtility`.

<a name="entry-csharp-using-system-web-quando-usarlo"></a>
### Quando usarlo

Usa `HttpUtility.ParseQueryString` nel codice di compatibilità per leggere un parametro con nome dalla query di un URL.

<a name="entry-csharp-using-system-web-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Web;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Web.HttpUtility.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

<a name="entry-csharp-using-system-web-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

<a name="entry-csharp-using-system-web-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

<a name="entry-csharp-using-system-web-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-input"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input)

<a name="entry-csharp-using-system-windows-input-using-systemwindowsinput"></a>
## `using System.Windows.Input;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-input-scopo"></a>
### Scopo

Definisce un contratto per i comandi usato comunemente nelle associazioni dell’interfaccia utente.

Tipo rappresentativo `ICommand`.

<a name="entry-csharp-using-system-windows-input-quando-usarlo"></a>
### Quando usarlo

Associa `ICommand` a un pulsante in un’interfaccia compatibile se `CanExecute` deve determinarne la disponibilità.

<a name="entry-csharp-using-system-windows-input-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Windows.Input;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ObjectModel.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-input-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

<a name="entry-csharp-using-system-windows-input-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

<a name="entry-csharp-using-system-windows-input-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-markup"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup)

<a name="entry-csharp-using-system-windows-markup-using-systemwindowsmarkup"></a>
## `using System.Windows.Markup;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-markup-scopo"></a>
### Scopo

Contiene i metadati usati dagli strumenti XAML per serializzare i valori.

Tipo rappresentativo `ValueSerializerAttribute`.

<a name="entry-csharp-using-system-windows-markup-quando-usarlo"></a>
### Quando usarlo

Consulta `ValueSerializerAttribute` se uno strumento XAML deve trovare il meccanismo specifico del tipo per convertire un valore in testo.

<a name="entry-csharp-using-system-windows-markup-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Windows.Markup;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ObjectModel.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-markup-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-linq"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq)

<a name="entry-csharp-using-system-xml-linq-using-systemxmllinq"></a>
## `using System.Xml.Linq;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-linq-scopo"></a>
### Scopo

Rappresenta alberi XML che si possono interrogare e modificare tramite LINQ.

Tipo rappresentativo `XElement`.

<a name="entry-csharp-using-system-xml-linq-quando-usarlo"></a>
### Quando usarlo

Usa `XElement` se un piccolo documento XML entra in memoria e serve accedere direttamente a elementi e attributi.

<a name="entry-csharp-using-system-xml-linq-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Linq;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.Linq.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-linq-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

<a name="entry-csharp-using-system-xml-linq-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

<a name="entry-csharp-using-system-xml-linq-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-resolvers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers)

<a name="entry-csharp-using-system-xml-resolvers-using-systemxmlresolvers"></a>
## `using System.Xml.Resolvers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-resolvers-scopo"></a>
### Scopo

Risolve le entità XML da dati precaricati per l’elaborazione esplicitamente offline.

Tipo rappresentativo `XmlPreloadedResolver`.

<a name="entry-csharp-using-system-xml-resolvers-quando-usarlo"></a>
### Quando usarlo

Usa `XmlPreloadedResolver` per risolvere risorse XML note da copie precaricate, anche durante l’elaborazione offline.

<a name="entry-csharp-using-system-xml-resolvers-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Resolvers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-resolvers-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

<a name="entry-csharp-using-system-xml-resolvers-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

<a name="entry-csharp-using-system-xml-resolvers-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema)

<a name="entry-csharp-using-system-xml-schema-using-systemxmlschema"></a>
## `using System.Xml.Schema;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-schema-scopo"></a>
### Scopo

Carica schemi XSD e convalida la struttura dei documenti XML.

Tipo rappresentativo `XmlSchemaSet`.

<a name="entry-csharp-using-system-xml-schema-quando-usarlo"></a>
### Quando usarlo

Riunisci i file XSD in un `XmlSchemaSet` se un’importazione deve convalidare la struttura XML contro schemi preparati.

<a name="entry-csharp-using-system-xml-schema-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Schema;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-schema-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

<a name="entry-csharp-using-system-xml-schema-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

<a name="entry-csharp-using-system-xml-schema-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization)

<a name="entry-csharp-using-system-xml-serialization-using-systemxmlserialization"></a>
## `using System.Xml.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-serialization-scopo"></a>
### Scopo

Associa i contratti dati pubblici di .NET a elementi e attributi XML.

Tipo rappresentativo `XmlSerializer`.

<a name="entry-csharp-using-system-xml-serialization-quando-usarlo"></a>
### Quando usarlo

Usa `XmlSerializer` se il client attende XML ottenuto da membri pubblici o da un semplice valore tipizzato.

<a name="entry-csharp-using-system-xml-serialization-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

<a name="entry-csharp-using-system-xml-serialization-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

<a name="entry-csharp-using-system-xml-serialization-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-xml-serialization-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xpath"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath)

<a name="entry-csharp-using-system-xml-xpath-using-systemxmlxpath"></a>
## `using System.Xml.XPath;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xpath-scopo"></a>
### Scopo

Valuta espressioni di percorso su XML e fornisce strumenti di navigazione.

Tipo rappresentativo `XPathDocument`.

<a name="entry-csharp-using-system-xml-xpath-quando-usarlo"></a>
### Quando usarlo

Usa `XPathDocument` e `CreateNavigator` per applicare la stessa query XPath a documenti con strutture simili.

<a name="entry-csharp-using-system-xml-xpath-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml.XPath;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

<a name="entry-csharp-using-system-xml-xpath-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

<a name="entry-csharp-using-system-xml-xpath-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

<a name="entry-csharp-using-system-xml-xpath-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl-runtime"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime)

<a name="entry-csharp-using-system-xml-xsl-runtime-using-systemxmlxslruntime"></a>
## `using System.Xml.Xsl.Runtime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-runtime-scopo"></a>
### Scopo

Contiene l’infrastruttura di esecuzione del codice generato dai fogli di stile.

Tipo rappresentativo `XmlQueryRuntime`.

<a name="entry-csharp-using-system-xml-xsl-runtime-quando-usarlo"></a>
### Quando usarlo

Esamina `XmlQueryRuntime` per diagnosticare i dettagli dell’XSLT compilato e in genere esegui le trasformazioni con `XslCompiledTransform`.

<a name="entry-csharp-using-system-xml-xsl-runtime-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Xsl.Runtime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`

<a name="entry-csharp-using-system-xml-xsl-runtime-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl)

<a name="entry-csharp-using-system-xml-xsl-using-systemxmlxsl"></a>
## `using System.Xml.Xsl;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-scopo"></a>
### Scopo

Configura gli argomenti XSLT ed esegue le trasformazioni dei fogli di stile.

Tipo rappresentativo `XsltArgumentList`.

<a name="entry-csharp-using-system-xml-xsl-quando-usarlo"></a>
### Quando usarlo

Parametrizza una trasformazione XSLT riutilizzabile con `XsltArgumentList`, ad esempio per assegnare un limite di elementi a ogni report.

<a name="entry-csharp-using-system-xml-xsl-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Xsl;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-xsl-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

<a name="entry-csharp-using-system-xml-xsl-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

<a name="entry-csharp-using-system-xml-xsl-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml)

<a name="entry-csharp-using-system-xml-using-systemxml"></a>
## `using System.Xml;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-scopo"></a>
### Scopo

Legge e scrive XML usando lettori e writer a flusso e il DOM.

Tipo rappresentativo `XmlReader`.

<a name="entry-csharp-using-system-xml-quando-usarlo"></a>
### Quando usarlo

Usa `XmlReader` per scorrere l’XML in streaming ed estrarre singoli elementi senza caricare tutto l’albero.

<a name="entry-csharp-using-system-xml-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using System.Xml;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

<a name="entry-csharp-using-system-xml-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

<a name="entry-csharp-using-system-xml-argomenti-correlati"></a>
### Argomenti correlati

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-scopo"></a>
### Scopo

Incapsula la compressione zlib per il codice d’integrazione nativa del motore.

Tipo rappresentativo `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-quando-usarlo"></a>
### Quando usarlo

Controlla l’assembly che definisce `ZLIBStream` per capire quale wrapper di compressione nativo carica il client.

<a name="entry-csharp-using-zlibnative-disponibilità-nel-motore"></a>
### Disponibilità nel motore

- Direttiva esplicita `using ZLibNative;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-esempio-breve--cs"></a>
### Esempio breve · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-esempio-pratico--cs"></a>
### Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-argomenti-correlati"></a>
### Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)


