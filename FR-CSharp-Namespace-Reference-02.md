# Espaces de noms C# 2

<a name="entry-csharp-using-system-drawing-configuration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration)

<a name="entry-csharp-using-system-drawing-configuration-using-systemdrawingconfiguration"></a>
## `using System.Drawing.Configuration;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-configuration-rôle"></a>
### Rôle

Métadonnées historiques de configuration de System.Drawing.

Type représentatif `SystemDrawingSection`.

<a name="entry-csharp-using-system-drawing-configuration-quand-lutiliser"></a>
### Quand l’utiliser

Identifiez les anciens paramètres de dessin lors d’un portage depuis .NET Framework et vérifiez la référence requise.

<a name="entry-csharp-using-system-drawing-configuration-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Configuration;`
- Assemblages `System.Configuration.ConfigurationManager.dll`
- L’assemblage transfère les types à une autre DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-drawing-configuration-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

<a name="entry-csharp-using-system-drawing-configuration-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

<a name="entry-csharp-using-system-drawing-configuration-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-design"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design)

<a name="entry-csharp-using-system-drawing-design-using-systemdrawingdesign"></a>
## `using System.Drawing.Design;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-design-rôle"></a>
### Rôle

Éditeurs graphiques de conception et catégories d’outils.

Type représentatif `CategoryNameCollection`.

<a name="entry-csharp-using-system-drawing-design-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez un type de catégorie graphique quand vous maintenez un hôte de conception Windows.

<a name="entry-csharp-using-system-drawing-design-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Design;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-design-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

<a name="entry-csharp-using-system-drawing-design-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-drawing-design-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-drawing2d"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d)

<a name="entry-csharp-using-system-drawing-drawing2d-using-systemdrawingdrawing2d"></a>
## `using System.Drawing.Drawing2D;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-drawing2d-rôle"></a>
### Rôle

Chemins, transformations et options de rendu 2D de Windows GDI+.

Type représentatif `SmoothingMode`.

<a name="entry-csharp-using-system-drawing-drawing2d-quand-lutiliser"></a>
### Quand l’utiliser

Choisissez l’anticrénelage avant de dessiner des formes vectorielles avec System.Drawing.Common.

<a name="entry-csharp-using-system-drawing-drawing2d-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Drawing2D;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-drawing2d-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

<a name="entry-csharp-using-system-drawing-drawing2d-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

<a name="entry-csharp-using-system-drawing-drawing2d-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-imaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-imaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging)

<a name="entry-csharp-using-system-drawing-imaging-using-systemdrawingimaging"></a>
## `using System.Drawing.Imaging;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-imaging-rôle"></a>
### Rôle

Organisation des pixels, codecs et types de transformation d’images.

Type représentatif `PixelFormat`.

<a name="entry-csharp-using-system-drawing-imaging-quand-lutiliser"></a>
### Quand l’utiliser

Choisissez un format de pixel si le traitement exige des canaux alpha, rouge, vert et bleu distincts.

<a name="entry-csharp-using-system-drawing-imaging-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Imaging;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-imaging-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

<a name="entry-csharp-using-system-drawing-imaging-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

<a name="entry-csharp-using-system-drawing-imaging-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-printing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-printing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing)

<a name="entry-csharp-using-system-drawing-printing-using-systemdrawingprinting"></a>
## `using System.Drawing.Printing;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-printing-rôle"></a>
### Rôle

Mise en page, paramètres et travaux d’impression sous Windows.

Type représentatif `Duplex`.

<a name="entry-csharp-using-system-drawing-printing-quand-lutiliser"></a>
### Quand l’utiliser

Définissez le côté de reliure ou l’impression recto avant d’ouvrir l’imprimante.

<a name="entry-csharp-using-system-drawing-printing-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Printing;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-drawing-printing-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

<a name="entry-csharp-using-system-drawing-printing-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

<a name="entry-csharp-using-system-drawing-printing-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-text"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text)

<a name="entry-csharp-using-system-drawing-text-using-systemdrawingtext"></a>
## `using System.Drawing.Text;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-text-rôle"></a>
### Rôle

Indications de rendu du texte GDI+ et collections de polices.

Type représentatif `TextRenderingHint`.

<a name="entry-csharp-using-system-drawing-text-quand-lutiliser"></a>
### Quand l’utiliser

Choisissez le lissage d’un libellé dans une application de dessin Windows.

<a name="entry-csharp-using-system-drawing-text-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Text;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-text-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

<a name="entry-csharp-using-system-drawing-text-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

<a name="entry-csharp-using-system-drawing-text-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing)

<a name="entry-csharp-using-system-drawing-using-systemdrawing"></a>
## `using System.Drawing;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-rôle"></a>
### Rôle

Géométrie 2D et couleurs. L’exemple utilise les primitives portables.

Type représentatif `Rectangle`.

<a name="entry-csharp-using-system-drawing-quand-lutiliser"></a>
### Quand l’utiliser

Vérifiez qu’un point se trouve dans un rectangle d’interface avant de dessiner ou de traiter une entrée.

<a name="entry-csharp-using-system-drawing-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Drawing;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

<a name="entry-csharp-using-system-drawing-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

<a name="entry-csharp-using-system-drawing-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

<a name="entry-csharp-using-system-drawing-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`


<a name="entry-csharp-using-system-dynamic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic)

<a name="entry-csharp-using-system-dynamic-using-systemdynamic"></a>
## `using System.Dynamic;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-dynamic-rôle"></a>
### Rôle

Abstractions de liaison dynamique et structures d’objet extensibles.

Type représentatif `ExpandoObject`.

<a name="entry-csharp-using-system-dynamic-quand-lutiliser"></a>
### Quand l’utiliser

Créez un objet temporaire dont un adaptateur de compatibilité renseigne les membres à l’exécution.

<a name="entry-csharp-using-system-dynamic-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Dynamic;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Linq.Expressions.dll`
- L’assemblage transfère les types à une autre DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-dynamic-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

<a name="entry-csharp-using-system-dynamic-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

<a name="entry-csharp-using-system-dynamic-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`


<a name="entry-csharp-using-system-formats-asn1"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1)

<a name="entry-csharp-using-system-formats-asn1-using-systemformatsasn1"></a>
## `using System.Formats.Asn1;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-asn1-rôle"></a>
### Rôle

Lecteurs et rédacteurs binaires ASN.1 pour BER, CER et DER.

Type représentatif `AsnReader`.

<a name="entry-csharp-using-system-formats-asn1-quand-lutiliser"></a>
### Quand l’utiliser

Décodez un entier DER à partir d’un certificat local ou de données de test.

<a name="entry-csharp-using-system-formats-asn1-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Formats.Asn1;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Formats.Asn1.dll`

<a name="entry-csharp-using-system-formats-asn1-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

<a name="entry-csharp-using-system-formats-asn1-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

<a name="entry-csharp-using-system-formats-asn1-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`


<a name="entry-csharp-using-system-formats-tar"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar)

<a name="entry-csharp-using-system-formats-tar-using-systemformatstar"></a>
## `using System.Formats.Tar;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-tar-rôle"></a>
### Rôle

Lecture et écriture des en-têtes et entrées d’archives TAR.

Type représentatif `TarWriter`.

<a name="entry-csharp-using-system-formats-tar-quand-lutiliser"></a>
### Quand l’utiliser

Créez une petite archive en mémoire avant d’enregistrer ou de transmettre ses octets.

<a name="entry-csharp-using-system-formats-tar-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Formats.Tar;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Formats.Tar.dll`

<a name="entry-csharp-using-system-formats-tar-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

<a name="entry-csharp-using-system-formats-tar-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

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

<a name="entry-csharp-using-system-formats-tar-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`


<a name="entry-csharp-using-system-io-compression"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression)

<a name="entry-csharp-using-system-io-compression-using-systemiocompression"></a>
## `using System.IO.Compression;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-compression-rôle"></a>
### Rôle

Compresse des flux et crée ou lit des archives ZIP.

Type représentatif `ZipArchive`.

<a name="entry-csharp-using-system-io-compression-quand-lutiliser"></a>
### Quand l’utiliser

Pour réunir plusieurs fichiers dans un ZIP, nommez chaque entrée avec `ZipArchive.CreateEntry`, puis libérez l’archive pour finaliser son écriture.

<a name="entry-csharp-using-system-io-compression-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.IO.Compression;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

<a name="entry-csharp-using-system-io-compression-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

<a name="entry-csharp-using-system-io-compression-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

<a name="entry-csharp-using-system-io-compression-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-enumeration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration)

<a name="entry-csharp-using-system-io-enumeration-using-systemioenumeration"></a>
## `using System.IO.Enumeration;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-enumeration-rôle"></a>
### Rôle

Compare des noms de fichiers à des motifs et permet de personnaliser l’énumération des répertoires.

Type représentatif `FileSystemName`.

<a name="entry-csharp-using-system-io-enumeration-quand-lutiliser"></a>
### Quand l’utiliser

Pendant le parcours d’un répertoire, sélectionnez les noms `.csx` avec `FileSystemName.MatchesSimpleExpression` et réglez la sensibilité à la casse selon les règles du projet.

<a name="entry-csharp-using-system-io-enumeration-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.IO.Enumeration;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-io-enumeration-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

<a name="entry-csharp-using-system-io-enumeration-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

<a name="entry-csharp-using-system-io-enumeration-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-isolatedstorage"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage)

<a name="entry-csharp-using-system-io-isolatedstorage-using-systemioisolatedstorage"></a>
## `using System.IO.IsolatedStorage;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-isolatedstorage-rôle"></a>
### Rôle

Organise le stockage de l’application par périmètre d’isolation.

Type représentatif `IsolatedStorageFile`.

<a name="entry-csharp-using-system-io-isolatedstorage-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `IsolatedStorageScope` dans le code de compatibilité qui conserve un espace de stockage de fichiers distinct par utilisateur ou par assembly.

<a name="entry-csharp-using-system-io-isolatedstorage-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.IO.IsolatedStorage;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.IsolatedStorage.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.IsolatedStorage.dll`

<a name="entry-csharp-using-system-io-isolatedstorage-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

<a name="entry-csharp-using-system-io-isolatedstorage-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

<a name="entry-csharp-using-system-io-isolatedstorage-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-memorymappedfiles"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles)

<a name="entry-csharp-using-system-io-memorymappedfiles-using-systemiomemorymappedfiles"></a>
## `using System.IO.MemoryMappedFiles;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-memorymappedfiles-rôle"></a>
### Rôle

Mappe une région en mémoire pour accéder aux données binaires par décalage.

Type représentatif `MemoryMappedFile`.

<a name="entry-csharp-using-system-io-memorymappedfiles-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez une vue mappée pour accéder plusieurs fois à des champs binaires de décalage connu, après avoir vérifié que la plage demandée tient dans la vue.

<a name="entry-csharp-using-system-io-memorymappedfiles-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.IO.MemoryMappedFiles;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.MemoryMappedFiles.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.MemoryMappedFiles.dll`

<a name="entry-csharp-using-system-io-memorymappedfiles-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

<a name="entry-csharp-using-system-io-memorymappedfiles-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

<a name="entry-csharp-using-system-io-memorymappedfiles-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-packaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging)

<a name="entry-csharp-using-system-io-packaging-using-systemiopackaging"></a>
## `using System.IO.Packaging;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-packaging-rôle"></a>
### Rôle

Lit ou écrit des paquets composés de parties et de relations, par exemple des conteneurs Open XML.

Type représentatif `Package`.

<a name="entry-csharp-using-system-io-packaging-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `Package` pour rechercher ou créer des relations entre les parties d’un document Open XML.

<a name="entry-csharp-using-system-io-packaging-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.IO.Packaging;`
- Assemblages `System.IO.Packaging.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.Packaging.dll`

<a name="entry-csharp-using-system-io-packaging-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

<a name="entry-csharp-using-system-io-packaging-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

<a name="entry-csharp-using-system-io-packaging-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipelines"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines)

<a name="entry-csharp-using-system-io-pipelines-using-systemiopipelines"></a>
## `using System.IO.Pipelines;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipelines-rôle"></a>
### Rôle

Relie les producteurs et les consommateurs de séquences d’octets mises en mémoire tampon.

Type représentatif `Pipe`.

<a name="entry-csharp-using-system-io-pipelines-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `Pipe` quand un composant produit des blocs d’octets qu’un autre analyse progressivement, puis marquez les octets consommés avec `AdvanceTo`.

<a name="entry-csharp-using-system-io-pipelines-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.IO.Pipelines;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.Pipelines.dll`

<a name="entry-csharp-using-system-io-pipelines-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

<a name="entry-csharp-using-system-io-pipelines-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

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

<a name="entry-csharp-using-system-io-pipelines-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes)

<a name="entry-csharp-using-system-io-pipes-using-systemiopipes"></a>
## `using System.IO.Pipes;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipes-rôle"></a>
### Rôle

Fournit des canaux nommés et anonymes pour la communication entre processus locaux.

Type représentatif `NamedPipeClientStream`.

<a name="entry-csharp-using-system-io-pipes-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `NamedPipeClientStream` si un processus client se connecte à un service local par un nom de canal convenu.

<a name="entry-csharp-using-system-io-pipes-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.IO.Pipes;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.Pipes.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

<a name="entry-csharp-using-system-io-pipes-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

<a name="entry-csharp-using-system-io-pipes-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

<a name="entry-csharp-using-system-io-pipes-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-ports"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports)

<a name="entry-csharp-using-system-io-ports-using-systemioports"></a>
## `using System.IO.Ports;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-ports-rôle"></a>
### Rôle

Configure l’accès aux périphériques série via les ports COM.

Type représentatif `SerialPort`.

<a name="entry-csharp-using-system-io-ports-quand-lutiliser"></a>
### Quand l’utiliser

Configurez un périphérique série local avec `SerialPort`, en vérifiant le débit, la parité et les autres paramètres dans sa documentation avant d’ouvrir le port.

<a name="entry-csharp-using-system-io-ports-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.IO.Ports;`
- Assemblages `System.IO.Ports.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.Ports.dll`

<a name="entry-csharp-using-system-io-ports-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

<a name="entry-csharp-using-system-io-ports-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

<a name="entry-csharp-using-system-io-ports-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions-interpreter"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter)

<a name="entry-csharp-using-system-linq-expressions-interpreter-using-systemlinqexpressionsinterpreter"></a>
## `using System.Linq.Expressions.Interpreter;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-interpreter-rôle"></a>
### Rôle

Contient l’infrastructure de l’interpréteur d’arbres d’expressions.

Type représentatif `LightLambda`.

<a name="entry-csharp-using-system-linq-expressions-interpreter-quand-lutiliser"></a>
### Quand l’utiliser

Si la génération de code est restreinte, utilisez `Compile(preferInterpretation: true)` sur un arbre compatible et vérifiez le comportement dans l’environnement cible.

<a name="entry-csharp-using-system-linq-expressions-interpreter-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Linq.Expressions.Interpreter;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-interpreter-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions)

<a name="entry-csharp-using-system-linq-expressions-using-systemlinqexpressions"></a>
## `using System.Linq.Expressions;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-rôle"></a>
### Rôle

Construit des arbres d’expressions inspectables pour des requêtes ou des règles dynamiques.

Type représentatif `Expression`.

<a name="entry-csharp-using-system-linq-expressions-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `Expression<Func<…>>` pour une condition que le générateur de requêtes doit inspecter ou que vous construisez avant de la compiler en délégué.

<a name="entry-csharp-using-system-linq-expressions-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Linq.Expressions;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Linq.Expressions.dll`
- L’assemblage transfère les types à une autre DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

<a name="entry-csharp-using-system-linq-expressions-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

<a name="entry-csharp-using-system-linq-expressions-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-media"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-media)

<a name="entry-csharp-using-system-media-using-systemmedia"></a>
## `using System.Media;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-media-rôle"></a>
### Rôle

Lit les sons WAV et les sons système de Windows.

Type représentatif `SoundPlayer`.

<a name="entry-csharp-using-system-media-quand-lutiliser"></a>
### Quand l’utiliser

Définissez `SoundPlayer.SoundLocation` pour une courte notification WAV sous Windows que l’application déclenchera séparément.

<a name="entry-csharp-using-system-media-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Media;`
- Assemblages `System.Windows.Extensions.dll`
- L’assemblage transfère les types à une autre DLL `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-media-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

<a name="entry-csharp-using-system-media-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

<a name="entry-csharp-using-system-media-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-cache"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache)

<a name="entry-csharp-using-system-net-cache-using-systemnetcache"></a>
## `using System.Net.Cache;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-cache-rôle"></a>
### Rôle

Contient les stratégies de cache de l’ancienne API WebRequest.

Type représentatif `HttpRequestCachePolicy`.

<a name="entry-csharp-using-system-net-cache-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `HttpRequestCachePolicy` pour diagnostiquer le rechargement des ressources dans une ancienne intégration `WebRequest`.

<a name="entry-csharp-using-system-net-cache-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Cache;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

<a name="entry-csharp-using-system-net-cache-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

<a name="entry-csharp-using-system-net-cache-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

<a name="entry-csharp-using-system-net-cache-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-headers"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers)

<a name="entry-csharp-using-system-net-http-headers-using-systemnethttpheaders"></a>
## `using System.Net.Http.Headers;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-headers-rôle"></a>
### Rôle

Analyse et met en forme les en-têtes HTTP typés.

Type représentatif `MediaTypeHeaderValue`.

<a name="entry-csharp-using-system-net-http-headers-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `MediaTypeHeaderValue` pour lire séparément le type de média et l’encodage de caractères d’un en-tête `Content-Type` reçu.

<a name="entry-csharp-using-system-net-http-headers-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Http.Headers;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Http.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-headers-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

<a name="entry-csharp-using-system-net-http-headers-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

<a name="entry-csharp-using-system-net-http-headers-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json)

<a name="entry-csharp-using-system-net-http-json-using-systemnethttpjson"></a>
## `using System.Net.Http.Json;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-json-rôle"></a>
### Rôle

Sérialise le corps des requêtes HTTP et désérialise les réponses JSON.

Type représentatif `JsonContent`.

<a name="entry-csharp-using-system-net-http-json-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `JsonContent.Create` pour convertir des données typées en corps HTTP JSON et vérifier la représentation avant l’envoi.

<a name="entry-csharp-using-system-net-http-json-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Http.Json;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Http.Json.dll`

<a name="entry-csharp-using-system-net-http-json-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

<a name="entry-csharp-using-system-net-http-json-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

<a name="entry-csharp-using-system-net-http-json-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics)

<a name="entry-csharp-using-system-net-http-metrics-using-systemnethttpmetrics"></a>
## `using System.Net.Http.Metrics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-metrics-rôle"></a>
### Rôle

Ajoute des balises de contexte aux métriques du client HTTP.

Type représentatif `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-quand-lutiliser"></a>
### Quand l’utiliser

Ajoutez aux métriques HTTP une étiquette à faible cardinalité, comme le nom de la fonctionnalité, avec `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Http.Metrics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-metrics-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

<a name="entry-csharp-using-system-net-http-metrics-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

<a name="entry-csharp-using-system-net-http-metrics-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http)

<a name="entry-csharp-using-system-net-http-using-systemnethttp"></a>
## `using System.Net.Http;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-rôle"></a>
### Rôle

Construit des requêtes HTTP et lit les réponses avec prise en charge de l’annulation et du traitement en flux.

Type représentatif `HttpClient`.

<a name="entry-csharp-using-system-net-http-quand-lutiliser"></a>
### Quand l’utiliser

Créez un `HttpRequestMessage` pour fixer la méthode, l’URL ou les en-têtes avant l’envoi via un `HttpClient` réutilisé.

<a name="entry-csharp-using-system-net-http-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Http;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Http.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

<a name="entry-csharp-using-system-net-http-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

<a name="entry-csharp-using-system-net-http-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mail"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail)

<a name="entry-csharp-using-system-net-mail-using-systemnetmail"></a>
## `using System.Net.Mail;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mail-rôle"></a>
### Rôle

Modélise les adresses électroniques, les messages, les pièces jointes et le transport SMTP historique.

Type représentatif `MailMessage`.

<a name="entry-csharp-using-system-net-mail-quand-lutiliser"></a>
### Quand l’utiliser

Préparez les destinataires, l’objet et le corps d’une notification avec `MailMessage` pour en afficher un aperçu avant l’envoi.

<a name="entry-csharp-using-system-net-mail-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Mail;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Mail.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-mail-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

<a name="entry-csharp-using-system-net-mail-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

<a name="entry-csharp-using-system-net-mail-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime)

<a name="entry-csharp-using-system-net-mime-using-systemnetmime"></a>
## `using System.Net.Mime;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mime-rôle"></a>
### Rôle

Décrit les types de contenu MIME, la disposition des pièces jointes et les encodages de transfert.

Type représentatif `ContentType`.

<a name="entry-csharp-using-system-net-mime-quand-lutiliser"></a>
### Quand l’utiliser

Analysez la déclaration MIME d’une pièce jointe texte avec `ContentType` et conservez séparément la valeur de `charset`.

<a name="entry-csharp-using-system-net-mime-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Mime;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Mail.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Mail.dll`

<a name="entry-csharp-using-system-net-mime-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

<a name="entry-csharp-using-system-net-mime-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

<a name="entry-csharp-using-system-net-mime-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-networkinformation"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation)

<a name="entry-csharp-using-system-net-networkinformation-using-systemnetnetworkinformation"></a>
## `using System.Net.NetworkInformation;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-networkinformation-rôle"></a>
### Rôle

Modélise les adresses des interfaces réseau et récupère les statistiques locales.

Type représentatif `PhysicalAddress`.

<a name="entry-csharp-using-system-net-networkinformation-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `PhysicalAddress.Parse` dans un outil de diagnostic pour valider une adresse MAC connue, puis vérifiez sa longueur en octets.

<a name="entry-csharp-using-system-net-networkinformation-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.NetworkInformation;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-networkinformation-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

<a name="entry-csharp-using-system-net-networkinformation-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

<a name="entry-csharp-using-system-net-networkinformation-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer-collaboration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-using-systemnetpeertopeercollaboration"></a>
## `using System.Net.PeerToPeer.Collaboration;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-rôle"></a>
### Rôle

Contient les anciennes autorisations de collaboration pair à pair.

Type représentatif `PeerCollaborationPermission`.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-quand-lutiliser"></a>
### Quand l’utiliser

Consultez `PeerCollaborationPermission` lors de l’audit d’une ancienne intégration Windows de contacts et d’invitations entre pairs.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Net.PeerToPeer.Collaboration;`
- Assemblages `System.Security.Permissions.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-collaboration-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer)

<a name="entry-csharp-using-system-net-peertopeer-using-systemnetpeertopeer"></a>
## `using System.Net.PeerToPeer;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-rôle"></a>
### Rôle

Contient les métadonnées d’autorisation PNRP obsolètes des anciens assemblys.

Type représentatif `PnrpPermission`.

<a name="entry-csharp-using-system-net-peertopeer-quand-lutiliser"></a>
### Quand l’utiliser

Consultez `PnrpScope` lors du portage de code .NET Framework qui enregistrait des noms de pairs par PNRP.

<a name="entry-csharp-using-system-net-peertopeer-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Net.PeerToPeer;`
- Assemblages `System.Security.Permissions.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

<a name="entry-csharp-using-system-net-peertopeer-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-quic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic)

<a name="entry-csharp-using-system-net-quic-using-systemnetquic"></a>
## `using System.Net.Quic;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-quic-rôle"></a>
### Rôle

Représente les connexions QUIC et les flux qu’elles multiplexent.

Type représentatif `QuicConnection`.

<a name="entry-csharp-using-system-net-quic-quand-lutiliser"></a>
### Quand l’utiliser

Vérifiez `QuicConnection.IsSupported` avant de choisir QUIC et proposez un autre transport si la plateforme ne le prend pas en charge.

<a name="entry-csharp-using-system-net-quic-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Quic;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Quic.dll`

<a name="entry-csharp-using-system-net-quic-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

<a name="entry-csharp-using-system-net-quic-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

<a name="entry-csharp-using-system-net-quic-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security)

<a name="entry-csharp-using-system-net-security-using-systemnetsecurity"></a>
## `using System.Net.Security;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-security-rôle"></a>
### Rôle

Configure TLS et l’authentification des flux sécurisés.

Type représentatif `SslClientAuthenticationOptions`.

<a name="entry-csharp-using-system-net-security-quand-lutiliser"></a>
### Quand l’utiliser

Lorsque l’application gère TLS côté client via `SslStream`, indiquez le nom DNS attendu du serveur dans `SslClientAuthenticationOptions.TargetHost`.

<a name="entry-csharp-using-system-net-security-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Security;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-net-security-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

<a name="entry-csharp-using-system-net-security-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

<a name="entry-csharp-using-system-net-security-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-serversentevents"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents)

<a name="entry-csharp-using-system-net-serversentevents-using-systemnetserversentevents"></a>
## `using System.Net.ServerSentEvents;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-serversentevents-rôle"></a>
### Rôle

Analyse et met en forme des flux Server-Sent Events.

Type représentatif `SseParser`.

<a name="entry-csharp-using-system-net-serversentevents-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `SseParser` pour lire les événements complets un par un quand le serveur maintient un flux `text/event-stream` ouvert.

<a name="entry-csharp-using-system-net-serversentevents-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.ServerSentEvents;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.ServerSentEvents.dll`

<a name="entry-csharp-using-system-net-serversentevents-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

<a name="entry-csharp-using-system-net-serversentevents-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

<a name="entry-csharp-using-system-net-serversentevents-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-sockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets)

<a name="entry-csharp-using-system-net-sockets-using-systemnetsockets"></a>
## `using System.Net.Sockets;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-sockets-rôle"></a>
### Rôle

Modélise les points de terminaison de transport et les clients ou serveurs bas niveau utilisant des sockets.

Type représentatif `Socket`.

<a name="entry-csharp-using-system-net-sockets-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `Socket` si un protocole exige de contrôler la famille d’adresses, le type de flux et les entrées-sorties TCP.

<a name="entry-csharp-using-system-net-sockets-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.Sockets;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

<a name="entry-csharp-using-system-net-sockets-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

<a name="entry-csharp-using-system-net-sockets-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

<a name="entry-csharp-using-system-net-sockets-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-websockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets)

<a name="entry-csharp-using-system-net-websockets-using-systemnetwebsockets"></a>
## `using System.Net.WebSockets;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-websockets-rôle"></a>
### Rôle

Définit les sessions, les trames et les états de fermeture WebSocket.

Type représentatif `ClientWebSocket`.

<a name="entry-csharp-using-system-net-websockets-quand-lutiliser"></a>
### Quand l’utiliser

Dans un client de mises à jour en direct, consultez `ClientWebSocket.State` pour décider de lire la connexion bidirectionnelle ou de la fermer.

<a name="entry-csharp-using-system-net-websockets-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net.WebSockets;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

<a name="entry-csharp-using-system-net-websockets-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

<a name="entry-csharp-using-system-net-websockets-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

<a name="entry-csharp-using-system-net-websockets-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net)

<a name="entry-csharp-using-system-net-using-systemnet"></a>
## `using System.Net;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-rôle"></a>
### Rôle

Représente les adresses IP, les points de terminaison, les cookies et les paramètres de connexion.

Type représentatif `IPAddress`.

<a name="entry-csharp-using-system-net-quand-lutiliser"></a>
### Quand l’utiliser

Pour un service de test limité aux connexions locales, choisissez `IPAddress.Loopback` et un port dans un `IPEndPoint`.

<a name="entry-csharp-using-system-net-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Net;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

<a name="entry-csharp-using-system-net-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

<a name="entry-csharp-using-system-net-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-numerics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics)

<a name="entry-csharp-using-system-numerics-using-systemnumerics"></a>
## `using System.Numerics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-numerics-rôle"></a>
### Rôle

Fournit des entiers de taille arbitraire, des nombres complexes et des vecteurs numériques.

Type représentatif `BigInteger`.

<a name="entry-csharp-using-system-numerics-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `BigInteger` au-delà de la capacité de `long` et vérifiez la plage avant de revenir à un entier de taille fixe.

<a name="entry-csharp-using-system-numerics-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Numerics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- L’assemblage transfère les types à une autre DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-numerics-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

<a name="entry-csharp-using-system-numerics-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

<a name="entry-csharp-using-system-numerics-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-emit"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit)

<a name="entry-csharp-using-system-reflection-emit-using-systemreflectionemit"></a>
## `using System.Reflection.Emit;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-emit-rôle"></a>
### Rôle

Crée des méthodes à l’exécution et émet de l’IL pour le code généré.

Type représentatif `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-quand-lutiliser"></a>
### Quand l’utiliser

Dans un environnement compatible avec le code dynamique, créez un petit délégué IL à appeler plusieurs fois avec `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Reflection.Emit;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

<a name="entry-csharp-using-system-reflection-emit-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

<a name="entry-csharp-using-system-reflection-emit-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

<a name="entry-csharp-using-system-reflection-emit-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata-ecma335"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-using-systemreflectionmetadataecma335"></a>
## `using System.Reflection.Metadata.Ecma335;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-rôle"></a>
### Rôle

Construit ou décode des tables et des jetons de métadonnées conformes à ECMA-335.

Type représentatif `MetadataBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `MetadataBuilder.GetOrAddString` pour obtenir un handle de chaîne à placer dans une ligne de métadonnées .NET.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Reflection.Metadata.Ecma335;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-metadata-ecma335-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata)

<a name="entry-csharp-using-system-reflection-metadata-using-systemreflectionmetadata"></a>
## `using System.Reflection.Metadata;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-rôle"></a>
### Rôle

Lit ou construit les métadonnées managées sans exécuter l’assembly cible.

Type représentatif `BlobBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `BlobBuilder` dans un outil d’assembly pour produire la suite d’octets exacte d’un blob de métadonnées.

<a name="entry-csharp-using-system-reflection-metadata-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Reflection.Metadata;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-reflection-metadata-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

<a name="entry-csharp-using-system-reflection-metadata-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-portableexecutable"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable)

<a name="entry-csharp-using-system-reflection-portableexecutable-using-systemreflectionportableexecutable"></a>
## `using System.Reflection.PortableExecutable;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-portableexecutable-rôle"></a>
### Rôle

Inspecte les en-têtes PE et CLR dans les exécutables et les DLL.

Type représentatif `PEReader`.

<a name="entry-csharp-using-system-reflection-portableexecutable-quand-lutiliser"></a>
### Quand l’utiliser

Vérifiez avec `PEReader.HasMetadata` si une DLL sur disque contient des métadonnées .NET avant d’inspecter les tables.

<a name="entry-csharp-using-system-reflection-portableexecutable-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Reflection.PortableExecutable;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-portableexecutable-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection)

<a name="entry-csharp-using-system-reflection-using-systemreflection"></a>
## `using System.Reflection;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-rôle"></a>
### Rôle

Inspecte les types, les attributs, les constructeurs et les membres du CLR.

Type représentatif `BindingFlags`.

<a name="entry-csharp-using-system-reflection-quand-lutiliser"></a>
### Quand l’utiliser

Recherchez une propriété d’un type connu à l’exécution avec `GetProperty` et des `BindingFlags` explicites, en gérant l’absence de résultat.

<a name="entry-csharp-using-system-reflection-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Reflection;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- L’assemblage transfère les types à une autre DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-reflection-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

<a name="entry-csharp-using-system-reflection-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

<a name="entry-csharp-using-system-reflection-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-resources"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources)

<a name="entry-csharp-using-system-resources-using-systemresources"></a>
## `using System.Resources;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-resources-rôle"></a>
### Rôle

Lit, écrit et sélectionne les ressources compilées localisées.

Type représentatif `ResourceWriter`.

<a name="entry-csharp-using-system-resources-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `ResourceWriter` pour transformer des paires clé-valeur, comme les libellés d’interface, en données binaires `.resources`.

<a name="entry-csharp-using-system-resources-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Resources;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-resources-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

<a name="entry-csharp-using-system-resources-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

<a name="entry-csharp-using-system-resources-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices)

<a name="entry-csharp-using-system-runtime-compilerservices-using-systemruntimecompilerservices"></a>
## `using System.Runtime.CompilerServices;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-compilerservices-rôle"></a>
### Rôle

Expose les attributs et les utilitaires utilisés par le compilateur et l’environnement d’exécution.

Type représentatif `CallerMemberNameAttribute`.

<a name="entry-csharp-using-system-runtime-compilerservices-quand-lutiliser"></a>
### Quand l’utiliser

Placez `[CallerMemberName]` sur un paramètre facultatif pour fournir automatiquement le nom du membre appelant à un utilitaire de journalisation.

<a name="entry-csharp-using-system-runtime-compilerservices-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.CompilerServices;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- L’assemblage transfère les types à une autre DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-compilerservices-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-compilerservices-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

<a name="entry-csharp-using-system-runtime-compilerservices-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-constrainedexecution"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution)

<a name="entry-csharp-using-system-runtime-constrainedexecution-using-systemruntimeconstrainedexecution"></a>
## `using System.Runtime.ConstrainedExecution;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-constrainedexecution-rôle"></a>
### Rôle

Contient les anciens contrats de fiabilité et les marqueurs d’exécution contrainte.

Type représentatif `Cer`.

<a name="entry-csharp-using-system-runtime-constrainedexecution-quand-lutiliser"></a>
### Quand l’utiliser

Lors d’un portage de .NET Framework, examinez `Cer` et les anciennes annotations de fiabilité au regard des garanties de l’environnement cible.

<a name="entry-csharp-using-system-runtime-constrainedexecution-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.ConstrainedExecution;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-constrainedexecution-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-exceptionservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices)

<a name="entry-csharp-using-system-runtime-exceptionservices-using-systemruntimeexceptionservices"></a>
## `using System.Runtime.ExceptionServices;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-exceptionservices-rôle"></a>
### Rôle

Transmet les informations d’une exception en conservant ses détails de propagation.

Type représentatif `ExceptionDispatchInfo`.

<a name="entry-csharp-using-system-runtime-exceptionservices-quand-lutiliser"></a>
### Quand l’utiliser

Capturez une exception avec `ExceptionDispatchInfo.Capture` pour la relancer plus tard en préservant la pile d’origine.

<a name="entry-csharp-using-system-runtime-exceptionservices-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.ExceptionServices;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exceptionservices-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

<a name="entry-csharp-using-system-runtime-exceptionservices-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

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

<a name="entry-csharp-using-system-runtime-exceptionservices-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-comtypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-using-systemruntimeinteropservicescomtypes"></a>
## `using System.Runtime.InteropServices.ComTypes;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-rôle"></a>
### Rôle

Représente les interfaces et dispositions COM utilisées pour l’interopérabilité avec Windows.

Type représentatif `STATSTG`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-quand-lutiliser"></a>
### Quand l’utiliser

Lisez dans `STATSTG.cbSize` la taille du flux renvoyée par le composant COM Windows via `IStream.Stat`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.ComTypes;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-java"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java)

<a name="entry-csharp-using-system-runtime-interopservices-java-using-systemruntimeinteropservicesjava"></a>
## `using System.Runtime.InteropServices.Java;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-java-rôle"></a>
### Rôle

Fournit l’infrastructure du CLR pour les échanges avec l’environnement d’exécution Java.

Type représentatif `JavaMarshal`.

<a name="entry-csharp-using-system-runtime-interopservices-java-quand-lutiliser"></a>
### Quand l’utiliser

Consultez `JavaMarshal` si un adaptateur doit transférer des valeurs entre .NET et Java sur un environnement doté de cette passerelle.

<a name="entry-csharp-using-system-runtime-interopservices-java-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.Java;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-java-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-javascript"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-using-systemruntimeinteropservicesjavascript"></a>
## `using System.Runtime.InteropServices.JavaScript;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-rôle"></a>
### Rôle

Relie .NET et JavaScript dans les navigateurs ou les environnements WebAssembly pris en charge.

Type représentatif `JSImportAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-quand-lutiliser"></a>
### Quand l’utiliser

Ajoutez `JSImport` à la déclaration partielle correspondante pour appeler une fonction d’un module JavaScript importé depuis une application .NET dans le navigateur.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.JavaScript;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Runtime.InteropServices.JavaScript.dll`

<a name="entry-csharp-using-system-runtime-interopservices-javascript-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-marshalling"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-using-systemruntimeinteropservicesmarshalling"></a>
## `using System.Runtime.InteropServices.Marshalling;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-rôle"></a>
### Rôle

Configure la façon dont le code d’interopérabilité généré convertit les données entre code managé et natif.

Type représentatif `MarshalUsingAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `MarshalUsingAttribute` pour convertir explicitement un paramètre natif, par exemple une chaîne .NET en UTF-8.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.Marshalling;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-objectivec"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-using-systemruntimeinteropservicesobjectivec"></a>
## `using System.Runtime.InteropServices.ObjectiveC;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-rôle"></a>
### Rôle

Contient les types d’interopérabilité Objective-C avec suivi pour les plateformes Apple.

Type représentatif `ObjectiveCTrackedTypeAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-quand-lutiliser"></a>
### Quand l’utiliser

Consultez `ObjectiveCTrackedTypeAttribute` pour examiner les types suivis par l’environnement d’interopérabilité Objective-C sur Apple.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.ObjectiveC;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-swift"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift)

<a name="entry-csharp-using-system-runtime-interopservices-swift-using-systemruntimeinteropservicesswift"></a>
## `using System.Runtime.InteropServices.Swift;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-swift-rôle"></a>
### Rôle

Modélise les valeurs transmises selon la convention d’appel de Swift.

Type représentatif `SwiftError`.

<a name="entry-csharp-using-system-runtime-interopservices-swift-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `SwiftError` lorsqu’une déclaration native à la frontière de l’ABI Swift représente son paramètre d’erreur dédié.

<a name="entry-csharp-using-system-runtime-interopservices-swift-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.Swift;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-swift-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices)

<a name="entry-csharp-using-system-runtime-interopservices-using-systemruntimeinteropservices"></a>
## `using System.Runtime.InteropServices;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-rôle"></a>
### Rôle

Indique les détails de la plateforme et décrit l’interopérabilité entre code managé et code natif.

Type représentatif `RuntimeInformation`.

<a name="entry-csharp-using-system-runtime-interopservices-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `RuntimeInformation.ProcessArchitecture` pour choisir une bibliothèque native adaptée à l’architecture du processus en cours.

<a name="entry-csharp-using-system-runtime-interopservices-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- L’assemblage transfère les types à une autre DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-interopservices-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

<a name="entry-csharp-using-system-runtime-interopservices-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-arm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-using-systemruntimeintrinsicsarm"></a>
## `using System.Runtime.Intrinsics.Arm;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-rôle"></a>
### Rôle

Expose les instructions vectorielles et processeur propres à ARM.

Type représentatif `AdvSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-quand-lutiliser"></a>
### Quand l’utiliser

Vérifiez `AdvSimd.IsSupported` avant le chemin SIMD ARM et gardez une solution portable pour les autres matériels.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics.Arm;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-arm-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-wasm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-using-systemruntimeintrinsicswasm"></a>
## `using System.Runtime.Intrinsics.Wasm;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-rôle"></a>
### Rôle

Expose les instructions SIMD compactées pour les cibles WebAssembly.

Type représentatif `PackedSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-quand-lutiliser"></a>
### Quand l’utiliser

Vérifiez `PackedSimd.IsSupported` avant d’utiliser les vecteurs compactés dans une compilation WebAssembly.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics.Wasm;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-x86"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-using-systemruntimeintrinsicsx86"></a>
## `using System.Runtime.Intrinsics.X86;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-rôle"></a>
### Rôle

Expose les instructions vectorielles et processeur pour x86 et x64.

Type représentatif `Avx2`.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `Avx2.IsSupported` pour sélectionner une boucle AVX2 mesurée et conservez sa variante portable.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics.X86;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-x86-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics)

<a name="entry-csharp-using-system-runtime-intrinsics-using-systemruntimeintrinsics"></a>
## `using System.Runtime.Intrinsics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-rôle"></a>
### Rôle

Crée des vecteurs de largeur fixe pour les opérations parallèles sur les données.

Type représentatif `Vector128`.

<a name="entry-csharp-using-system-runtime-intrinsics-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `Vector128` lorsqu’une boucle mesurée gagne à traiter plusieurs éléments de même largeur à la fois.

<a name="entry-csharp-using-system-runtime-intrinsics-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

<a name="entry-csharp-using-system-runtime-intrinsics-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-loader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader)

<a name="entry-csharp-using-system-runtime-loader-using-systemruntimeloader"></a>
## `using System.Runtime.Loader;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-loader-rôle"></a>
### Rôle

Sépare les contextes de chargement d’assemblys et leurs règles de résolution.

Type représentatif `AssemblyLoadContext`.

<a name="entry-csharp-using-system-runtime-loader-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `AssemblyLoadContext.GetLoadContext` pour identifier le contexte qui a chargé un assembly dans une application avec extensions.

<a name="entry-csharp-using-system-runtime-loader-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Loader;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-loader-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

<a name="entry-csharp-using-system-runtime-loader-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

<a name="entry-csharp-using-system-runtime-loader-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-remoting"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting)

<a name="entry-csharp-using-system-runtime-remoting-using-systemruntimeremoting"></a>
## `using System.Runtime.Remoting;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-remoting-rôle"></a>
### Rôle

Contient des types de compatibilité hérités comme ObjectHandle.

Type représentatif `ObjectHandle`.

<a name="entry-csharp-using-system-runtime-remoting-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `ObjectHandle.Unwrap` lorsque l’ancienne interface d’activation renvoie encore une valeur encapsulée.

<a name="entry-csharp-using-system-runtime-remoting-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Remoting;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-remoting-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

<a name="entry-csharp-using-system-runtime-remoting-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

<a name="entry-csharp-using-system-runtime-remoting-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-datacontracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-using-systemruntimeserializationdatacontracts"></a>
## `using System.Runtime.Serialization.DataContracts;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-rôle"></a>
### Rôle

Contient l’infrastructure des métadonnées de contrats de données.

Type représentatif `DataContract`.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-quand-lutiliser"></a>
### Quand l’utiliser

Examinez `DataContract` pour diagnostiquer le sérialiseur ou la compatibilité des assemblys avec la représentation de son contrat.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.DataContracts;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.DataContractSerialization.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.DataContractSerialization.dll`

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters-binary"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-using-systemruntimeserializationformattersbinary"></a>
## `using System.Runtime.Serialization.Formatters.Binary;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-rôle"></a>
### Rôle

Identifie l’API BinaryFormatter obsolète pour les travaux de migration.

Type représentatif `BinaryFormatter`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-quand-lutiliser"></a>
### Quand l’utiliser

Lors d’une migration de format, repérez `BinaryFormatter` et prévoyez son remplacement par un format pris en charge à schéma explicite.

Les méthodes de sérialisation intégrées de BinaryFormatter lèvent PlatformNotSupportedException sous .NET 10.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.Formatters.Binary;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Runtime.Serialization.Formatters.dll`
- L’assemblage transfère les types à une autre DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters)

<a name="entry-csharp-using-system-runtime-serialization-formatters-using-systemruntimeserializationformatters"></a>
## `using System.Runtime.Serialization.Formatters;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-rôle"></a>
### Rôle

Contient les énumérations de compatibilité des anciennes API de mise en forme.

Type représentatif `TypeFilterLevel`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-quand-lutiliser"></a>
### Quand l’utiliser

Lors d’une migration de données anciennes, interprétez `TypeFilterLevel` comme un paramètre de l’ancien formateur.

<a name="entry-csharp-using-system-runtime-serialization-formatters-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.Formatters;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Runtime.Serialization.Formatters.dll`
- L’assemblage transfère les types à une autre DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json)

<a name="entry-csharp-using-system-runtime-serialization-json-using-systemruntimeserializationjson"></a>
## `using System.Runtime.Serialization.Json;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-json-rôle"></a>
### Rôle

Lit et écrit le JSON pour le code basé sur des contrats de données.

Type représentatif `DataContractJsonSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-json-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `DataContractJsonSerializer` pour rester compatible avec un client qui dépend déjà de sa représentation JSON.

<a name="entry-csharp-using-system-runtime-serialization-json-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.Json;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.DataContractSerialization.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

<a name="entry-csharp-using-system-runtime-serialization-json-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-json-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

<a name="entry-csharp-using-system-runtime-serialization-json-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization)

<a name="entry-csharp-using-system-runtime-serialization-using-systemruntimeserialization"></a>
## `using System.Runtime.Serialization;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-rôle"></a>
### Rôle

Sérialise des objets avec des contrats de données explicites et accepte des résolveurs personnalisés.

Type représentatif `DataContractSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `DataContractSerializer` pour échanger dans les deux sens une valeur typée entre des composants partageant déjà un contrat de données XML.

<a name="entry-csharp-using-system-runtime-serialization-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-serialization-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

<a name="entry-csharp-using-system-runtime-serialization-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-versioning"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning)

<a name="entry-csharp-using-system-runtime-versioning-using-systemruntimeversioning"></a>
## `using System.Runtime.Versioning;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-versioning-rôle"></a>
### Rôle

Indique les frameworks cibles, les plateformes et les exigences de compatibilité.

Type représentatif `TargetFrameworkAttribute`.

<a name="entry-csharp-using-system-runtime-versioning-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `FrameworkName` pour lire la famille et la version du framework cible dans les métadonnées d’un assembly.

<a name="entry-csharp-using-system-runtime-versioning-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Versioning;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-versioning-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-versioning-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

<a name="entry-csharp-using-system-runtime-versioning-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime)

<a name="entry-csharp-using-system-runtime-using-systemruntime"></a>
## `using System.Runtime;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-rôle"></a>
### Rôle

Expose les caractéristiques du CLR ainsi que les paramètres du ramasse-miettes.

Type représentatif `GCSettings`.

<a name="entry-csharp-using-system-runtime-quand-lutiliser"></a>
### Quand l’utiliser

Consignez le mode réel du GC du processus dans un rapport de performances avec `GCSettings.IsServerGC`.

<a name="entry-csharp-using-system-runtime-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Runtime;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

<a name="entry-csharp-using-system-runtime-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

<a name="entry-csharp-using-system-runtime-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-accesscontrol"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol)

<a name="entry-csharp-using-system-security-accesscontrol-using-systemsecurityaccesscontrol"></a>
## `using System.Security.AccessControl;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-accesscontrol-rôle"></a>
### Rôle

Modélise les listes de contrôle d’accès, les règles et les droits d’accès de Windows.

Type représentatif `AccessControlType`.

<a name="entry-csharp-using-system-security-accesscontrol-quand-lutiliser"></a>
### Quand l’utiliser

Choisissez un `AccessControlType` pour autoriser ou refuser un compte dans une règle d’accès Windows.

<a name="entry-csharp-using-system-security-accesscontrol-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.AccessControl;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- L’assemblage transfère les types à une autre DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

<a name="entry-csharp-using-system-security-accesscontrol-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

<a name="entry-csharp-using-system-security-accesscontrol-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

<a name="entry-csharp-using-system-security-accesscontrol-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication-extendedprotection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-using-systemsecurityauthenticationextendedprotection"></a>
## `using System.Security.Authentication.ExtendedProtection;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-rôle"></a>
### Rôle

Décrit la liaison de canal et les stratégies d’authentification étendue.

Type représentatif `ExtendedProtectionPolicy`.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-quand-lutiliser"></a>
### Quand l’utiliser

Consultez `ExtendedProtectionPolicy` pour vérifier si une authentification Windows intégrée exige la liaison de canal.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Authentication.ExtendedProtection;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-extendedprotection-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication)

<a name="entry-csharp-using-system-security-authentication-using-systemsecurityauthentication"></a>
## `using System.Security.Authentication;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-rôle"></a>
### Rôle

Définit les erreurs d’authentification et les identifiants de protocoles.

Type représentatif `SslProtocols`.

<a name="entry-csharp-using-system-security-authentication-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `SslProtocols.None` pour laisser la plateforme négocier la version TLS selon sa stratégie.

<a name="entry-csharp-using-system-security-authentication-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Authentication;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

<a name="entry-csharp-using-system-security-authentication-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

<a name="entry-csharp-using-system-security-authentication-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-claims"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims)

<a name="entry-csharp-using-system-security-claims-using-systemsecurityclaims"></a>
## `using System.Security.Claims;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-claims-rôle"></a>
### Rôle

Modélise les revendications, les identités et les principaux de sécurité pour prendre des décisions d’autorisation.

Type représentatif `Claim`.

<a name="entry-csharp-using-system-security-claims-quand-lutiliser"></a>
### Quand l’utiliser

Après l’authentification, portez un nom vérifié ou un autre attribut dans `Claim` et `ClaimsIdentity`.

<a name="entry-csharp-using-system-security-claims-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Claims;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Security.Claims.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Claims.dll`

<a name="entry-csharp-using-system-security-claims-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

<a name="entry-csharp-using-system-security-claims-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

<a name="entry-csharp-using-system-security-claims-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-pkcs"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs)

<a name="entry-csharp-using-system-security-cryptography-pkcs-using-systemsecuritycryptographypkcs"></a>
## `using System.Security.Cryptography.Pkcs;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-pkcs-rôle"></a>
### Rôle

Représente les messages CMS/PKCS #7 signés ou enveloppés.

Type représentatif `SignedCms`.

<a name="entry-csharp-using-system-security-cryptography-pkcs-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `SignedCms` pour vérifier la signature du contenu reçu dans un conteneur CMS ou PKCS#7.

<a name="entry-csharp-using-system-security-cryptography-pkcs-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Security.Cryptography.Pkcs;`
- Assemblages `System.Security.Cryptography.Pkcs.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Cryptography.Pkcs.dll`

<a name="entry-csharp-using-system-security-cryptography-pkcs-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-x509certificates"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-using-systemsecuritycryptographyx509certificates"></a>
## `using System.Security.Cryptography.X509Certificates;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-rôle"></a>
### Rôle

Lit et gère les certificats X.509, les demandes et les chaînes de certificats.

Type représentatif `X509Certificate2`.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `X500DistinguishedName` pour représenter ou inspecter le sujet X.509 avant la validation du certificat.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Cryptography.X509Certificates;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Security.Cryptography.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-security-cryptography-x509certificates-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-xml"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml)

<a name="entry-csharp-using-system-security-cryptography-xml-using-systemsecuritycryptographyxml"></a>
## `using System.Security.Cryptography.Xml;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-xml-rôle"></a>
### Rôle

Fournit des formats pour la signature et le chiffrement de documents XML.

Type représentatif `SignedXml`.

<a name="entry-csharp-using-system-security-cryptography-xml-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez une `Reference` avec un identifiant d’élément si la signature XML couvre une partie précise du document.

<a name="entry-csharp-using-system-security-cryptography-xml-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Security.Cryptography.Xml;`
- Assemblages `System.Security.Cryptography.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

<a name="entry-csharp-using-system-security-cryptography-xml-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

<a name="entry-csharp-using-system-security-cryptography-xml-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

<a name="entry-csharp-using-system-security-cryptography-xml-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography)

<a name="entry-csharp-using-system-security-cryptography-using-systemsecuritycryptography"></a>
## `using System.Security.Cryptography;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-rôle"></a>
### Rôle

Fournit des fonctions de hachage, des valeurs aléatoires sûres et des primitives de chiffrement.

Type représentatif `SHA256`.

<a name="entry-csharp-using-system-security-cryptography-quand-lutiliser"></a>
### Quand l’utiliser

Calculez l’empreinte des octets avec `SHA256.HashData` et comparez-la à une valeur attendue de source fiable.

<a name="entry-csharp-using-system-security-cryptography-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Cryptography;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

<a name="entry-csharp-using-system-security-cryptography-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

<a name="entry-csharp-using-system-security-cryptography-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

<a name="entry-csharp-using-system-security-cryptography-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-permissions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions)

<a name="entry-csharp-using-system-security-permissions-using-systemsecuritypermissions"></a>
## `using System.Security.Permissions;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-permissions-rôle"></a>
### Rôle

Contient les anciens attributs de sécurité d’accès du code utilisés par les assemblys historiques.

Type représentatif `SecurityPermissionAttribute`.

<a name="entry-csharp-using-system-security-permissions-quand-lutiliser"></a>
### Quand l’utiliser

Recherchez `SecurityPermissionAttribute` lors d’une migration .NET Framework pour repérer les dépendances à l’ancienne sécurité d’accès du code.

<a name="entry-csharp-using-system-security-permissions-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Permissions;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-permissions-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

<a name="entry-csharp-using-system-security-permissions-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

<a name="entry-csharp-using-system-security-permissions-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-policy"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy)

<a name="entry-csharp-using-system-security-policy-using-systemsecuritypolicy"></a>
## `using System.Security.Policy;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-policy-rôle"></a>
### Rôle

Contient les anciens objets de preuve utilisés par les stratégies d’approbation de .NET Framework.

Type représentatif `Evidence`.

<a name="entry-csharp-using-system-security-policy-quand-lutiliser"></a>
### Quand l’utiliser

Examinez `Evidence` lors d’un audit d’ancienne stratégie d’accès qui utilisait la provenance des assemblys.

<a name="entry-csharp-using-system-security-policy-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Policy;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Security.AccessControl.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-policy-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-principal"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal)

<a name="entry-csharp-using-system-security-principal-using-systemsecurityprincipal"></a>
## `using System.Security.Principal;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-principal-rôle"></a>
### Rôle

Représente les identités, les noms et l’appartenance à des rôles.

Type représentatif `GenericPrincipal`.

<a name="entry-csharp-using-system-security-principal-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `GenericPrincipal.IsInRole` pour autoriser une identité déjà vérifiée selon ses rôles de confiance.

<a name="entry-csharp-using-system-security-principal-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security.Principal;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-system-security-principal-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

<a name="entry-csharp-using-system-security-principal-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

<a name="entry-csharp-using-system-security-principal-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security)

<a name="entry-csharp-using-system-security-using-systemsecurity"></a>
## `using System.Security;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-rôle"></a>
### Rôle

Contient les exceptions communes de sécurité et les anciens contrats d’approbation.

Type représentatif `SecurityException`.

<a name="entry-csharp-using-system-security-quand-lutiliser"></a>
### Quand l’utiliser

Interceptez `SecurityException` si l’application doit afficher ou journaliser un refus d’accès signalé par une bibliothèque.

<a name="entry-csharp-using-system-security-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Security;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

<a name="entry-csharp-using-system-security-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

<a name="entry-csharp-using-system-security-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-servicemodel-syndication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-servicemodel-syndication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication)

<a name="entry-csharp-using-system-servicemodel-syndication-using-systemservicemodelsyndication"></a>
## `using System.ServiceModel.Syndication;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-servicemodel-syndication-rôle"></a>
### Rôle

Représente les flux RSS et Atom ainsi que leurs éléments.

Type représentatif `SyndicationFeed`.

<a name="entry-csharp-using-system-servicemodel-syndication-quand-lutiliser"></a>
### Quand l’utiliser

Créez un `SyndicationFeed` pour publier des annonces ou mises à jour de version en RSS ou Atom.

<a name="entry-csharp-using-system-servicemodel-syndication-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.ServiceModel.Syndication;`
- Assemblages `System.ServiceModel.Syndication.dll`
- L’assemblage transfère les types à une autre DLL `System.ServiceModel.Syndication.dll`

<a name="entry-csharp-using-system-servicemodel-syndication-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

<a name="entry-csharp-using-system-servicemodel-syndication-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

<a name="entry-csharp-using-system-servicemodel-syndication-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-serviceprocess"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-serviceprocess) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess)

<a name="entry-csharp-using-system-serviceprocess-using-systemserviceprocess"></a>
## `using System.ServiceProcess;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-serviceprocess-rôle"></a>
### Rôle

Interroge les services Windows et fournit des interfaces pour les contrôler.

Type représentatif `ServiceController`.

<a name="entry-csharp-using-system-serviceprocess-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `ServiceController` dans un outil d’administration Windows pour repérer un service installé par son nom système.

<a name="entry-csharp-using-system-serviceprocess-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.ServiceProcess;`
- Assemblages `System.ServiceProcess.ServiceController.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

<a name="entry-csharp-using-system-serviceprocess-exemple-court--cs"></a>
### Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

<a name="entry-csharp-using-system-serviceprocess-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

<a name="entry-csharp-using-system-serviceprocess-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-encodings-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web)

<a name="entry-csharp-using-system-text-encodings-web-using-systemtextencodingsweb"></a>
## `using System.Text.Encodings.Web;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-encodings-web-rôle"></a>
### Rôle

Échappe le texte destiné au HTML, à JavaScript et aux URL.

Type représentatif `HtmlEncoder`.

<a name="entry-csharp-using-system-text-encodings-web-quand-lutiliser"></a>
### Quand l’utiliser

Encodez le texte brut avec `HtmlEncoder` pour qu’un caractère comme `<` soit affiché comme texte en HTML.

<a name="entry-csharp-using-system-text-encodings-web-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text.Encodings.Web;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Encodings.Web.dll`

<a name="entry-csharp-using-system-text-encodings-web-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

<a name="entry-csharp-using-system-text-encodings-web-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

<a name="entry-csharp-using-system-text-encodings-web-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-nodes"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes)

<a name="entry-csharp-using-system-text-json-nodes-using-systemtextjsonnodes"></a>
## `using System.Text.Json.Nodes;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-nodes-rôle"></a>
### Rôle

Fournit une arborescence JSON modifiable pour les mises à jour ponctuelles.

Type représentatif `JsonObject`.

<a name="entry-csharp-using-system-text-json-nodes-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `JsonObject` pour modifier un champ en mémoire avant de réécrire l’intégralité de la structure JSON.

<a name="entry-csharp-using-system-text-json-nodes-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text.Json.Nodes;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-nodes-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

<a name="entry-csharp-using-system-text-json-nodes-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

<a name="entry-csharp-using-system-text-json-nodes-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema)

<a name="entry-csharp-using-system-text-json-schema-using-systemtextjsonschema"></a>
## `using System.Text.Json.Schema;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-schema-rôle"></a>
### Rôle

Exporte un schéma JSON qui décrit un contrat de sérialisation .NET.

Type représentatif `JsonSchemaExporter`.

<a name="entry-csharp-using-system-text-json-schema-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `JsonSchemaExporter` pour documenter ou valider la forme JSON d’un type selon les options actuelles du sérialiseur.

<a name="entry-csharp-using-system-text-json-schema-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text.Json.Schema;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-schema-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

<a name="entry-csharp-using-system-text-json-schema-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

<a name="entry-csharp-using-system-text-json-schema-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization-metadata"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata)

<a name="entry-csharp-using-system-text-json-serialization-metadata-using-systemtextjsonserializationmetadata"></a>
## `using System.Text.Json.Serialization.Metadata;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-metadata-rôle"></a>
### Rôle

Personnalise le contrat obtenu par réflexion qu’utilise le sérialiseur JSON.

Type représentatif `DefaultJsonTypeInfoResolver`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `DefaultJsonTypeInfoResolver` pour le diagnostic ou la personnalisation qui exige le contrat de type vu par `JsonSerializer`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text.Json.Serialization.Metadata;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-metadata-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization)

<a name="entry-csharp-using-system-text-json-serialization-using-systemtextjsonserialization"></a>
## `using System.Text.Json.Serialization;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-rôle"></a>
### Rôle

Contrôle les noms JSON, les convertisseurs et les contrats générés à partir du code source.

Type représentatif `JsonPropertyNameAttribute`.

<a name="entry-csharp-using-system-text-json-serialization-quand-lutiliser"></a>
### Quand l’utiliser

Définissez `JsonPropertyName` quand le nom externe d’un champ JSON doit rester stable après le renommage de la propriété C#.

<a name="entry-csharp-using-system-text-json-serialization-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text.Json.Serialization;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

<a name="entry-csharp-using-system-text-json-serialization-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json)

<a name="entry-csharp-using-system-text-json-using-systemtextjson"></a>
## `using System.Text.Json;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-rôle"></a>
### Rôle

Lit le JSON structuré et sérialise les objets .NET ordinaires.

Type représentatif `JsonDocument`.

<a name="entry-csharp-using-system-text-json-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `JsonDocument` pour lire quelques propriétés JSON, puis libérez le document après l’inspection.

<a name="entry-csharp-using-system-text-json-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text.Json;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

<a name="entry-csharp-using-system-text-json-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

<a name="entry-csharp-using-system-text-json-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-unicode"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode)

<a name="entry-csharp-using-system-text-unicode-using-systemtextunicode"></a>
## `using System.Text.Unicode;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-unicode-rôle"></a>
### Rôle

Définit des blocs Unicode et des utilitaires pour traiter directement le texte UTF-8.

Type représentatif `UnicodeRanges`.

<a name="entry-csharp-using-system-text-unicode-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `UnicodeRanges` pour autoriser une plage particulière dans un encodeur, comme le latin de base.

<a name="entry-csharp-using-system-text-unicode-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text.Unicode;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-text-unicode-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

<a name="entry-csharp-using-system-text-unicode-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

<a name="entry-csharp-using-system-text-unicode-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text)

<a name="entry-csharp-using-system-text-using-systemtext"></a>
## `using System.Text;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-rôle"></a>
### Rôle

Construit et encode du texte et traite les valeurs scalaires Unicode.

Type représentatif `StringBuilder`.

<a name="entry-csharp-using-system-text-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `StringBuilder` pour assembler un rapport par ajouts successifs et produisez la chaîne finale après la boucle.

<a name="entry-csharp-using-system-text-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Text;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

<a name="entry-csharp-using-system-text-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

<a name="entry-csharp-using-system-text-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-text-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-channels"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels)

<a name="entry-csharp-using-system-threading-channels-using-systemthreadingchannels"></a>
## `using System.Threading.Channels;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-channels-rôle"></a>
### Rôle

Fournit des files asynchrones producteur-consommateur à capacité limitée ou illimitée.

Type représentatif `Channel`.

<a name="entry-csharp-using-system-threading-channels-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `Channel.CreateBounded` si les producteurs peuvent dépasser les consommateurs et que les éléments en attente doivent être limités en mémoire.

<a name="entry-csharp-using-system-threading-channels-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Threading.Channels;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Threading.Channels.dll`

<a name="entry-csharp-using-system-threading-channels-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

<a name="entry-csharp-using-system-threading-channels-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

<a name="entry-csharp-using-system-threading-channels-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-dataflow"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow)

<a name="entry-csharp-using-system-threading-tasks-dataflow-using-systemthreadingtasksdataflow"></a>
## `using System.Threading.Tasks.Dataflow;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-dataflow-rôle"></a>
### Rôle

Relie les étapes de traitement asynchrone au moyen de blocs configurables.

Type représentatif `BufferBlock<int>`.

<a name="entry-csharp-using-system-threading-tasks-dataflow-quand-lutiliser"></a>
### Quand l’utiliser

Placez un `BufferBlock<T>` entre deux étapes asynchrones lorsque les messages intermédiaires doivent attendre l’étape suivante.

<a name="entry-csharp-using-system-threading-tasks-dataflow-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Threading.Tasks.Dataflow;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Threading.Tasks.Dataflow.dll`

<a name="entry-csharp-using-system-threading-tasks-dataflow-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-sources"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources)

<a name="entry-csharp-using-system-threading-tasks-sources-using-systemthreadingtaskssources"></a>
## `using System.Threading.Tasks.Sources;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-sources-rôle"></a>
### Rôle

Contient des sources de bas niveau pour fournir les résultats de ValueTask et planifier leur traitement.

Type représentatif `ManualResetValueTaskSourceCore<int>`.

<a name="entry-csharp-using-system-threading-tasks-sources-quand-lutiliser"></a>
### Quand l’utiliser

Dans une source `ValueTask` réutilisable, incluez `Version` dans le jeton et appelez `Reset` après lecture du résultat.

<a name="entry-csharp-using-system-threading-tasks-sources-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Threading.Tasks.Sources;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-threading-tasks-sources-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-sources-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

<a name="entry-csharp-using-system-threading-tasks-sources-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading)

<a name="entry-csharp-using-system-threading-using-systemthreading"></a>
## `using System.Threading;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-rôle"></a>
### Rôle

Fournit des primitives d’annulation, de synchronisation et de coordination des threads.

Type représentatif `CancellationTokenSource`.

<a name="entry-csharp-using-system-threading-quand-lutiliser"></a>
### Quand l’utiliser

Transmettez `CancellationTokenSource.Token` à une opération longue pour l’arrêter à la fermeture d’une fenêtre ou lors d’une annulation.

<a name="entry-csharp-using-system-threading-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Importé automatiquement dans .csx `using System.Threading;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

<a name="entry-csharp-using-system-threading-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

<a name="entry-csharp-using-system-threading-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

<a name="entry-csharp-using-system-threading-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-timers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers)

<a name="entry-csharp-using-system-timers-using-systemtimers"></a>
## `using System.Timers;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-timers-rôle"></a>
### Rôle

Planifie, au moyen d’un minuteur, des événements uniques ou répétés à l’expiration d’un intervalle.

Type représentatif `Timer`.

<a name="entry-csharp-using-system-timers-quand-lutiliser"></a>
### Quand l’utiliser

Configurez `AutoReset = false` sur `System.Timers.Timer` pour déclencher un seul rappel de diagnostic après un intervalle.

<a name="entry-csharp-using-system-timers-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Timers;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.TypeConverter.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-timers-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

<a name="entry-csharp-using-system-timers-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

<a name="entry-csharp-using-system-timers-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-transactions"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions)

<a name="entry-csharp-using-system-transactions-using-systemtransactions"></a>
## `using System.Transactions;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-transactions-rôle"></a>
### Rôle

Regroupe les opérations dans une transaction qui les valide ou les annule ensemble.

Type représentatif `TransactionScope`.

<a name="entry-csharp-using-system-transactions-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `TransactionScope` pour valider ensemble des opérations dans un stockage transactionnel, puis appelez `Complete` après leur réussite.

<a name="entry-csharp-using-system-transactions-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Transactions;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Transactions.Local.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

<a name="entry-csharp-using-system-transactions-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

<a name="entry-csharp-using-system-transactions-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

<a name="entry-csharp-using-system-transactions-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-web)

<a name="entry-csharp-using-system-web-using-systemweb"></a>
## `using System.Web;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-web-rôle"></a>
### Rôle

Contient des utilitaires Web pour encoder les URL, le HTML et les chaînes de requête.

Type représentatif `HttpUtility`.

<a name="entry-csharp-using-system-web-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `HttpUtility.ParseQueryString` dans le code de compatibilité pour lire un paramètre nommé de la requête d’une URL.

<a name="entry-csharp-using-system-web-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Web;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Web.HttpUtility.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

<a name="entry-csharp-using-system-web-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

<a name="entry-csharp-using-system-web-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

<a name="entry-csharp-using-system-web-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-input"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input)

<a name="entry-csharp-using-system-windows-input-using-systemwindowsinput"></a>
## `using System.Windows.Input;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-input-rôle"></a>
### Rôle

Définit un contrat de commande couramment utilisé dans les liaisons d’interface utilisateur.

Type représentatif `ICommand`.

<a name="entry-csharp-using-system-windows-input-quand-lutiliser"></a>
### Quand l’utiliser

Liez `ICommand` à un bouton dans une interface compatible quand `CanExecute` doit en déterminer la disponibilité.

<a name="entry-csharp-using-system-windows-input-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Windows.Input;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ObjectModel.dll`
- L’assemblage transfère les types à une autre DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-input-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

<a name="entry-csharp-using-system-windows-input-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

<a name="entry-csharp-using-system-windows-input-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-markup"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup)

<a name="entry-csharp-using-system-windows-markup-using-systemwindowsmarkup"></a>
## `using System.Windows.Markup;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-markup-rôle"></a>
### Rôle

Contient les métadonnées utilisées par les outils XAML pour sérialiser les valeurs.

Type représentatif `ValueSerializerAttribute`.

<a name="entry-csharp-using-system-windows-markup-quand-lutiliser"></a>
### Quand l’utiliser

Consultez `ValueSerializerAttribute` quand un outil XAML recherche le mécanisme propre au type pour convertir une valeur en texte.

<a name="entry-csharp-using-system-windows-markup-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Windows.Markup;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ObjectModel.dll`
- L’assemblage transfère les types à une autre DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-markup-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-linq"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq)

<a name="entry-csharp-using-system-xml-linq-using-systemxmllinq"></a>
## `using System.Xml.Linq;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-linq-rôle"></a>
### Rôle

Représente des arborescences XML que LINQ permet d’interroger et de modifier.

Type représentatif `XElement`.

<a name="entry-csharp-using-system-xml-linq-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `XElement` si un petit document XML tient en mémoire et qu’il faut accéder directement à ses éléments et attributs.

<a name="entry-csharp-using-system-xml-linq-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml.Linq;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.Linq.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-linq-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

<a name="entry-csharp-using-system-xml-linq-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

<a name="entry-csharp-using-system-xml-linq-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-resolvers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers)

<a name="entry-csharp-using-system-xml-resolvers-using-systemxmlresolvers"></a>
## `using System.Xml.Resolvers;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-resolvers-rôle"></a>
### Rôle

Résout les entités XML à partir de données préchargées pour un traitement explicitement hors ligne.

Type représentatif `XmlPreloadedResolver`.

<a name="entry-csharp-using-system-xml-resolvers-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `XmlPreloadedResolver` pour résoudre des ressources XML connues depuis des copies préchargées, y compris hors ligne.

<a name="entry-csharp-using-system-xml-resolvers-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml.Resolvers;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-resolvers-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

<a name="entry-csharp-using-system-xml-resolvers-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

<a name="entry-csharp-using-system-xml-resolvers-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema)

<a name="entry-csharp-using-system-xml-schema-using-systemxmlschema"></a>
## `using System.Xml.Schema;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-schema-rôle"></a>
### Rôle

Charge les schémas XSD et valide la structure des documents XML.

Type représentatif `XmlSchemaSet`.

<a name="entry-csharp-using-system-xml-schema-quand-lutiliser"></a>
### Quand l’utiliser

Regroupez les fichiers XSD dans un `XmlSchemaSet` pour valider la structure XML d’un import selon les schémas préparés.

<a name="entry-csharp-using-system-xml-schema-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml.Schema;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-schema-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

<a name="entry-csharp-using-system-xml-schema-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

<a name="entry-csharp-using-system-xml-schema-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization)

<a name="entry-csharp-using-system-xml-serialization-using-systemxmlserialization"></a>
## `using System.Xml.Serialization;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-serialization-rôle"></a>
### Rôle

Associe les contrats de données publics .NET aux éléments et attributs XML.

Type représentatif `XmlSerializer`.

<a name="entry-csharp-using-system-xml-serialization-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `XmlSerializer` si le client attend un XML formé à partir de membres publics ou d’une valeur typée simple.

<a name="entry-csharp-using-system-xml-serialization-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml.Serialization;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

<a name="entry-csharp-using-system-xml-serialization-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

<a name="entry-csharp-using-system-xml-serialization-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-xml-serialization-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xpath"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath)

<a name="entry-csharp-using-system-xml-xpath-using-systemxmlxpath"></a>
## `using System.Xml.XPath;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xpath-rôle"></a>
### Rôle

Évalue des expressions de chemin sur du XML et fournit des navigateurs.

Type représentatif `XPathDocument`.

<a name="entry-csharp-using-system-xml-xpath-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `XPathDocument` et `CreateNavigator` pour appliquer la même requête XPath à des documents de structure similaire.

<a name="entry-csharp-using-system-xml-xpath-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml.XPath;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

<a name="entry-csharp-using-system-xml-xpath-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

<a name="entry-csharp-using-system-xml-xpath-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

<a name="entry-csharp-using-system-xml-xpath-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl-runtime"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime)

<a name="entry-csharp-using-system-xml-xsl-runtime-using-systemxmlxslruntime"></a>
## `using System.Xml.Xsl.Runtime;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-runtime-rôle"></a>
### Rôle

Contient l’infrastructure d’exécution du code généré à partir des feuilles de style.

Type représentatif `XmlQueryRuntime`.

<a name="entry-csharp-using-system-xml-xsl-runtime-quand-lutiliser"></a>
### Quand l’utiliser

Examinez `XmlQueryRuntime` pour diagnostiquer le fonctionnement interne du XSLT compilé et utilisez normalement `XslCompiledTransform` pour les transformations.

<a name="entry-csharp-using-system-xml-xsl-runtime-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml.Xsl.Runtime;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.dll`

<a name="entry-csharp-using-system-xml-xsl-runtime-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl)

<a name="entry-csharp-using-system-xml-xsl-using-systemxmlxsl"></a>
## `using System.Xml.Xsl;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-rôle"></a>
### Rôle

Configure les arguments XSLT et exécute les transformations des feuilles de style.

Type représentatif `XsltArgumentList`.

<a name="entry-csharp-using-system-xml-xsl-quand-lutiliser"></a>
### Quand l’utiliser

Paramétrez une transformation XSLT réutilisable avec `XsltArgumentList`, par exemple pour une limite d’éléments par rapport.

<a name="entry-csharp-using-system-xml-xsl-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml.Xsl;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-xsl-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

<a name="entry-csharp-using-system-xml-xsl-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

<a name="entry-csharp-using-system-xml-xsl-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml)

<a name="entry-csharp-using-system-xml-using-systemxml"></a>
## `using System.Xml;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-rôle"></a>
### Rôle

Lit et écrit du XML à l’aide de lecteurs et de rédacteurs en flux et du DOM.

Type représentatif `XmlReader`.

<a name="entry-csharp-using-system-xml-quand-lutiliser"></a>
### Quand l’utiliser

Utilisez `XmlReader` pour parcourir le XML en flux et extraire des éléments sans charger l’arbre entier.

<a name="entry-csharp-using-system-xml-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using System.Xml;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

<a name="entry-csharp-using-system-xml-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

<a name="entry-csharp-using-system-xml-rubriques-associées"></a>
### Rubriques associées

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[Espaces de noms C#](FR-CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-rôle"></a>
### Rôle

Encapsule la compression zlib pour le code d’intégration native du moteur.

Type représentatif `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-quand-lutiliser"></a>
### Quand l’utiliser

Examinez l’assembly qui définit `ZLIBStream` pour diagnostiquer quelle couche de compression native le client charge.

<a name="entry-csharp-using-zlibnative-disponibilité-dans-le-moteur"></a>
### Disponibilité dans le moteur

- Directive explicite `using ZLibNative;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-exemple-court--cs"></a>
### Exemple court · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-exemple-pratique--cs"></a>
### Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-rubriques-associées"></a>
### Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)


