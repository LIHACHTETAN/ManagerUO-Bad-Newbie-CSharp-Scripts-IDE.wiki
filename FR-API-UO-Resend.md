[Українська](API-UO-Resend) · [Русский](RU-API-UO-Resend) · [English](EN-API-UO-Resend) · [Deutsch](DE-API-UO-Resend) · [Français](FR-API-UO-Resend) · [Italiano](IT-API-UO-Resend) · [Español](ES-API-UO-Resend) · [繁體中文](ZH-TW-API-UO-Resend) · [日本語](JA-API-UO-Resend) · [한국어](KO-API-UO-Resend)

# UO.Resend

Hide masque localement un objet chargé sans utiliser Hiding. Resend/Resync annule ce masquage et restaure l’état d’affichage précédent, même après plusieurs Hide. Les données et le drapeau serveur Hidden restent inchangés.


[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Resend();
```

Envoie une demande pour resynchroniser le monde.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Resync envoie NetClient.Socket.Send_Resync sur le fil de discussion du jeu. Il s'agit d'une demande de mise à jour, pas d'une reconnexion ou d'un accusé de réception de données.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<!-- CLIENT-SERVER-RESEND -->
## Commande serveur dans le chat

Dans le chat de jeu normal, saisissez `resend` avec le préfixe de votre serveur. Par exemple, saisissez `'resend` si votre serveur utilise une apostrophe. Le client reconnaît un ou plusieurs signes de ponctuation ou symboles placés immédiatement devant `resend`, quelle que soit la casse. Une fois le message envoyé, le client autonome ou SessionHost restaure l’affichage des objets chargés et masqués localement avec `Hide`. L’affichage est rétabli immédiatement, sans attendre de confirmation du serveur. Le serveur garde le contrôle de la visibilité des objets qu’il masque lui-même.

Pour le masquage local, voir [UO.Hide](FR-API-UO-Hide).

**Implémentation** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:369` · `Project_Full/src/ClassicUO.Client/Game/Sessions/DetachedSessionGameView.cs:755` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:41` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:80`

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Envoie une demande pour resynchroniser le monde.

```csharp
UO.Resend();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Resync envoie NetClient.Socket.Send_Resync sur le fil de discussion du jeu. Il s'agit d'une demande de mise à jour, pas d'une reconnexion ou d'un accusé de réception de données.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

### `UO.Resend()` — `UO.Resend()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](FR-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
