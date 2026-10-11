[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# Événements et gestionnaires

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`event` permet aux gestionnaires d'être signés via `+=` et supprimés via `-=`. L'événement est déclenché par le type qui l'a déclaré. Un gestionnaire externe détient l'abonné, l'abonnement doit donc être résilié lorsqu'il n'est plus nécessaire.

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
