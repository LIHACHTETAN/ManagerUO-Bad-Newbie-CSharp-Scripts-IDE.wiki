[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.UseSkill(object? arg0);
```

Demande au serveur d'utiliser la compétence par son nom. Exactement un paramètre : skillName. UO.UseSkill("Hiding") essaie de cacher son propre personnage. Si la compétence a besoin d'une cible, sélectionnez-la avec le viseur du jeu ou à l'avance avec une commande séparée WaitTargetObject.

## Paramètres

- `skillName` - Chaîne obligatoire - le nom anglais exact de la compétence, tel que "Masquage", "Anatomie" ou "Méditation". Le cas n’est pas important ; les espaces et les traits de soulignement ne sont pas automatiquement corrigés. Le numéro de compétence, serial, self, la distance, la notoriété, maxZ et l'attente ne sont pas transférés ici. [Tous les noms](FR-Skill-Catalog).

## Valeur de retour

int : 1/true—le client a accepté la demande ; 0/false - nom inconnu ou échec local. Il ne s’agit pas d’une réussite de compétence, d’une croissance de compétence ou d’un signe de furtivité. Pour la furtivité, lisez Hidden(). Vous pouvez écrire if UO.UseSkill("Hiding") { ... } ou comparer avec 1/true. Un argument manquant ou supplémentaire est une erreur d'appel.

## Comportement

- Forme unique : UO.UseSkill(skillName). Il n'y a pas de deuxième paramètre ou de paramètres ultérieurs. La recherche, la cible et l'attente sont effectuées par d'autres commandes.
- La dissimulation et la méditation ne nécessitent pas la sélection d’un autre objet. Ne leur préparez pas WaitTargetObject : la rafale restante peut répondre à la vue du prochain étranger.
- L'anatomie utilise une lunette. Appelez UseSkill("Anatomy") et sélectionnez le personnage avec la souris. Pour répondre automatiquement, exécutez d'abord WaitTargetObject, puis UseSkill : de cette façon vous ne manquerez pas la réponse rapide du serveur.
- UseSkill ne crée ni n'efface la file d'attente cible. Si vous avez préparé une réponse, effacez-la CancelWaitTarget en cas d'échec/d'expiration. N'exécutez pas d'autres scénarios d'observation en même temps.
- L'empoisonnement, la provocation et d'autres compétences en plusieurs étapes nécessitent un traitement séparé de cibles/outils supplémentaires. Un objet présélectionné ne complète aucune compétence.
- Le nom dans le dictionnaire ne garantit pas une utilisation sans outil. L'exploitation minière nécessite un outil ; les sorts sont lancés par Cast. Les règles et le succès sont déterminés par le serveur.
- Une demande acceptée met à jour TicksSkill. L'équipe ne s'attend pas à de la furtivité, à des effets, à une augmentation des compétences ou à une consommation de file d'attente.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Masquer via le masquage - script direct

**Paramètres et déroulement de l’exécution :**

- Se cacher est le seul argument. UO.Wait(1000) donne le temps de répondre ; Hidden lit le flag reçu. Renvoyer 1 depuis UseSkill ne signifie pas que vous vous êtes échappé.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Anatomie avec une cible préparée séparément - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'anatomie est le seul paramètre UseSkill ; mobile fait référence à WaitTargetObject. ASC convertit la chaîne hexadécimale GetSerial en un nombre pour la vérification de la plage. 1500 — millisecondes à attendre dans l'exemple. Efface enfin la file d'attente restante ; voir le résultat Anatomie dans le jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Méditation et observation du mana - Cours de script

**Paramètres et déroulement de l’exécution :**

- La méditation est invoquée sans but. avant de stocker le mana précédent, 2000 est la période d'observation. La croissance du mana peut avoir d’autres raisons ; Ce n’est pas une preuve de méditation ni une promesse d’un taux de récupération fixe.

## Compétences

[Compétences](FR-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
