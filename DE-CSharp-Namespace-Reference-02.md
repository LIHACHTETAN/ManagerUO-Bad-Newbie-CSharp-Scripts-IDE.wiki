# C#-Namespaces 2

<a name="entry-csharp-using-system-drawing-drawing2d"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d)

<a name="entry-csharp-using-system-drawing-drawing2d-using-systemdrawingdrawing2d"></a>
## `using System.Drawing.Drawing2D;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-drawing2d-zweck"></a>
### Zweck

Zeichenpfade, Transformationen und 2D-Renderingoptionen für Windows GDI+.

Beispieltyp `SmoothingMode`.

<a name="entry-csharp-using-system-drawing-drawing2d-wann-verwenden"></a>
### Wann verwenden

Wähle vor dem Zeichnen von Vektorformen mit System.Drawing.Common die Kantenglättung.

<a name="entry-csharp-using-system-drawing-drawing2d-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Drawing2D;`
- Assemblys `System.Drawing.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-drawing2d-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

<a name="entry-csharp-using-system-drawing-drawing2d-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

<a name="entry-csharp-using-system-drawing-drawing2d-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-imaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-imaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging)

<a name="entry-csharp-using-system-drawing-imaging-using-systemdrawingimaging"></a>
## `using System.Drawing.Imaging;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-imaging-zweck"></a>
### Zweck

Pixellayouts, Bildcodecs und Bildtransformationstypen.

Beispieltyp `PixelFormat`.

<a name="entry-csharp-using-system-drawing-imaging-wann-verwenden"></a>
### Wann verwenden

Wähle ein Pixelformat mit eigenen Kanälen für Alpha, Rot, Grün und Blau.

<a name="entry-csharp-using-system-drawing-imaging-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Imaging;`
- Assemblys `System.Drawing.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-imaging-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

<a name="entry-csharp-using-system-drawing-imaging-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

<a name="entry-csharp-using-system-drawing-imaging-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-printing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-printing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing)

<a name="entry-csharp-using-system-drawing-printing-using-systemdrawingprinting"></a>
## `using System.Drawing.Printing;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-printing-zweck"></a>
### Zweck

Windows-Seitenlayout, Druckeinstellungen und Druckaufträge.

Beispieltyp `Duplex`.

<a name="entry-csharp-using-system-drawing-printing-wann-verwenden"></a>
### Wann verwenden

Lege Bindungsrichtung oder einseitigen Druck fest, bevor du einen Drucker öffnest.

<a name="entry-csharp-using-system-drawing-printing-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Printing;`
- Assemblys `System.Drawing.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-drawing-printing-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

<a name="entry-csharp-using-system-drawing-printing-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

<a name="entry-csharp-using-system-drawing-printing-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-text"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text)

<a name="entry-csharp-using-system-drawing-text-using-systemdrawingtext"></a>
## `using System.Drawing.Text;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-text-zweck"></a>
### Zweck

GDI+-Textrenderinghinweise und Schriftartensammlungen.

Beispieltyp `TextRenderingHint`.

<a name="entry-csharp-using-system-drawing-text-wann-verwenden"></a>
### Wann verwenden

Wähle die Kantenglättung für eine Beschriftung in einer Windows-Zeichenanwendung.

<a name="entry-csharp-using-system-drawing-text-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Text;`
- Assemblys `System.Drawing.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-text-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

<a name="entry-csharp-using-system-drawing-text-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

<a name="entry-csharp-using-system-drawing-text-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing)

<a name="entry-csharp-using-system-drawing-using-systemdrawing"></a>
## `using System.Drawing;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-zweck"></a>
### Zweck

2D-Geometrie und Farben. Das Beispiel nutzt plattformübergreifende Grundtypen.

Beispieltyp `Rectangle`.

<a name="entry-csharp-using-system-drawing-wann-verwenden"></a>
### Wann verwenden

Prüfe vor dem Zeichnen oder Weiterleiten einer Eingabe, ob ein Punkt im Rechteck liegt.

<a name="entry-csharp-using-system-drawing-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Drawing;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

<a name="entry-csharp-using-system-drawing-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

<a name="entry-csharp-using-system-drawing-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

<a name="entry-csharp-using-system-drawing-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`


<a name="entry-csharp-using-system-dynamic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic)

<a name="entry-csharp-using-system-dynamic-using-systemdynamic"></a>
## `using System.Dynamic;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-dynamic-zweck"></a>
### Zweck

Bindungsabstraktionen für dynamische Sprachen und erweiterbare Objektstrukturen.

Beispieltyp `ExpandoObject`.

<a name="entry-csharp-using-system-dynamic-wann-verwenden"></a>
### Wann verwenden

Erstelle ein temporäres Objekt, dessen Member ein Kompatibilitätsadapter zur Laufzeit ergänzt.

<a name="entry-csharp-using-system-dynamic-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Dynamic;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-dynamic-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

<a name="entry-csharp-using-system-dynamic-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

<a name="entry-csharp-using-system-dynamic-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`


<a name="entry-csharp-using-system-formats-asn1"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1)

<a name="entry-csharp-using-system-formats-asn1-using-systemformatsasn1"></a>
## `using System.Formats.Asn1;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-asn1-zweck"></a>
### Zweck

Binäre ASN.1-Leser und -Schreiber für BER, CER und DER.

Beispieltyp `AsnReader`.

<a name="entry-csharp-using-system-formats-asn1-wann-verwenden"></a>
### Wann verwenden

Dekodiere ein DER-Ganzzahlfeld aus einem lokal vorhandenen Zertifikat oder Testdatensatz.

<a name="entry-csharp-using-system-formats-asn1-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Formats.Asn1;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Formats.Asn1.dll`

<a name="entry-csharp-using-system-formats-asn1-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

<a name="entry-csharp-using-system-formats-asn1-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

<a name="entry-csharp-using-system-formats-asn1-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`


<a name="entry-csharp-using-system-formats-tar"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar)

<a name="entry-csharp-using-system-formats-tar-using-systemformatstar"></a>
## `using System.Formats.Tar;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-tar-zweck"></a>
### Zweck

Typen zum Lesen und Schreiben von TAR-Headern und Archiveinträgen.

Beispieltyp `TarWriter`.

<a name="entry-csharp-using-system-formats-tar-wann-verwenden"></a>
### Wann verwenden

Erstelle ein kleines Archiv im Arbeitsspeicher, bevor du dessen Bytes speicherst oder weitergibst.

<a name="entry-csharp-using-system-formats-tar-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Formats.Tar;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Formats.Tar.dll`

<a name="entry-csharp-using-system-formats-tar-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

<a name="entry-csharp-using-system-formats-tar-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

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

<a name="entry-csharp-using-system-formats-tar-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`


<a name="entry-csharp-using-system-io-compression"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression)

<a name="entry-csharp-using-system-io-compression-using-systemiocompression"></a>
## `using System.IO.Compression;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-compression-zweck"></a>
### Zweck

Komprimiert Streams und erstellt oder liest ZIP-Archive.

Beispieltyp `ZipArchive`.

<a name="entry-csharp-using-system-io-compression-wann-verwenden"></a>
### Wann verwenden

Benennen Sie beim Zusammenfassen mehrerer Dateien in einem ZIP jeden Eintrag mit `ZipArchive.CreateEntry` und schließen Sie anschließend das Archiv per `Dispose` ab.

<a name="entry-csharp-using-system-io-compression-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.Compression;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

<a name="entry-csharp-using-system-io-compression-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

<a name="entry-csharp-using-system-io-compression-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

<a name="entry-csharp-using-system-io-compression-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-enumeration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration)

<a name="entry-csharp-using-system-io-enumeration-using-systemioenumeration"></a>
## `using System.IO.Enumeration;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-enumeration-zweck"></a>
### Zweck

Prüft Dateinamenmuster und unterstützt die angepasste Auflistung von Verzeichnissen.

Beispieltyp `FileSystemName`.

<a name="entry-csharp-using-system-io-enumeration-wann-verwenden"></a>
### Wann verwenden

Wählen Sie bei einem Verzeichnisscan mit `FileSystemName.MatchesSimpleExpression` die `.csx`-Dateien aus und richten Sie die Groß-/Kleinschreibung nach den Projektregeln.

<a name="entry-csharp-using-system-io-enumeration-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.Enumeration;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-io-enumeration-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

<a name="entry-csharp-using-system-io-enumeration-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

<a name="entry-csharp-using-system-io-enumeration-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-isolatedstorage"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage)

<a name="entry-csharp-using-system-io-isolatedstorage-using-systemioisolatedstorage"></a>
## `using System.IO.IsolatedStorage;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-isolatedstorage-zweck"></a>
### Zweck

Organisiert den Anwendungsspeicher anhand definierter Isolationsbereiche.

Beispieltyp `IsolatedStorageFile`.

<a name="entry-csharp-using-system-io-isolatedstorage-wann-verwenden"></a>
### Wann verwenden

Nutzen Sie `IsolatedStorageScope` in Kompatibilitätscode, der einen eigenen Dateispeicher pro Benutzer oder Assembly beibehält.

<a name="entry-csharp-using-system-io-isolatedstorage-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.IsolatedStorage;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.IsolatedStorage.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.IsolatedStorage.dll`

<a name="entry-csharp-using-system-io-isolatedstorage-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

<a name="entry-csharp-using-system-io-isolatedstorage-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

<a name="entry-csharp-using-system-io-isolatedstorage-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-memorymappedfiles"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles)

<a name="entry-csharp-using-system-io-memorymappedfiles-using-systemiomemorymappedfiles"></a>
## `using System.IO.MemoryMappedFiles;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-memorymappedfiles-zweck"></a>
### Zweck

Bildet einen Bereich im Speicher ab, um über Offsets auf Binärdaten zuzugreifen.

Beispieltyp `MemoryMappedFile`.

<a name="entry-csharp-using-system-io-memorymappedfiles-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie eine Speicheransicht, um wiederholt auf binäre Felder an bekannten Offsets zuzugreifen, und prüfen Sie vorher, ob der benötigte Bereich hineinpasst.

<a name="entry-csharp-using-system-io-memorymappedfiles-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.MemoryMappedFiles;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.MemoryMappedFiles.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.MemoryMappedFiles.dll`

<a name="entry-csharp-using-system-io-memorymappedfiles-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

<a name="entry-csharp-using-system-io-memorymappedfiles-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

<a name="entry-csharp-using-system-io-memorymappedfiles-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-packaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging)

<a name="entry-csharp-using-system-io-packaging-using-systemiopackaging"></a>
## `using System.IO.Packaging;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-packaging-zweck"></a>
### Zweck

Liest oder schreibt Pakete aus Teilen und Beziehungen, etwa Open-XML-Container.

Beispieltyp `Package`.

<a name="entry-csharp-using-system-io-packaging-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `Package`, wenn Sie Beziehungen zwischen Teilen eines Open-XML-Dokuments finden oder erstellen müssen.

<a name="entry-csharp-using-system-io-packaging-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.IO.Packaging;`
- Assemblys `System.IO.Packaging.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.Packaging.dll`

<a name="entry-csharp-using-system-io-packaging-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

<a name="entry-csharp-using-system-io-packaging-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

<a name="entry-csharp-using-system-io-packaging-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipelines"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines)

<a name="entry-csharp-using-system-io-pipelines-using-systemiopipelines"></a>
## `using System.IO.Pipelines;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipelines-zweck"></a>
### Zweck

Verbindet die Erzeuger und Verbraucher gepufferter Bytesequenzen.

Beispieltyp `Pipe`.

<a name="entry-csharp-using-system-io-pipelines-wann-verwenden"></a>
### Wann verwenden

Setzen Sie `Pipe` ein, wenn eine Komponente Bytes blockweise erzeugt und eine andere sie schrittweise verarbeitet, und markieren Sie verbrauchte Bytes mit `AdvanceTo`.

<a name="entry-csharp-using-system-io-pipelines-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.Pipelines;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.Pipelines.dll`

<a name="entry-csharp-using-system-io-pipelines-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

<a name="entry-csharp-using-system-io-pipelines-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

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

<a name="entry-csharp-using-system-io-pipelines-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes)

<a name="entry-csharp-using-system-io-pipes-using-systemiopipes"></a>
## `using System.IO.Pipes;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipes-zweck"></a>
### Zweck

Stellt anonyme und benannte Pipes für die lokale Prozesskommunikation bereit.

Beispieltyp `NamedPipeClientStream`.

<a name="entry-csharp-using-system-io-pipes-wann-verwenden"></a>
### Wann verwenden

Nutzen Sie `NamedPipeClientStream`, wenn ein Clientprozess einen lokalen Dienst über einen vereinbarten Pipe-Namen anspricht.

<a name="entry-csharp-using-system-io-pipes-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.Pipes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.Pipes.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

<a name="entry-csharp-using-system-io-pipes-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

<a name="entry-csharp-using-system-io-pipes-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

<a name="entry-csharp-using-system-io-pipes-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-ports"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports)

<a name="entry-csharp-using-system-io-ports-using-systemioports"></a>
## `using System.IO.Ports;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-ports-zweck"></a>
### Zweck

Konfiguriert den Zugriff auf serielle Geräte an COM-Ports.

Beispieltyp `SerialPort`.

<a name="entry-csharp-using-system-io-ports-wann-verwenden"></a>
### Wann verwenden

Richten Sie ein lokales serielles Gerät mit `SerialPort` ein und gleichen Sie Baudrate, Parität und weitere Parameter vor dem Öffnen mit der Gerätedokumentation ab.

<a name="entry-csharp-using-system-io-ports-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.IO.Ports;`
- Assemblys `System.IO.Ports.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.Ports.dll`

<a name="entry-csharp-using-system-io-ports-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

<a name="entry-csharp-using-system-io-ports-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

<a name="entry-csharp-using-system-io-ports-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions-interpreter"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter)

<a name="entry-csharp-using-system-linq-expressions-interpreter-using-systemlinqexpressionsinterpreter"></a>
## `using System.Linq.Expressions.Interpreter;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-interpreter-zweck"></a>
### Zweck

Enthält die Infrastruktur des Interpreters für Ausdrucksbäume.

Beispieltyp `LightLambda`.

<a name="entry-csharp-using-system-linq-expressions-interpreter-wann-verwenden"></a>
### Wann verwenden

Bei eingeschränkter Codegenerierung können Sie einen kompatiblen Ausdrucksbaum mit `Compile(preferInterpretation: true)` verarbeiten und das Verhalten in der Ziellaufzeit prüfen.

<a name="entry-csharp-using-system-linq-expressions-interpreter-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Linq.Expressions.Interpreter;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-interpreter-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions)

<a name="entry-csharp-using-system-linq-expressions-using-systemlinqexpressions"></a>
## `using System.Linq.Expressions;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-zweck"></a>
### Zweck

Erstellt analysierbare Ausdrucksbäume für Abfragen oder dynamische Regeln.

Beispieltyp `Expression`.

<a name="entry-csharp-using-system-linq-expressions-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `Expression<Func<…>>` für eine Bedingung, deren Struktur der Abfragegenerator lesen muss oder die Sie erst konstruieren und dann zu einem Delegaten kompilieren.

<a name="entry-csharp-using-system-linq-expressions-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Linq.Expressions;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

<a name="entry-csharp-using-system-linq-expressions-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

<a name="entry-csharp-using-system-linq-expressions-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-media"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-media)

<a name="entry-csharp-using-system-media-using-systemmedia"></a>
## `using System.Media;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-media-zweck"></a>
### Zweck

Spielt WAV-Dateien und Windows-Systemklänge ab.

Beispieltyp `SoundPlayer`.

<a name="entry-csharp-using-system-media-wann-verwenden"></a>
### Wann verwenden

Legen Sie mit `SoundPlayer.SoundLocation` den Pfad zu einem kurzen Windows-WAV-Hinweiston fest, den die Anwendung zu einem späteren Zeitpunkt abspielt.

<a name="entry-csharp-using-system-media-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Media;`
- Assemblys `System.Windows.Extensions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-media-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

<a name="entry-csharp-using-system-media-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

<a name="entry-csharp-using-system-media-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-cache"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache)

<a name="entry-csharp-using-system-net-cache-using-systemnetcache"></a>
## `using System.Net.Cache;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-cache-zweck"></a>
### Zweck

Enthält Cacherichtlinien für die ältere WebRequest-API.

Beispieltyp `HttpRequestCachePolicy`.

<a name="entry-csharp-using-system-net-cache-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `HttpRequestCachePolicy`, wenn Sie in einer älteren `WebRequest`-Integration analysieren, wann Ressourcen neu geladen werden.

<a name="entry-csharp-using-system-net-cache-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Cache;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Requests.dll`

<a name="entry-csharp-using-system-net-cache-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

<a name="entry-csharp-using-system-net-cache-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

<a name="entry-csharp-using-system-net-cache-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-headers"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers)

<a name="entry-csharp-using-system-net-http-headers-using-systemnethttpheaders"></a>
## `using System.Net.Http.Headers;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-headers-zweck"></a>
### Zweck

Analysiert und formatiert typisierte HTTP-Header.

Beispieltyp `MediaTypeHeaderValue`.

<a name="entry-csharp-using-system-net-http-headers-wann-verwenden"></a>
### Wann verwenden

Lesen Sie Medientyp und Zeichencodierung eines empfangenen `Content-Type`-Headers mit `MediaTypeHeaderValue` getrennt aus.

<a name="entry-csharp-using-system-net-http-headers-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http.Headers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-headers-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

<a name="entry-csharp-using-system-net-http-headers-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

<a name="entry-csharp-using-system-net-http-headers-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json)

<a name="entry-csharp-using-system-net-http-json-using-systemnethttpjson"></a>
## `using System.Net.Http.Json;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-json-zweck"></a>
### Zweck

Serialisiert HTTP-Anfragetexte und deserialisiert JSON-Antworten.

Beispieltyp `JsonContent`.

<a name="entry-csharp-using-system-net-http-json-wann-verwenden"></a>
### Wann verwenden

Wandeln Sie mit `JsonContent.Create` typisierte Nutzdaten in einen HTTP-JSON-Body um und prüfen Sie das Ergebnis vor dem Versand.

<a name="entry-csharp-using-system-net-http-json-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http.Json;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.Json.dll`

<a name="entry-csharp-using-system-net-http-json-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

<a name="entry-csharp-using-system-net-http-json-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

<a name="entry-csharp-using-system-net-http-json-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics)

<a name="entry-csharp-using-system-net-http-metrics-using-systemnethttpmetrics"></a>
## `using System.Net.Http.Metrics;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-metrics-zweck"></a>
### Zweck

Fügt den Metriken von HTTP-Clients Kontexttags hinzu.

Beispieltyp `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-wann-verwenden"></a>
### Wann verwenden

Ergänzen Sie mit `HttpMetricsEnrichmentContext` die HTTP-Metriken um ein Merkmal mit wenigen möglichen Werten, etwa den Namen der Anwendungsfunktion.

<a name="entry-csharp-using-system-net-http-metrics-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http.Metrics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-metrics-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

<a name="entry-csharp-using-system-net-http-metrics-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

<a name="entry-csharp-using-system-net-http-metrics-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http)

<a name="entry-csharp-using-system-net-http-using-systemnethttp"></a>
## `using System.Net.Http;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-zweck"></a>
### Zweck

Erstellt HTTP-Anfragen und liest Antworten mit Unterstützung für Abbruch und Streaming.

Beispieltyp `HttpClient`.

<a name="entry-csharp-using-system-net-http-wann-verwenden"></a>
### Wann verwenden

Erstellen Sie ein `HttpRequestMessage`, um Methode, URL oder Header vor dem Versand über einen wiederverwendeten `HttpClient` festzulegen.

<a name="entry-csharp-using-system-net-http-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

<a name="entry-csharp-using-system-net-http-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

<a name="entry-csharp-using-system-net-http-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mail"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail)

<a name="entry-csharp-using-system-net-mail-using-systemnetmail"></a>
## `using System.Net.Mail;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mail-zweck"></a>
### Zweck

Modelliert E-Mail-Adressen, Nachrichten, Anlagen und den älteren SMTP-Transport.

Beispieltyp `MailMessage`.

<a name="entry-csharp-using-system-net-mail-wann-verwenden"></a>
### Wann verwenden

Stellen Sie mit `MailMessage` Empfänger, Betreff und Nachrichtentext für eine Vorschau vor dem Versand zusammen.

<a name="entry-csharp-using-system-net-mail-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Mail;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Mail.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Mail.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-mail-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

<a name="entry-csharp-using-system-net-mail-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

<a name="entry-csharp-using-system-net-mail-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime)

<a name="entry-csharp-using-system-net-mime-using-systemnetmime"></a>
## `using System.Net.Mime;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mime-zweck"></a>
### Zweck

Beschreibt MIME-Inhaltstypen, die Darstellung von Anlagen und Übertragungscodierungen.

Beispieltyp `ContentType`.

<a name="entry-csharp-using-system-net-mime-wann-verwenden"></a>
### Wann verwenden

Analysieren Sie die MIME-Angabe eines Textanhangs mit `ContentType` und speichern Sie `charset` gesondert.

<a name="entry-csharp-using-system-net-mime-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Mime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Mail.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Mail.dll`

<a name="entry-csharp-using-system-net-mime-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

<a name="entry-csharp-using-system-net-mime-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

<a name="entry-csharp-using-system-net-mime-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-networkinformation"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation)

<a name="entry-csharp-using-system-net-networkinformation-using-systemnetnetworkinformation"></a>
## `using System.Net.NetworkInformation;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-networkinformation-zweck"></a>
### Zweck

Modelliert Adressen von Netzwerkschnittstellen und liest lokale Statistiken aus.

Beispieltyp `PhysicalAddress`.

<a name="entry-csharp-using-system-net-networkinformation-wann-verwenden"></a>
### Wann verwenden

Nutzen Sie `PhysicalAddress.Parse`, um in einem Diagnosewerkzeug eine bekannte MAC-Adresse zu prüfen und die resultierende Byteanzahl zu kontrollieren.

<a name="entry-csharp-using-system-net-networkinformation-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.NetworkInformation;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-networkinformation-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

<a name="entry-csharp-using-system-net-networkinformation-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

<a name="entry-csharp-using-system-net-networkinformation-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer-collaboration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-using-systemnetpeertopeercollaboration"></a>
## `using System.Net.PeerToPeer.Collaboration;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-zweck"></a>
### Zweck

Enthält frühere Berechtigungen für die Peer-to-Peer-Zusammenarbeit.

Beispieltyp `PeerCollaborationPermission`.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-wann-verwenden"></a>
### Wann verwenden

Schlagen Sie bei der Prüfung einer älteren Windows-Integration für Peerkontakte und Einladungen `PeerCollaborationPermission` nach.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Net.PeerToPeer.Collaboration;`
- Assemblys `System.Security.Permissions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-collaboration-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer)

<a name="entry-csharp-using-system-net-peertopeer-using-systemnetpeertopeer"></a>
## `using System.Net.PeerToPeer;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-zweck"></a>
### Zweck

Enthält veraltete PNRP-Berechtigungsmetadaten für historische Assemblies.

Beispieltyp `PnrpPermission`.

<a name="entry-csharp-using-system-net-peertopeer-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie beim Portieren von .NET-Framework-Code, der Peernamen per PNRP registrierte, die Werte von `PnrpScope`.

<a name="entry-csharp-using-system-net-peertopeer-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Net.PeerToPeer;`
- Assemblys `System.Security.Permissions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

<a name="entry-csharp-using-system-net-peertopeer-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-quic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic)

<a name="entry-csharp-using-system-net-quic-using-systemnetquic"></a>
## `using System.Net.Quic;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-quic-zweck"></a>
### Zweck

Stellt QUIC-Verbindungen und darin multiplexte Streams dar.

Beispieltyp `QuicConnection`.

<a name="entry-csharp-using-system-net-quic-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `QuicConnection.IsSupported`, bevor Sie QUIC wählen, und halten Sie bei fehlender Unterstützung ein alternatives Transportprotokoll bereit.

<a name="entry-csharp-using-system-net-quic-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Quic;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Quic.dll`

<a name="entry-csharp-using-system-net-quic-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

<a name="entry-csharp-using-system-net-quic-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

<a name="entry-csharp-using-system-net-quic-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security)

<a name="entry-csharp-using-system-net-security-using-systemnetsecurity"></a>
## `using System.Net.Security;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-security-zweck"></a>
### Zweck

Konfiguriert TLS und die Authentifizierung gesicherter Streams.

Beispieltyp `SslClientAuthenticationOptions`.

<a name="entry-csharp-using-system-net-security-wann-verwenden"></a>
### Wann verwenden

Setzen Sie bei direktem Client-TLS über `SslStream` den erwarteten DNS-Namen des Servers in `SslClientAuthenticationOptions.TargetHost`.

<a name="entry-csharp-using-system-net-security-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Security;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-net-security-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

<a name="entry-csharp-using-system-net-security-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

<a name="entry-csharp-using-system-net-security-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-serversentevents"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents)

<a name="entry-csharp-using-system-net-serversentevents-using-systemnetserversentevents"></a>
## `using System.Net.ServerSentEvents;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-serversentevents-zweck"></a>
### Zweck

Analysiert und formatiert Server-Sent-Events-Streams.

Beispieltyp `SseParser`.

<a name="entry-csharp-using-system-net-serversentevents-wann-verwenden"></a>
### Wann verwenden

Werten Sie mit `SseParser` ein Ereignis nach dem anderen aus, wenn der Server einen langlebigen `text/event-stream` liefert.

<a name="entry-csharp-using-system-net-serversentevents-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.ServerSentEvents;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.ServerSentEvents.dll`

<a name="entry-csharp-using-system-net-serversentevents-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

<a name="entry-csharp-using-system-net-serversentevents-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

<a name="entry-csharp-using-system-net-serversentevents-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-sockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets)

<a name="entry-csharp-using-system-net-sockets-using-systemnetsockets"></a>
## `using System.Net.Sockets;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-sockets-zweck"></a>
### Zweck

Modelliert Transportendpunkte und systemnahe Socket-Clients oder -Server.

Beispieltyp `Socket`.

<a name="entry-csharp-using-system-net-sockets-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `Socket` für ein Protokoll mit expliziter Steuerung von Adressfamilie, Streamtyp und TCP-Ein- und -Ausgabe.

<a name="entry-csharp-using-system-net-sockets-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Sockets;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

<a name="entry-csharp-using-system-net-sockets-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

<a name="entry-csharp-using-system-net-sockets-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

<a name="entry-csharp-using-system-net-sockets-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-websockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets)

<a name="entry-csharp-using-system-net-websockets-using-systemnetwebsockets"></a>
## `using System.Net.WebSockets;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-websockets-zweck"></a>
### Zweck

Definiert WebSocket-Sitzungen, Frames und Zustände beim Schließen.

Beispieltyp `ClientWebSocket`.

<a name="entry-csharp-using-system-net-websockets-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie bei Live-Updates `ClientWebSocket.State`, um zu entscheiden, ob Sie aus der bidirektionalen Verbindung lesen oder sie schließen.

<a name="entry-csharp-using-system-net-websockets-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.WebSockets;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

<a name="entry-csharp-using-system-net-websockets-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

<a name="entry-csharp-using-system-net-websockets-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

<a name="entry-csharp-using-system-net-websockets-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net)

<a name="entry-csharp-using-system-net-using-systemnet"></a>
## `using System.Net;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-zweck"></a>
### Zweck

Stellt IP-Adressen, Endpunkte, Cookies und Verbindungseinstellungen dar.

Beispieltyp `IPAddress`.

<a name="entry-csharp-using-system-net-wann-verwenden"></a>
### Wann verwenden

Wählen Sie für einen Testdienst mit ausschließlich lokalen Verbindungen `IPAddress.Loopback` und einen Port in einem `IPEndPoint`.

<a name="entry-csharp-using-system-net-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

<a name="entry-csharp-using-system-net-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

<a name="entry-csharp-using-system-net-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-numerics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics)

<a name="entry-csharp-using-system-numerics-using-systemnumerics"></a>
## `using System.Numerics;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-numerics-zweck"></a>
### Zweck

Stellt Ganzzahlen beliebiger Größe, komplexe Zahlen und numerische Vektoren bereit.

Beispieltyp `BigInteger`.

<a name="entry-csharp-using-system-numerics-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `BigInteger` für Werte oberhalb von `long` und prüfen Sie vor der Rückkonvertierung den Zielbereich.

<a name="entry-csharp-using-system-numerics-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Numerics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-numerics-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

<a name="entry-csharp-using-system-numerics-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

<a name="entry-csharp-using-system-numerics-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-emit"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit)

<a name="entry-csharp-using-system-reflection-emit-using-systemreflectionemit"></a>
## `using System.Reflection.Emit;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-emit-zweck"></a>
### Zweck

Erstellt Methoden zur Laufzeit und erzeugt IL für generierten Code.

Beispieltyp `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-wann-verwenden"></a>
### Wann verwenden

Erzeugen Sie auf einer Laufzeit mit dynamischem Code per `DynamicMethod` einen kleinen IL-Delegaten für wiederholte Aufrufe.

<a name="entry-csharp-using-system-reflection-emit-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection.Emit;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

<a name="entry-csharp-using-system-reflection-emit-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

<a name="entry-csharp-using-system-reflection-emit-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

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

<a name="entry-csharp-using-system-reflection-emit-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata-ecma335"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-using-systemreflectionmetadataecma335"></a>
## `using System.Reflection.Metadata.Ecma335;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-zweck"></a>
### Zweck

Erstellt oder decodiert Metadatentabellen und Tokens nach ECMA-335.

Beispieltyp `MetadataBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-wann-verwenden"></a>
### Wann verwenden

Holen Sie mit `MetadataBuilder.GetOrAddString` ein Handle im Zeichenfolgen-Heap für eine .NET-Metadatenzeile.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection.Metadata.Ecma335;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-metadata-ecma335-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata)

<a name="entry-csharp-using-system-reflection-metadata-using-systemreflectionmetadata"></a>
## `using System.Reflection.Metadata;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-zweck"></a>
### Zweck

Liest oder erstellt verwaltete Metadaten, ohne die Zielassembly auszuführen.

Beispieltyp `BlobBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-wann-verwenden"></a>
### Wann verwenden

Erstellen Sie mit `BlobBuilder` die exakte Bytesequenz eines Metadaten-Blobs in einem Assemblywerkzeug.

<a name="entry-csharp-using-system-reflection-metadata-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection.Metadata;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-reflection-metadata-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

<a name="entry-csharp-using-system-reflection-metadata-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-portableexecutable"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable)

<a name="entry-csharp-using-system-reflection-portableexecutable-using-systemreflectionportableexecutable"></a>
## `using System.Reflection.PortableExecutable;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-portableexecutable-zweck"></a>
### Zweck

Untersucht PE- und CLR-Header in ausführbaren Dateien und DLLs.

Beispieltyp `PEReader`.

<a name="entry-csharp-using-system-reflection-portableexecutable-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie mit `PEReader.HasMetadata`, ob eine DLL auf dem Datenträger .NET-Metadaten enthält, bevor Sie die Tabellen untersuchen.

<a name="entry-csharp-using-system-reflection-portableexecutable-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection.PortableExecutable;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-portableexecutable-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection)

<a name="entry-csharp-using-system-reflection-using-systemreflection"></a>
## `using System.Reflection;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-zweck"></a>
### Zweck

Untersucht CLR-Typen, Attribute, Konstruktoren und Member.

Beispieltyp `BindingFlags`.

<a name="entry-csharp-using-system-reflection-wann-verwenden"></a>
### Wann verwenden

Suchen Sie per `GetProperty` und expliziten `BindingFlags` nach Eigenschaften eines Laufzeittyps und behandeln Sie fehlende Treffer.

<a name="entry-csharp-using-system-reflection-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-reflection-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

<a name="entry-csharp-using-system-reflection-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

<a name="entry-csharp-using-system-reflection-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-resources"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources)

<a name="entry-csharp-using-system-resources-using-systemresources"></a>
## `using System.Resources;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-resources-zweck"></a>
### Zweck

Liest, schreibt und wählt lokalisierte kompilierte Ressourcen aus.

Beispieltyp `ResourceWriter`.

<a name="entry-csharp-using-system-resources-wann-verwenden"></a>
### Wann verwenden

Erzeugen Sie mit `ResourceWriter` binäre `.resources`-Daten aus Schlüssel-Wert-Paaren, etwa Oberflächentexten.

<a name="entry-csharp-using-system-resources-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Resources;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-resources-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

<a name="entry-csharp-using-system-resources-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

<a name="entry-csharp-using-system-resources-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices)

<a name="entry-csharp-using-system-runtime-compilerservices-using-systemruntimecompilerservices"></a>
## `using System.Runtime.CompilerServices;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-compilerservices-zweck"></a>
### Zweck

Stellt Attribute und Hilfsfunktionen für Compiler und Laufzeit bereit.

Beispieltyp `CallerMemberNameAttribute`.

<a name="entry-csharp-using-system-runtime-compilerservices-wann-verwenden"></a>
### Wann verwenden

Setzen Sie `[CallerMemberName]` auf einen optionalen Parameter, wenn eine Protokollfunktion automatisch den Namen des aufrufenden Members erhalten soll.

<a name="entry-csharp-using-system-runtime-compilerservices-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.CompilerServices;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-compilerservices-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-compilerservices-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

<a name="entry-csharp-using-system-runtime-compilerservices-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-constrainedexecution"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution)

<a name="entry-csharp-using-system-runtime-constrainedexecution-using-systemruntimeconstrainedexecution"></a>
## `using System.Runtime.ConstrainedExecution;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-constrainedexecution-zweck"></a>
### Zweck

Enthält ältere Zuverlässigkeitsverträge und Markierungen für eingeschränkte Ausführung.

Beispieltyp `Cer`.

<a name="entry-csharp-using-system-runtime-constrainedexecution-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie bei einer .NET-Framework-Portierung `Cer` und alte Zuverlässigkeitsattribute anhand der Garantien der Ziellaufzeit.

<a name="entry-csharp-using-system-runtime-constrainedexecution-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.ConstrainedExecution;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-constrainedexecution-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-exceptionservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices)

<a name="entry-csharp-using-system-runtime-exceptionservices-using-systemruntimeexceptionservices"></a>
## `using System.Runtime.ExceptionServices;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-exceptionservices-zweck"></a>
### Zweck

Überträgt Ausnahmeinformationen und erhält dabei Details der Weitergabe.

Beispieltyp `ExceptionDispatchInfo`.

<a name="entry-csharp-using-system-runtime-exceptionservices-wann-verwenden"></a>
### Wann verwenden

Erfassen Sie eine Ausnahme mit `ExceptionDispatchInfo.Capture`, um sie später unter Erhalt der ursprünglichen Stackinformationen erneut auszulösen.

<a name="entry-csharp-using-system-runtime-exceptionservices-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.ExceptionServices;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exceptionservices-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

<a name="entry-csharp-using-system-runtime-exceptionservices-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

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

<a name="entry-csharp-using-system-runtime-exceptionservices-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-comtypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-using-systemruntimeinteropservicescomtypes"></a>
## `using System.Runtime.InteropServices.ComTypes;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-zweck"></a>
### Zweck

Stellt COM-Schnittstellen und Layouts für die Windows-Interoperabilität dar.

Beispieltyp `STATSTG`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-wann-verwenden"></a>
### Wann verwenden

Lesen Sie mit `STATSTG.cbSize` die Größe eines per `IStream.Stat` abgefragten Windows-COM-Streams.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.ComTypes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-java"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java)

<a name="entry-csharp-using-system-runtime-interopservices-java-using-systemruntimeinteropservicesjava"></a>
## `using System.Runtime.InteropServices.Java;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-java-zweck"></a>
### Zweck

Stellt CLR-Infrastruktur für Aufrufe über die Grenze zur Java-Laufzeit bereit.

Beispieltyp `JavaMarshal`.

<a name="entry-csharp-using-system-runtime-interopservices-java-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `JavaMarshal`, wenn ein Adapter Werte per verfügbarer Laufzeitbrücke zwischen .NET und Java übergeben muss.

<a name="entry-csharp-using-system-runtime-interopservices-java-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.Java;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-java-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-javascript"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-using-systemruntimeinteropservicesjavascript"></a>
## `using System.Runtime.InteropServices.JavaScript;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-zweck"></a>
### Zweck

Verbindet .NET und JavaScript in unterstützten Browser- und WebAssembly-Laufzeiten.

Beispieltyp `JSImportAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-wann-verwenden"></a>
### Wann verwenden

Versehen Sie die passende partielle Deklaration mit `JSImport`, um aus einer .NET-Browseranwendung eine Funktion eines importierten JavaScript-Moduls aufzurufen.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.JavaScript;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Runtime.InteropServices.JavaScript.dll`

<a name="entry-csharp-using-system-runtime-interopservices-javascript-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-marshalling"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-using-systemruntimeinteropservicesmarshalling"></a>
## `using System.Runtime.InteropServices.Marshalling;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-zweck"></a>
### Zweck

Legt fest, wie generierter Interop-Code Daten zwischen verwaltetem und nativem Code konvertiert.

Beispieltyp `MarshalUsingAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-wann-verwenden"></a>
### Wann verwenden

Geben Sie mit `MarshalUsingAttribute` eine explizite Konvertierung für einen nativen Parameter an, etwa von einem .NET-String nach UTF-8.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.Marshalling;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-objectivec"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-using-systemruntimeinteropservicesobjectivec"></a>
## `using System.Runtime.InteropServices.ObjectiveC;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-zweck"></a>
### Zweck

Enthält Typen für nachverfolgte Objective-C-Interop auf Apple-Plattformen.

Beispieltyp `ObjectiveCTrackedTypeAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `ObjectiveCTrackedTypeAttribute`, wenn Sie vom Apple-Interop-Runtime nachverfolgte Typen untersuchen.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.ObjectiveC;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-swift"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift)

<a name="entry-csharp-using-system-runtime-interopservices-swift-using-systemruntimeinteropservicesswift"></a>
## `using System.Runtime.InteropServices.Swift;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-swift-zweck"></a>
### Zweck

Modelliert Werte, die gemäß der Swift-Aufrufkonvention übergeben werden.

Beispieltyp `SwiftError`.

<a name="entry-csharp-using-system-runtime-interopservices-swift-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `SwiftError`, wenn eine native Deklaration an der Swift-ABI-Grenze Swifts Fehlerparameter abbilden muss.

<a name="entry-csharp-using-system-runtime-interopservices-swift-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.Swift;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-swift-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices)

<a name="entry-csharp-using-system-runtime-interopservices-using-systemruntimeinteropservices"></a>
## `using System.Runtime.InteropServices;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-zweck"></a>
### Zweck

Meldet Plattformdetails und beschreibt die Interoperabilität zwischen verwaltetem und nativem Code.

Beispieltyp `RuntimeInformation`.

<a name="entry-csharp-using-system-runtime-interopservices-wann-verwenden"></a>
### Wann verwenden

Wählen Sie mit `RuntimeInformation.ProcessArchitecture` die zur Architektur des laufenden Prozesses passende native Bibliotheksversion.

<a name="entry-csharp-using-system-runtime-interopservices-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-interopservices-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

<a name="entry-csharp-using-system-runtime-interopservices-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-arm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-using-systemruntimeintrinsicsarm"></a>
## `using System.Runtime.Intrinsics.Arm;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-zweck"></a>
### Zweck

Stellt ARM-spezifische Vektor- und Prozessoranweisungen bereit.

Beispieltyp `AdvSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `AdvSimd.IsSupported` vor der ARM-SIMD-Implementierung und behalten Sie eine portable Variante für andere Hardware.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Intrinsics.Arm;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-arm-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-wasm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-using-systemruntimeintrinsicswasm"></a>
## `using System.Runtime.Intrinsics.Wasm;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-zweck"></a>
### Zweck

Stellt gepackte SIMD-Anweisungen für WebAssembly-Ziele bereit.

Beispieltyp `PackedSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `PackedSimd.IsSupported`, bevor Sie in einem WebAssembly-Build gepackte Vektoren einsetzen.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Intrinsics.Wasm;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-x86"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-using-systemruntimeintrinsicsx86"></a>
## `using System.Runtime.Intrinsics.X86;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-zweck"></a>
### Zweck

Stellt Vektor- und Prozessoranweisungen für x86 und x64 bereit.

Beispieltyp `Avx2`.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-wann-verwenden"></a>
### Wann verwenden

Wählen Sie mit `Avx2.IsSupported` eine gemessene AVX2-Schleife und behalten Sie die portable Variante bei.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Intrinsics.X86;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-x86-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics)

<a name="entry-csharp-using-system-runtime-intrinsics-using-systemruntimeintrinsics"></a>
## `using System.Runtime.Intrinsics;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-zweck"></a>
### Zweck

Erzeugt Vektorwerte mit fester Breite für datenparallele Operationen.

Beispieltyp `Vector128`.

<a name="entry-csharp-using-system-runtime-intrinsics-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `Vector128`, wenn Messungen zeigen, dass eine häufig ausgeführte Schleife von der parallelen Verarbeitung gleich breiter Elemente profitiert.

<a name="entry-csharp-using-system-runtime-intrinsics-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Intrinsics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

<a name="entry-csharp-using-system-runtime-intrinsics-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-loader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader)

<a name="entry-csharp-using-system-runtime-loader-using-systemruntimeloader"></a>
## `using System.Runtime.Loader;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-loader-zweck"></a>
### Zweck

Trennt Assembly-Ladekontexte und deren Auflösungsregeln.

Beispieltyp `AssemblyLoadContext`.

<a name="entry-csharp-using-system-runtime-loader-wann-verwenden"></a>
### Wann verwenden

Ermitteln Sie mit `AssemblyLoadContext.GetLoadContext`, welcher Kontext eine bestimmte Assembly in einer Plugin-Anwendung geladen hat.

<a name="entry-csharp-using-system-runtime-loader-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Loader;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-loader-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

<a name="entry-csharp-using-system-runtime-loader-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

<a name="entry-csharp-using-system-runtime-loader-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-remoting"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting)

<a name="entry-csharp-using-system-runtime-remoting-using-systemruntimeremoting"></a>
## `using System.Runtime.Remoting;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-remoting-zweck"></a>
### Zweck

Enthält ältere Kompatibilitätstypen wie ObjectHandle.

Beispieltyp `ObjectHandle`.

<a name="entry-csharp-using-system-runtime-remoting-wann-verwenden"></a>
### Wann verwenden

Packen Sie in Kompatibilitätscode einen von der älteren Aktivierungsschnittstelle umhüllten Wert mit `ObjectHandle.Unwrap` aus.

<a name="entry-csharp-using-system-runtime-remoting-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Remoting;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-remoting-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

<a name="entry-csharp-using-system-runtime-remoting-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

<a name="entry-csharp-using-system-runtime-remoting-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-datacontracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-using-systemruntimeserializationdatacontracts"></a>
## `using System.Runtime.Serialization.DataContracts;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-zweck"></a>
### Zweck

Enthält die Infrastruktur für Metadaten von Datenverträgen.

Beispieltyp `DataContract`.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-wann-verwenden"></a>
### Wann verwenden

Untersuchen Sie `DataContract`, wenn Sie Serialisiererfehler oder die Assembly-Kompatibilität mit der Vertragsdarstellung prüfen.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.DataContracts;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.DataContractSerialization.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.DataContractSerialization.dll`

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters-binary"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-using-systemruntimeserializationformattersbinary"></a>
## `using System.Runtime.Serialization.Formatters.Binary;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-zweck"></a>
### Zweck

Kennzeichnet die obsolete BinaryFormatter-API für Migrationsarbeiten.

Beispieltyp `BinaryFormatter`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-wann-verwenden"></a>
### Wann verwenden

Suchen Sie bei der Migration eines alten Formats nach `BinaryFormatter` und planen Sie einen unterstützten Ersatz mit explizitem Schema.

Die integrierten Serialisierungsmethoden von BinaryFormatter lösen unter .NET 10 PlatformNotSupportedException aus.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.Formatters.Binary;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Runtime.Serialization.Formatters.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters)

<a name="entry-csharp-using-system-runtime-serialization-formatters-using-systemruntimeserializationformatters"></a>
## `using System.Runtime.Serialization.Formatters;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-zweck"></a>
### Zweck

Enthält Kompatibilitäts-Enumerationen aus älteren Formatierer-APIs.

Beispieltyp `TypeFilterLevel`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-wann-verwenden"></a>
### Wann verwenden

Ordnen Sie `TypeFilterLevel` bei der Migration von Altdaten der früheren Formatierer-Konfiguration zu.

<a name="entry-csharp-using-system-runtime-serialization-formatters-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.Formatters;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Runtime.Serialization.Formatters.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json)

<a name="entry-csharp-using-system-runtime-serialization-json-using-systemruntimeserializationjson"></a>
## `using System.Runtime.Serialization.Json;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-json-zweck"></a>
### Zweck

Liest und schreibt JSON in Code, der auf Datenverträgen beruht.

Beispieltyp `DataContractJsonSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-json-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `DataContractJsonSerializer`, wenn ein bestehender Client auf dessen JSON-Datenvertragsformat angewiesen ist.

<a name="entry-csharp-using-system-runtime-serialization-json-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.Json;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.DataContractSerialization.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

<a name="entry-csharp-using-system-runtime-serialization-json-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-json-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

<a name="entry-csharp-using-system-runtime-serialization-json-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization)

<a name="entry-csharp-using-system-runtime-serialization-using-systemruntimeserialization"></a>
## `using System.Runtime.Serialization;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-zweck"></a>
### Zweck

Serialisiert Objekte mit expliziten Datenverträgen und unterstützt benutzerdefinierte Resolver.

Beispieltyp `DataContractSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `DataContractSerializer`, wenn Komponenten mit gemeinsamem XML-Datenvertrag einen typisierten Wert im Roundtrip austauschen.

<a name="entry-csharp-using-system-runtime-serialization-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-serialization-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

<a name="entry-csharp-using-system-runtime-serialization-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-versioning"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning)

<a name="entry-csharp-using-system-runtime-versioning-using-systemruntimeversioning"></a>
## `using System.Runtime.Versioning;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-versioning-zweck"></a>
### Zweck

Kennzeichnet Zielframeworks, Plattformen und Kompatibilitätsanforderungen.

Beispieltyp `TargetFrameworkAttribute`.

<a name="entry-csharp-using-system-runtime-versioning-wann-verwenden"></a>
### Wann verwenden

Lesen Sie mit `FrameworkName` die Zielframeworkfamilie und -version aus den Metadaten einer Assembly.

<a name="entry-csharp-using-system-runtime-versioning-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Versioning;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-versioning-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-versioning-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

<a name="entry-csharp-using-system-runtime-versioning-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime)

<a name="entry-csharp-using-system-runtime-using-systemruntime"></a>
## `using System.Runtime;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-zweck"></a>
### Zweck

Macht Eigenschaften der CLR-Laufzeit und Einstellungen der Garbage Collection verfügbar.

Beispieltyp `GCSettings`.

<a name="entry-csharp-using-system-runtime-wann-verwenden"></a>
### Wann verwenden

Erfassen Sie mit `GCSettings.IsServerGC` den tatsächlichen GC-Modus des Prozesses im Leistungsbericht.

<a name="entry-csharp-using-system-runtime-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

<a name="entry-csharp-using-system-runtime-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

<a name="entry-csharp-using-system-runtime-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-accesscontrol"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol)

<a name="entry-csharp-using-system-security-accesscontrol-using-systemsecurityaccesscontrol"></a>
## `using System.Security.AccessControl;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-accesscontrol-zweck"></a>
### Zweck

Modelliert Windows-Zugriffssteuerungslisten, Regeln und Zugriffsrechte.

Beispieltyp `AccessControlType`.

<a name="entry-csharp-using-system-security-accesscontrol-wann-verwenden"></a>
### Wann verwenden

Wählen Sie einen `AccessControlType`, um in einer Windows-Zugriffsregel ein bestimmtes Konto zuzulassen oder abzulehnen.

<a name="entry-csharp-using-system-security-accesscontrol-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.AccessControl;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

<a name="entry-csharp-using-system-security-accesscontrol-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

<a name="entry-csharp-using-system-security-accesscontrol-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

<a name="entry-csharp-using-system-security-accesscontrol-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication-extendedprotection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-using-systemsecurityauthenticationextendedprotection"></a>
## `using System.Security.Authentication.ExtendedProtection;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-zweck"></a>
### Zweck

Beschreibt Kanalbindung und Richtlinien für die erweiterte Authentifizierung.

Beispieltyp `ExtendedProtectionPolicy`.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `ExtendedProtectionPolicy`, wenn Sie eine integrierte Windows-Authentifizierung auf erforderliche Kanalbindung untersuchen.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Authentication.ExtendedProtection;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-extendedprotection-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication)

<a name="entry-csharp-using-system-security-authentication-using-systemsecurityauthentication"></a>
## `using System.Security.Authentication;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-zweck"></a>
### Zweck

Definiert Authentifizierungsfehler und Protokollkennungen.

Beispieltyp `SslProtocols`.

<a name="entry-csharp-using-system-security-authentication-wann-verwenden"></a>
### Wann verwenden

Nutzen Sie `SslProtocols.None`, wenn der TLS-Client die Version gemäß Plattformrichtlinie aushandeln lassen soll.

<a name="entry-csharp-using-system-security-authentication-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Authentication;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

<a name="entry-csharp-using-system-security-authentication-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

<a name="entry-csharp-using-system-security-authentication-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-claims"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims)

<a name="entry-csharp-using-system-security-claims-using-systemsecurityclaims"></a>
## `using System.Security.Claims;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-claims-zweck"></a>
### Zweck

Modelliert Ansprüche, Identitäten und Sicherheitsprinzipale für Autorisierungsentscheidungen.

Beispieltyp `Claim`.

<a name="entry-csharp-using-system-security-claims-wann-verwenden"></a>
### Wann verwenden

Transportieren Sie nach erfolgreicher Authentifizierung einen bestätigten Namen oder andere Benutzermerkmale mit `Claim` und `ClaimsIdentity`.

<a name="entry-csharp-using-system-security-claims-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Claims;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Security.Claims.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Claims.dll`

<a name="entry-csharp-using-system-security-claims-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

<a name="entry-csharp-using-system-security-claims-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

<a name="entry-csharp-using-system-security-claims-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-pkcs"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs)

<a name="entry-csharp-using-system-security-cryptography-pkcs-using-systemsecuritycryptographypkcs"></a>
## `using System.Security.Cryptography.Pkcs;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-pkcs-zweck"></a>
### Zweck

Stellt signierte oder digital umhüllte Nachrichten nach CMS/PKCS #7 dar.

Beispieltyp `SignedCms`.

<a name="entry-csharp-using-system-security-cryptography-pkcs-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie mit `SignedCms` die Signatur empfangener Inhalte eines CMS- oder PKCS#7-Containers.

<a name="entry-csharp-using-system-security-cryptography-pkcs-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Security.Cryptography.Pkcs;`
- Assemblys `System.Security.Cryptography.Pkcs.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Cryptography.Pkcs.dll`

<a name="entry-csharp-using-system-security-cryptography-pkcs-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-x509certificates"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-using-systemsecuritycryptographyx509certificates"></a>
## `using System.Security.Cryptography.X509Certificates;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-zweck"></a>
### Zweck

Liest und verwaltet X.509-Zertifikate, Anträge und Zertifikatsketten.

Beispieltyp `X509Certificate2`.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-wann-verwenden"></a>
### Wann verwenden

Stellen Sie mit `X500DistinguishedName` den X.509-Antragstellernamen dar oder prüfen Sie ihn vor der Zertifikatsprüfung.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Cryptography.X509Certificates;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Security.Cryptography.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-security-cryptography-x509certificates-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-xml"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml)

<a name="entry-csharp-using-system-security-cryptography-xml-using-systemsecuritycryptographyxml"></a>
## `using System.Security.Cryptography.Xml;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-xml-zweck"></a>
### Zweck

Stellt Formate für Signatur und Verschlüsselung von XML-Dokumenten bereit.

Beispieltyp `SignedXml`.

<a name="entry-csharp-using-system-security-cryptography-xml-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie eine `Reference` mit Elementkennung, wenn die XML-Signatur einen bestimmten Dokumentteil abdeckt.

<a name="entry-csharp-using-system-security-cryptography-xml-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Security.Cryptography.Xml;`
- Assemblys `System.Security.Cryptography.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

<a name="entry-csharp-using-system-security-cryptography-xml-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

<a name="entry-csharp-using-system-security-cryptography-xml-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

<a name="entry-csharp-using-system-security-cryptography-xml-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography)

<a name="entry-csharp-using-system-security-cryptography-using-systemsecuritycryptography"></a>
## `using System.Security.Cryptography;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-zweck"></a>
### Zweck

Stellt Hashfunktionen, sichere Zufallswerte und kryptografische Grundbausteine bereit.

Beispieltyp `SHA256`.

<a name="entry-csharp-using-system-security-cryptography-wann-verwenden"></a>
### Wann verwenden

Berechnen Sie mit `SHA256.HashData` den Fingerabdruck von Bytes und vergleichen Sie ihn mit einem vertrauenswürdigen Referenzwert.

<a name="entry-csharp-using-system-security-cryptography-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Cryptography;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

<a name="entry-csharp-using-system-security-cryptography-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

<a name="entry-csharp-using-system-security-cryptography-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

<a name="entry-csharp-using-system-security-cryptography-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-permissions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions)

<a name="entry-csharp-using-system-security-permissions-using-systemsecuritypermissions"></a>
## `using System.Security.Permissions;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-permissions-zweck"></a>
### Zweck

Enthält ältere, von historischen Assemblies verwendete Attribute für die Codezugriffssicherheit.

Beispieltyp `SecurityPermissionAttribute`.

<a name="entry-csharp-using-system-security-permissions-wann-verwenden"></a>
### Wann verwenden

Suchen Sie bei einer .NET-Framework-Migration nach `SecurityPermissionAttribute`, um Abhängigkeiten von der alten Codezugriffssicherheit zu finden.

<a name="entry-csharp-using-system-security-permissions-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Permissions;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-permissions-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

<a name="entry-csharp-using-system-security-permissions-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

<a name="entry-csharp-using-system-security-permissions-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-policy"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy)

<a name="entry-csharp-using-system-security-policy-using-systemsecuritypolicy"></a>
## `using System.Security.Policy;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-policy-zweck"></a>
### Zweck

Enthält historische Nachweisobjekte für Vertrauensrichtlinien in .NET Framework.

Beispieltyp `Evidence`.

<a name="entry-csharp-using-system-security-policy-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `Evidence`, wenn eine frühere Codezugriffsrichtlinie die Herkunft einer Assembly bewertete.

<a name="entry-csharp-using-system-security-policy-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Policy;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Security.AccessControl.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-policy-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-principal"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal)

<a name="entry-csharp-using-system-security-principal-using-systemsecurityprincipal"></a>
## `using System.Security.Principal;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-principal-zweck"></a>
### Zweck

Stellt Identitäten, Namen und Rollenzugehörigkeiten dar.

Beispieltyp `GenericPrincipal`.

<a name="entry-csharp-using-system-security-principal-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie mit `GenericPrincipal.IsInRole` die Berechtigung einer bestätigten Identität anhand vertrauenswürdiger Rollen.

<a name="entry-csharp-using-system-security-principal-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Principal;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-system-security-principal-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

<a name="entry-csharp-using-system-security-principal-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

<a name="entry-csharp-using-system-security-principal-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security)

<a name="entry-csharp-using-system-security-using-systemsecurity"></a>
## `using System.Security;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-zweck"></a>
### Zweck

Enthält allgemeine sicherheitsbezogene Ausnahmen und ältere Vertrauensverträge.

Beispieltyp `SecurityException`.

<a name="entry-csharp-using-system-security-wann-verwenden"></a>
### Wann verwenden

Fangen Sie `SecurityException` ab, wenn Ihre Anwendung eine von der Bibliothek gemeldete Zugriffsverweigerung anzeigen oder protokollieren soll.

<a name="entry-csharp-using-system-security-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

<a name="entry-csharp-using-system-security-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

<a name="entry-csharp-using-system-security-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-servicemodel-syndication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-servicemodel-syndication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication)

<a name="entry-csharp-using-system-servicemodel-syndication-using-systemservicemodelsyndication"></a>
## `using System.ServiceModel.Syndication;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-servicemodel-syndication-zweck"></a>
### Zweck

Stellt RSS- und Atom-Feeds sowie deren Einträge dar.

Beispieltyp `SyndicationFeed`.

<a name="entry-csharp-using-system-servicemodel-syndication-wann-verwenden"></a>
### Wann verwenden

Erstellen Sie einen `SyndicationFeed`, um Versionshinweise oder Ankündigungen als RSS- oder Atom-Feed bereitzustellen.

<a name="entry-csharp-using-system-servicemodel-syndication-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.ServiceModel.Syndication;`
- Assemblys `System.ServiceModel.Syndication.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ServiceModel.Syndication.dll`

<a name="entry-csharp-using-system-servicemodel-syndication-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

<a name="entry-csharp-using-system-servicemodel-syndication-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

<a name="entry-csharp-using-system-servicemodel-syndication-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-serviceprocess"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-serviceprocess) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess)

<a name="entry-csharp-using-system-serviceprocess-using-systemserviceprocess"></a>
## `using System.ServiceProcess;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-serviceprocess-zweck"></a>
### Zweck

Fragt Windows-Dienste ab und stellt Schnittstellen zu ihrer Steuerung bereit.

Beispieltyp `ServiceController`.

<a name="entry-csharp-using-system-serviceprocess-wann-verwenden"></a>
### Wann verwenden

Ermitteln Sie mit `ServiceController` in einem Windows-Verwaltungswerkzeug einen installierten Dienst anhand seines Systemnamens.

<a name="entry-csharp-using-system-serviceprocess-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.ServiceProcess;`
- Assemblys `System.ServiceProcess.ServiceController.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

<a name="entry-csharp-using-system-serviceprocess-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

<a name="entry-csharp-using-system-serviceprocess-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

<a name="entry-csharp-using-system-serviceprocess-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-encodings-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web)

<a name="entry-csharp-using-system-text-encodings-web-using-systemtextencodingsweb"></a>
## `using System.Text.Encodings.Web;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-encodings-web-zweck"></a>
### Zweck

Maskiert Text für HTML, JavaScript und URLs.

Beispieltyp `HtmlEncoder`.

<a name="entry-csharp-using-system-text-encodings-web-wann-verwenden"></a>
### Wann verwenden

Kodieren Sie Klartext mit `HtmlEncoder`, damit Zeichen wie `<` in HTML als Text erscheinen.

<a name="entry-csharp-using-system-text-encodings-web-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Encodings.Web;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Encodings.Web.dll`

<a name="entry-csharp-using-system-text-encodings-web-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

<a name="entry-csharp-using-system-text-encodings-web-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

<a name="entry-csharp-using-system-text-encodings-web-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-nodes"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes)

<a name="entry-csharp-using-system-text-json-nodes-using-systemtextjsonnodes"></a>
## `using System.Text.Json.Nodes;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-nodes-zweck"></a>
### Zweck

Stellt einen bearbeitbaren JSON-Baum für gezielte Änderungen bereit.

Beispieltyp `JsonObject`.

<a name="entry-csharp-using-system-text-json-nodes-wann-verwenden"></a>
### Wann verwenden

Ändern Sie mit `JsonObject` ein Feld im Speicher, bevor Sie die gesamte JSON-Struktur erneut schreiben.

<a name="entry-csharp-using-system-text-json-nodes-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json.Nodes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-nodes-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

<a name="entry-csharp-using-system-text-json-nodes-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

<a name="entry-csharp-using-system-text-json-nodes-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema)

<a name="entry-csharp-using-system-text-json-schema-using-systemtextjsonschema"></a>
## `using System.Text.Json.Schema;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-schema-zweck"></a>
### Zweck

Exportiert ein JSON-Schema, das einen .NET-Serialisierungsvertrag beschreibt.

Beispieltyp `JsonSchemaExporter`.

<a name="entry-csharp-using-system-text-json-schema-wann-verwenden"></a>
### Wann verwenden

Ermitteln Sie mit `JsonSchemaExporter` die JSON-Struktur eines Typs für die aktuellen Serialisiereroptionen, etwa zur Dokumentation oder Validierung.

<a name="entry-csharp-using-system-text-json-schema-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json.Schema;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-schema-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

<a name="entry-csharp-using-system-text-json-schema-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

<a name="entry-csharp-using-system-text-json-schema-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization-metadata"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata)

<a name="entry-csharp-using-system-text-json-serialization-metadata-using-systemtextjsonserializationmetadata"></a>
## `using System.Text.Json.Serialization.Metadata;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-metadata-zweck"></a>
### Zweck

Passt den per Reflexion ermittelten Vertrag des JSON-Serialisierers an.

Beispieltyp `DefaultJsonTypeInfoResolver`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `DefaultJsonTypeInfoResolver`, wenn Diagnose oder Anpassung den von `JsonSerializer` verwendeten Typvertrag benötigen.

<a name="entry-csharp-using-system-text-json-serialization-metadata-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json.Serialization.Metadata;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-metadata-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization)

<a name="entry-csharp-using-system-text-json-serialization-using-systemtextjsonserialization"></a>
## `using System.Text.Json.Serialization;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-zweck"></a>
### Zweck

Steuert JSON-Namen, Konverter und per Quellcodegenerator erstellte Verträge.

Beispieltyp `JsonPropertyNameAttribute`.

<a name="entry-csharp-using-system-text-json-serialization-wann-verwenden"></a>
### Wann verwenden

Setzen Sie `JsonPropertyName`, wenn ein JSON-Feld seinen extern vereinbarten Namen nach einer C#-Umbenennung behalten soll.

<a name="entry-csharp-using-system-text-json-serialization-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json.Serialization;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

<a name="entry-csharp-using-system-text-json-serialization-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json)

<a name="entry-csharp-using-system-text-json-using-systemtextjson"></a>
## `using System.Text.Json;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-zweck"></a>
### Zweck

Liest strukturiertes JSON und serialisiert gewöhnliche .NET-Objekte.

Beispieltyp `JsonDocument`.

<a name="entry-csharp-using-system-text-json-wann-verwenden"></a>
### Wann verwenden

Lesen Sie mit `JsonDocument` einzelne JSON-Eigenschaften und geben Sie das Dokument danach frei.

<a name="entry-csharp-using-system-text-json-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

<a name="entry-csharp-using-system-text-json-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

<a name="entry-csharp-using-system-text-json-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-unicode"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode)

<a name="entry-csharp-using-system-text-unicode-using-systemtextunicode"></a>
## `using System.Text.Unicode;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-unicode-zweck"></a>
### Zweck

Definiert Unicode-Blöcke und Hilfsfunktionen für die direkte Verarbeitung von UTF-8-Text.

Beispieltyp `UnicodeRanges`.

<a name="entry-csharp-using-system-text-unicode-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `UnicodeRanges` für einen ausdrücklich zulässigen Zeichenbereich im Encoder, beispielsweise Basic Latin.

<a name="entry-csharp-using-system-text-unicode-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Unicode;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-text-unicode-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

<a name="entry-csharp-using-system-text-unicode-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

<a name="entry-csharp-using-system-text-unicode-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text)

<a name="entry-csharp-using-system-text-using-systemtext"></a>
## `using System.Text;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-zweck"></a>
### Zweck

Erstellt und codiert Text und verarbeitet Unicode-Skalarwerte.

Beispieltyp `StringBuilder`.

<a name="entry-csharp-using-system-text-wann-verwenden"></a>
### Wann verwenden

Setzen Sie `StringBuilder` für einen Bericht mit vielen Textanhängen ein und erzeugen Sie die endgültige Zeichenfolge nach der Schleife.

<a name="entry-csharp-using-system-text-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

<a name="entry-csharp-using-system-text-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

<a name="entry-csharp-using-system-text-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-text-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-channels"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels)

<a name="entry-csharp-using-system-threading-channels-using-systemthreadingchannels"></a>
## `using System.Threading.Channels;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-channels-zweck"></a>
### Zweck

Stellt asynchrone Producer-Consumer-Warteschlangen mit oder ohne Kapazitätsgrenze bereit.

Beispieltyp `Channel`.

<a name="entry-csharp-using-system-threading-channels-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `Channel.CreateBounded`, wenn Erzeuger schneller als Verbraucher sind und wartende Elemente im Speicher begrenzt werden sollen.

<a name="entry-csharp-using-system-threading-channels-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Threading.Channels;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Threading.Channels.dll`

<a name="entry-csharp-using-system-threading-channels-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

<a name="entry-csharp-using-system-threading-channels-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

<a name="entry-csharp-using-system-threading-channels-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-dataflow"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow)

<a name="entry-csharp-using-system-threading-tasks-dataflow-using-systemthreadingtasksdataflow"></a>
## `using System.Threading.Tasks.Dataflow;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-dataflow-zweck"></a>
### Zweck

Verknüpft asynchrone Verarbeitungsschritte über konfigurierbare Blöcke.

Beispieltyp `BufferBlock<int>`.

<a name="entry-csharp-using-system-threading-tasks-dataflow-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `BufferBlock<T>`, wenn Nachrichten zwischen asynchronen Verarbeitungsschritten warten können müssen.

<a name="entry-csharp-using-system-threading-tasks-dataflow-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Threading.Tasks.Dataflow;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Threading.Tasks.Dataflow.dll`

<a name="entry-csharp-using-system-threading-tasks-dataflow-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-sources"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources)

<a name="entry-csharp-using-system-threading-tasks-sources-using-systemthreadingtaskssources"></a>
## `using System.Threading.Tasks.Sources;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-sources-zweck"></a>
### Zweck

Enthält systemnahe Quellen für die Bereitstellung und Planung von ValueTask-Ergebnissen.

Beispieltyp `ManualResetValueTaskSourceCore<int>`.

<a name="entry-csharp-using-system-threading-tasks-sources-wann-verwenden"></a>
### Wann verwenden

Führen Sie in einer wiederverwendbaren `ValueTask`-Quelle `Version` im Token mit und rufen Sie nach dem Lesen des Ergebnisses `Reset` auf.

<a name="entry-csharp-using-system-threading-tasks-sources-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Threading.Tasks.Sources;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-threading-tasks-sources-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-sources-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

<a name="entry-csharp-using-system-threading-tasks-sources-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading)

<a name="entry-csharp-using-system-threading-using-systemthreading"></a>
## `using System.Threading;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-zweck"></a>
### Zweck

Stellt Grundbausteine für Abbruch, Synchronisierung und Thread-Koordination bereit.

Beispieltyp `CancellationTokenSource`.

<a name="entry-csharp-using-system-threading-wann-verwenden"></a>
### Wann verwenden

Übergeben Sie `CancellationTokenSource.Token` an einen langen Vorgang, den das Schließen eines Fensters oder ein Abbruch beenden soll.

<a name="entry-csharp-using-system-threading-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- In .csx automatisch importiert `using System.Threading;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

<a name="entry-csharp-using-system-threading-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

<a name="entry-csharp-using-system-threading-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

<a name="entry-csharp-using-system-threading-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-timers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers)

<a name="entry-csharp-using-system-timers-using-systemtimers"></a>
## `using System.Timers;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-timers-zweck"></a>
### Zweck

Plant über einen Timer einmalige oder wiederkehrende Ereignisse nach Ablauf eines Zeitintervalls.

Beispieltyp `Timer`.

<a name="entry-csharp-using-system-timers-wann-verwenden"></a>
### Wann verwenden

Setzen Sie `AutoReset = false` für einen `System.Timers.Timer`, der im Diagnosetest nach einem Intervall genau einen Aufruf liefern soll.

<a name="entry-csharp-using-system-timers-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Timers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.TypeConverter.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-timers-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

<a name="entry-csharp-using-system-timers-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

<a name="entry-csharp-using-system-timers-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-transactions"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions)

<a name="entry-csharp-using-system-transactions-using-systemtransactions"></a>
## `using System.Transactions;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-transactions-zweck"></a>
### Zweck

Fasst mehrere Arbeitsschritte in einer Transaktion zusammen, die gemeinsam bestätigt oder zurückgesetzt wird.

Beispieltyp `TransactionScope`.

<a name="entry-csharp-using-system-transactions-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `TransactionScope`, wenn zusammengehörige Operationen in einem Transaktionsspeicher gemeinsam erfolgreich sein müssen, und rufen Sie danach `Complete` auf.

<a name="entry-csharp-using-system-transactions-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Transactions;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Transactions.Local.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

<a name="entry-csharp-using-system-transactions-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

<a name="entry-csharp-using-system-transactions-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

<a name="entry-csharp-using-system-transactions-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-web)

<a name="entry-csharp-using-system-web-using-systemweb"></a>
## `using System.Web;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-web-zweck"></a>
### Zweck

Enthält Web-Hilfsfunktionen zum Codieren von URLs, HTML und Abfragetext.

Beispieltyp `HttpUtility`.

<a name="entry-csharp-using-system-web-wann-verwenden"></a>
### Wann verwenden

Lesen Sie mit `HttpUtility.ParseQueryString` in Kompatibilitätscode einen benannten Parameter aus der URL-Abfrage.

<a name="entry-csharp-using-system-web-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Web;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Web.HttpUtility.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

<a name="entry-csharp-using-system-web-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

<a name="entry-csharp-using-system-web-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

<a name="entry-csharp-using-system-web-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-input"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input)

<a name="entry-csharp-using-system-windows-input-using-systemwindowsinput"></a>
## `using System.Windows.Input;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-input-zweck"></a>
### Zweck

Definiert einen Befehlsvertrag, der häufig in UI-Bindungen verwendet wird.

Beispieltyp `ICommand`.

<a name="entry-csharp-using-system-windows-input-wann-verwenden"></a>
### Wann verwenden

Binden Sie `ICommand` an eine Schaltfläche, wenn die kompatible UI deren Verfügbarkeit über `CanExecute` ermitteln soll.

<a name="entry-csharp-using-system-windows-input-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Windows.Input;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-input-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

<a name="entry-csharp-using-system-windows-input-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

<a name="entry-csharp-using-system-windows-input-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-markup"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup)

<a name="entry-csharp-using-system-windows-markup-using-systemwindowsmarkup"></a>
## `using System.Windows.Markup;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-markup-zweck"></a>
### Zweck

Enthält Metadaten, die XAML-Werkzeuge zur Serialisierung von Werten verwenden.

Beispieltyp `ValueSerializerAttribute`.

<a name="entry-csharp-using-system-windows-markup-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie `ValueSerializerAttribute`, wenn XAML-Werkzeuge den typabhängigen Konverter für eine Textdarstellung suchen.

<a name="entry-csharp-using-system-windows-markup-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Windows.Markup;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-markup-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-linq"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq)

<a name="entry-csharp-using-system-xml-linq-using-systemxmllinq"></a>
## `using System.Xml.Linq;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-linq-zweck"></a>
### Zweck

Stellt XML-Bäume dar, die mit LINQ abgefragt und bearbeitet werden können.

Beispieltyp `XElement`.

<a name="entry-csharp-using-system-xml-linq-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `XElement`, wenn ein kleines XML-Dokument in den Speicher passt und direkter Zugriff auf Elemente und Attribute nötig ist.

<a name="entry-csharp-using-system-xml-linq-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Linq;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.Linq.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-linq-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

<a name="entry-csharp-using-system-xml-linq-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

<a name="entry-csharp-using-system-xml-linq-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-resolvers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers)

<a name="entry-csharp-using-system-xml-resolvers-using-systemxmlresolvers"></a>
## `using System.Xml.Resolvers;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-resolvers-zweck"></a>
### Zweck

Löst XML-Entitäten aus vorab geladenen Daten für die gezielte Offlineverarbeitung auf.

Beispieltyp `XmlPreloadedResolver`.

<a name="entry-csharp-using-system-xml-resolvers-wann-verwenden"></a>
### Wann verwenden

Lösen Sie bekannte XML-Ressourcen mit `XmlPreloadedResolver` aus lokalen, vorab geladenen Kopien auf, auch bei Offline-Verarbeitung.

<a name="entry-csharp-using-system-xml-resolvers-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Resolvers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-resolvers-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

<a name="entry-csharp-using-system-xml-resolvers-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

<a name="entry-csharp-using-system-xml-resolvers-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema)

<a name="entry-csharp-using-system-xml-schema-using-systemxmlschema"></a>
## `using System.Xml.Schema;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-schema-zweck"></a>
### Zweck

Lädt XSD-Schemas und prüft die Struktur von XML-Dokumenten.

Beispieltyp `XmlSchemaSet`.

<a name="entry-csharp-using-system-xml-schema-wann-verwenden"></a>
### Wann verwenden

Sammeln Sie XSD-Dateien in einem `XmlSchemaSet`, wenn ein Import XML gegen vorbereitete Schemata validieren soll.

<a name="entry-csharp-using-system-xml-schema-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Schema;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-schema-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

<a name="entry-csharp-using-system-xml-schema-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

<a name="entry-csharp-using-system-xml-schema-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization)

<a name="entry-csharp-using-system-xml-serialization-using-systemxmlserialization"></a>
## `using System.Xml.Serialization;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-serialization-zweck"></a>
### Zweck

Ordnet öffentliche .NET-Datenverträge XML-Elementen und -Attributen zu.

Beispieltyp `XmlSerializer`.

<a name="entry-csharp-using-system-xml-serialization-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `XmlSerializer`, wenn ein Client XML aus öffentlichen Objektmembern oder aus einem einfachen typisierten Wert erwartet.

<a name="entry-csharp-using-system-xml-serialization-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Serialization;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

<a name="entry-csharp-using-system-xml-serialization-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

<a name="entry-csharp-using-system-xml-serialization-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-xml-serialization-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xpath"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath)

<a name="entry-csharp-using-system-xml-xpath-using-systemxmlxpath"></a>
## `using System.Xml.XPath;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xpath-zweck"></a>
### Zweck

Wertet Pfadausdrücke für XML aus und stellt Navigatoren bereit.

Beispieltyp `XPathDocument`.

<a name="entry-csharp-using-system-xml-xpath-wann-verwenden"></a>
### Wann verwenden

Verwenden Sie `XPathDocument` und `CreateNavigator`, wenn dieselbe XPath-Abfrage auf ähnlich strukturierte Dokumente angewendet wird.

<a name="entry-csharp-using-system-xml-xpath-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.XPath;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

<a name="entry-csharp-using-system-xml-xpath-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

<a name="entry-csharp-using-system-xml-xpath-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

<a name="entry-csharp-using-system-xml-xpath-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl-runtime"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime)

<a name="entry-csharp-using-system-xml-xsl-runtime-using-systemxmlxslruntime"></a>
## `using System.Xml.Xsl.Runtime;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-runtime-zweck"></a>
### Zweck

Enthält die Infrastruktur zur Ausführung von Code aus Stylesheets.

Beispieltyp `XmlQueryRuntime`.

<a name="entry-csharp-using-system-xml-xsl-runtime-wann-verwenden"></a>
### Wann verwenden

Untersuchen Sie `XmlQueryRuntime` zur Diagnose interner Abläufe kompilierter XSLT und verwenden Sie für die gewöhnliche Transformation `XslCompiledTransform`.

<a name="entry-csharp-using-system-xml-xsl-runtime-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Xsl.Runtime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.dll`

<a name="entry-csharp-using-system-xml-xsl-runtime-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl)

<a name="entry-csharp-using-system-xml-xsl-using-systemxmlxsl"></a>
## `using System.Xml.Xsl;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-zweck"></a>
### Zweck

Konfiguriert XSLT-Argumente und führt Stylesheet-Transformationen aus.

Beispieltyp `XsltArgumentList`.

<a name="entry-csharp-using-system-xml-xsl-wann-verwenden"></a>
### Wann verwenden

Parametrisieren Sie eine wiederverwendbare XSLT-Transformation mit `XsltArgumentList`, etwa mit einer eigenen Elementgrenze pro Bericht.

<a name="entry-csharp-using-system-xml-xsl-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Xsl;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-xsl-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

<a name="entry-csharp-using-system-xml-xsl-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

<a name="entry-csharp-using-system-xml-xsl-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml)

<a name="entry-csharp-using-system-xml-using-systemxml"></a>
## `using System.Xml;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-zweck"></a>
### Zweck

Liest und schreibt XML mit Streaming-Readern, Writern und dem DOM.

Beispieltyp `XmlReader`.

<a name="entry-csharp-using-system-xml-wann-verwenden"></a>
### Wann verwenden

Lesen Sie XML mit `XmlReader` elementweise im Stream, ohne den vollständigen Baum zu laden.

<a name="entry-csharp-using-system-xml-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

<a name="entry-csharp-using-system-xml-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

<a name="entry-csharp-using-system-xml-verwandte-themen"></a>
### Verwandte Themen

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[C#-Namespaces](DE-CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-zweck"></a>
### Zweck

Kapselt die zlib-Komprimierung für die native Engine-Integration.

Beispieltyp `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-wann-verwenden"></a>
### Wann verwenden

Prüfen Sie die Assembly mit `ZLIBStream`, um die vom Client verwendete native Komprimierungsschicht zu ermitteln.

<a name="entry-csharp-using-zlibnative-verfügbarkeit-in-der-engine"></a>
### Verfügbarkeit in der Engine

- Explizite Direktive `using ZLibNative;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-kurzes-beispiel--cs"></a>
### Kurzes Beispiel · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-praxisbeispiel--cs"></a>
### Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-verwandte-themen"></a>
### Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)


