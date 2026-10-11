[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# Premier script C#

1. Ouvrez C# Scripts IDE en édition complète ou dans la session gestionnaire sélectionnée.
2. Créez un fichier et enregistrez-le avec l'extension `.csx`.
3. Vérifiez le fichier via Valider, puis exécutez via Exécuter.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

Le code est exécuté de haut en bas. Il n'est pas nécessaire de créer la classe `Program` ou la méthode `Main`. Le nom `Main` dans la liste des gestionnaires indique le point de lancement du fichier.

`UO` fait référence au caractère de la session en cours. `WaitAsync` effectue une attente annulable ; `Args` contient des arguments de démarrage ; `Cancellation` – jeton d'arrêt.

La pause préserve l’état d’avancement. L'arrêt termine le script à un point d'exécution contrôlé. Fermer l'éditeur et arrêter le script sont des actions différentes.

[Exemples](FR-Examples-and-Recipes) · [AutoLoad](FR-AutoLoad-and-Macros)
