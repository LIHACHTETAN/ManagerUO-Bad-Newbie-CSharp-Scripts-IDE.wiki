[Українська](API-UO-GumpAutoRadiobutton) · [Русский](RU-API-UO-GumpAutoRadiobutton) · [English](EN-API-UO-GumpAutoRadiobutton) · [Deutsch](DE-API-UO-GumpAutoRadiobutton) · [Français](FR-API-UO-GumpAutoRadiobutton) · [Italiano](IT-API-UO-GumpAutoRadiobutton) · [Español](ES-API-UO-GumpAutoRadiobutton) · [繁體中文](ZH-TW-API-UO-GumpAutoRadiobutton) · [日本語](JA-API-UO-GumpAutoRadiobutton) · [한국어](KO-API-UO-GumpAutoRadiobutton)

# UO.GumpAutoRadiobutton

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.GumpAutoRadiobutton(object? arg0, object? arg1);
```

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.

## Paramètres

- `RadiobuttonID` - int - exact ID de l'élément du type correspondant. Ce n'est pas un index, ni un GumpID, ni une fenêtre serial ; 0 est l'habituel ID, sans substitution du premier élément.
- `Value` - int - 1 activer, 0 désactiver. Les valeurs numériques non nulles incluent également : 0/1 sont recommandés. La sélection d'un bouton radio désélectionne les boutons radio voisins de son groupe.

## Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

## Comportement

- Vérifie d’abord les fenêtres existantes dans l’ordre actuel de l’interface, puis les dispositions de serveur nouvelles ou mises à jour. Se déclenche une fois lors de la première correspondance de type et ID. Pour une fenêtre spécifique, utilisez NumGump* avec un index.
- Tous les champs en attente sont appliqués avant les réponses automatiques des boutons. Répétez le même type et ID dans un script remplace une valeur qui n'a pas encore été exécutée. Limite — 1024 champs client en attente ; le dépassement provoque une erreur de script.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Remplissage immédiat - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier paramètre 33 est un exemple ID de l'élément souhaité ; remplacez-le par le vrai ID de InfoGump. La seconde est la valeur à définir. S'il n'y a aucun élément, l'action reste en attente.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

### 2. Remplir avant d'ouvrir - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 33 est ID de l'élément, 100 est un exemple de ButtonID de confirmation, 0x40001234 est serial de l'objet qui ouvre le formulaire. Remplacez les trois valeurs par les vôtres. Le champ sera rempli avant la réponse, même si la fenêtre arrive plus tard.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Remplacement d'une valeur en attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels utilisent ID 33. Si l'élément n'est pas encore apparu, la dernière valeur s'applique. Si la fenêtre est déjà ouverte, les deux modifications sont effectuées immédiatement dans l'ordre.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```
