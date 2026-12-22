[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 par l’exemple

[Guide pratique](FR-CSharp-Language-Manual) · [Guide pratique](FR-CSharp-Practical-Guide) · [API du jeu](FR-Runtime-API-Alphabetical-Index)

Ces exemples ciblent C# 14 et .NET 10. Enregistrez chaque bloc dans un fichier `.cs` distinct. Dans un projet SDK, définissez `LangVersion` pour conserver une version de langage précise après une mise à jour du SDK. Le compilateur Roslyn fourni avec le moteur détermine la syntaxe disponible.

- [Membres d’extension](FR-CSharp-14-Examples#extension-members)
- [Affectation conditionnelle avec ?.](FR-CSharp-14-Examples#conditional-assignment)
- [nameof avec un type générique ouvert](FR-CSharp-14-Examples#nameof-generics)
- [Inférence de type avec ReadOnlySpan](FR-CSharp-14-Examples#span-inference)
- [Modificateurs de paramètres de lambda](FR-CSharp-14-Examples#lambda-parameters)
- [Propriétés avec field](FR-CSharp-14-Examples#field-backed-properties)
- [Constructeurs et événements partiels](FR-CSharp-14-Examples#partial-members)
- [Affectation composée personnalisée](FR-CSharp-14-Examples#compound-operators)
- [Applications SDK basées sur un fichier](FR-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## Membres d’extension

Un bloc `extension` ajoute une propriété calculée ou des méthodes à un type existant. L’exemple attend un tableau non vide. Pour modifier l’état du type, utilisez son API. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### Exemple court

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(3.Twice);

public static class NumberExtensions
{
    extension(int value)
    {
        public int Twice => value * 2;
    }
}
```

Sortie

```text
6
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;

Console.WriteLine(new[] { 4, 8, 12 }.Middle);

public static class Measurements
{
    extension(int[] values)
    {
        public int Middle => values[values.Length / 2];
    }
}
```

Sortie

```text
8
```

<a id="conditional-assignment"></a>

## Affectation conditionnelle avec ?.

Utilisez cette affectation avec un récepteur facultatif. Si le récepteur vaut `null`, le membre droit est ignoré. Utilisez une vérification explicite si son absence doit déclencher une action ou un message. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### Exemple court

```csharp
// PROJECT-EXAMPLE
Counter? counter = null;
counter?.Value = 9;
System.Console.WriteLine(counter?.Value ?? 0);

sealed class Counter
{
    public int Value { get; set; }
}
```

Sortie

```text
0
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;

Counter? absent = null;
var present = new Counter();
int reads = 0;

absent?.Count = ++reads;
present?.Count += ++reads;
Console.WriteLine($"{reads}, {present?.Count}");

sealed class Counter
{
    public int Count { get; set; }
}
```

Sortie

```text
1, 1
```

<a id="nameof-generics"></a>

## nameof avec un type générique ouvert

Utilisez `nameof` pour des libellés qui doivent suivre les renommages. Pour un type ouvert à deux paramètres, les deux arguments restent vides dans `<,>`. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### Exemple court

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

Sortie

```text
List
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

Sortie

```text
Dictionary
```

<a id="span-inference"></a>

## Inférence de type avec ReadOnlySpan

Une méthode générique acceptant `ReadOnlySpan<T>` reçoit un tableau sans copie. Ici le compilateur infère `T` depuis `int[]`. Passez des données non vides, car la méthode lit le premier élément. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### Exemple court

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

Sortie

```text
1
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

Sortie

```text
3
```

<a id="lambda-parameters"></a>

## Modificateurs de paramètres de lambda

Le délégué définit les types des paramètres. `out` indique toujours que la lambda renseigne une valeur. Déclarez le type du délégué lorsqu’il ne peut pas être déduit du contexte. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### Exemple court

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

Sortie

```text
5
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;

Measure readWidth = (text, out width) =>
{
    width = text.Length;
    return width > 0;
};
if (readWidth("oak", out int width))
    Console.WriteLine(width);

delegate bool Measure(string text, out int width);
```

Sortie

```text
3
```

<a id="field-backed-properties"></a>

## Propriétés avec field

Utilisez `field` pour une validation ou une normalisation simple lors de l’écriture. Le compilateur crée le champ de stockage. Un champ explicite facilite la lecture de règles qui combinent plusieurs valeurs. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### Exemple court

```csharp
// PROJECT-EXAMPLE
var counter = new Counter { Count = -2 };
System.Console.WriteLine(counter.Count);

sealed class Counter
{
    public int Count
    {
        get;
        set => field = System.Math.Max(0, value);
    }
}
```

Sortie

```text
0
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;

var download = new Download { Progress = 140 };
Console.WriteLine(download.Progress);

sealed class Download
{
    public int Progress
    {
        get;
        set => field = Math.Clamp(value, 0, 100);
    }
}
```

Sortie

```text
100
```

<a id="partial-members"></a>

## Constructeurs et événements partiels

Séparez la déclaration et l’implémentation dans un type réparti entre plusieurs fichiers, par exemple avec un générateur. L’implémentation de l’événement déclare `add` et `remove`. Les membres ordinaires sont souvent plus simples pour un petit type. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### Exemple court

```csharp
// PROJECT-EXAMPLE
_ = new Signal();

sealed partial class Signal
{
    public partial Signal();
}

sealed partial class Signal
{
    public partial Signal() => System.Console.WriteLine(1);
}
```

Sortie

```text
1
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;

var meter = new Meter(7);
meter.Changed += () => Console.WriteLine(meter.Step);
meter.Raise();

sealed partial class Meter
{
    public partial Meter(int step);
    public partial event Action Changed;
    public int Step { get; }
}

sealed partial class Meter
{
    private Action? listeners;

    public partial Meter(int step) => Step = step;

    public partial event Action Changed
    {
        add => listeners += value;
        remove => listeners -= value;
    }

    public void Raise() => listeners?.Invoke();
}
```

Sortie

```text
7
```

<a id="compound-operators"></a>

## Affectation composée personnalisée

Un opérateur d’instance `+=` convient à un accumulateur destiné à changer d’état. Préférez une méthode nommée si l’effet peut surprendre. Gardez les opérateurs prévisibles pour l’appelant. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### Exemple court

```csharp
// PROJECT-EXAMPLE
var sum = new Total();
sum += 2;
System.Console.WriteLine(sum.Value);

sealed class Total
{
    public int Value { get; private set; }
    public void operator +=(int number) => Value += number;
}
```

Sortie

```text
2
```

### Exemple détaillé

```csharp
// PROJECT-EXAMPLE
using System;

var total = new WorkingTotal();
total += 8;
Console.WriteLine(total.Value);

sealed class WorkingTotal
{
    public int Value { get; private set; }
    public void operator +=(int value) => Value += value;
}
```

Sortie

```text
8
```

<a id="file-based"></a>

## Applications SDK basées sur un fichier

Utilisez ce format pour un petit utilitaire en console. Enregistrez le bloc dans `Example.cs` puis lancez `dotnet run --file Example.cs -- 12`. `#:property` configure la compilation SDK. Le moteur exécute les scripts de jeu via le flux `.csx` distinct. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### Exemple court

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

Sortie

```text
4
```

### Exemple détaillé

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

Sortie

```text
Cells: 12
```
