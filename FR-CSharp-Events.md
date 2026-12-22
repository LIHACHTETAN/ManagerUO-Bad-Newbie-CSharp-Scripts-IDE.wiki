[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# Événements et gestionnaires

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`event` permet aux gestionnaires d'être signés via `+=` et supprimés via `-=`. L'événement est déclenché par le type qui l'a déclaré. Un gestionnaire externe détient l'abonné, l'abonnement doit donc être résilié lorsqu'il n'est plus nécessaire.


[Événements du client de jeu](FR-CSharp-Events#uo-client-events)






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var source = new Source();
source.Changed += () => System.Console.WriteLine("Changed");
source.Raise();
class Source { public event System.Action? Changed; public void Raise() => Changed?.Invoke(); }
```

Résultat:

```text
Changed
```

<!-- SIMPLE-CSharp-END -->

```csharp
sealed class Progress
{
    public event Action<int>? Changed;
    public void Report(int value) => Changed?.Invoke(value);
}

var progress = new Progress();
Action<int> handler = value => UO.Print($"Progress={value}");
progress.Changed += handler;
progress.Report(1);
progress.Changed -= handler;
```

```csharp
sealed class Signal
{
    public event EventHandler? Ready;
    public void Raise() => Ready?.Invoke(this, EventArgs.Empty);
}

var signal = new Signal();
signal.Ready += (_, _) => UO.Print("Ready");
signal.Raise();
```

Ces exemples décrivent des événements de leurs propres classes C#. Les événements du jeu sont fournis séparément par l'hôte API ; leurs noms, arguments et cycles de vie doivent correspondre à la documentation spécifique de l'événement.

Documentation officielle : [Événements et gestionnaires - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).

<a name="uo-client-events"></a>
## Événements du client de jeu

Abonnez-vous avec `SubscribeEvent`. Le gestionnaire reçoit un tableau d’arguments dans l’ordre indiqué.

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. Nouvelle entrée du journal. serial contient les 32 bits de l’identifiant du locuteur et hue indique la couleur du texte.

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. Les points de vie du personnage actuel ont changé.

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. Le mana du personnage actuel a changé.

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. L’endurance du personnage actuel a changé.

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. Le personnage est entré dans le monde ou en est sorti. 1 signifie en jeu, 0 hors jeu.

L’abonnement reçoit les nouveaux événements. L’état initial et les anciennes entrées ne sont pas rejoués. Un changement de personnage établit une nouvelle référence. `using` libère l’abonnement à la fin du bloc.

### Exemple pour les points de vie

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
