[Українська](API-UO-BookSetText) · [Русский](RU-API-UO-BookSetText) · [English](EN-API-UO-BookSetText) · [Deutsch](DE-API-UO-BookSetText) · [Français](FR-API-UO-BookSetText) · [Italiano](IT-API-UO-BookSetText) · [Español](ES-API-UO-BookSetText) · [繁體中文](ZH-TW-API-UO-BookSetText) · [日本語](JA-API-UO-BookSetText) · [한국어](KO-API-UO-BookSetText)

# UO.BookSetText

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.BookSetText(object? arg0);
```

Écrit le texte de la première page d'un livre modifiable ouvert.

## Paramètres

- `Text` — Texte. Les lignes sont séparées par Chr(10); Chr(13) est supprimé. Jusqu'à 10 lignes par page et 53 caractères par ligne. Le caractère nul est interdit.

## Valeur de retour

void - aucune valeur. Il s'agit d'une demande d'écriture, pas de true/false ou d'une confirmation du serveur. Le serveur peut interdire l'édition.

## Comportement

- Tout d’abord, ouvrez le livre souhaité à l’aide d’une action de jeu. Les commandes utilisent le dernier livre ouvert : le livre ID n'est pas accepté. Si vous possédez plusieurs livres, assurez-vous de sélectionner le bon. Get lit les pages déjà chargées et ne demande pas lui-même la page manquante.
- Dans le gestionnaire, le contenu du livre est stocké dans la session et est disponible sans graphique. La fermeture de la fenêtre de jeu enregistre le livre et le brouillon, la réouverture les restaure. La fermeture d'un classeur lui-même le supprime des classeurs ouverts ; la rupture de la connexion réinitialise les livres du serveur.
- Les modifications ne sont disponibles que pour le livre que vous modifiez. Une page invalide ou un texte trop long est rejeté. BookSetText vérifie toutes les pages avant la première soumission : une page tardive erronée ne provoque pas d'écriture partielle.
- BookSetText : Chr(12) sépare explicitement les pages. Si Chr(12) n'est pas présent, toutes les lignes 10 forment une page. Les anciennes pages restantes ne sont pas effacées : pour les remplacer complètement, appelez d'abord BookClearText séparément. Le texte vide remplace uniquement la première page.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 2. Scénario de pratique - Fonction de scénario

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tous les exemples supposent que le livre requis est déjà ouvert, que les pages requises ont été reçues et que le livre est en cours d'édition pour l'enregistrement. Les numéros 1, 2 et 3 sont des numéros de page ; assurez-vous qu'ils existent. Les textes/noms sont à des fins de démonstration.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```
