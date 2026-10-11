[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Spécifie un serveur dans la liste des fragments et un caractère pour une connexion ultérieure. Utile lorsque le script doit être reconnecté par un certain personnage du même compte.

## Paramètres

- `ShardName` — Nom d'affichage facultatif du serveur dans la liste de connexion, pas IP ou port. Une valeur vide ou manquante est prise par le ShardName actuel. Les espaces autour des bords sont supprimés.
- `CharName` - Nom facultatif d'un personnage de compte existant. Une valeur vide ou manquante prend le nom self si elle est connue. Il s'agit du nom, pas du numéro d'emplacement ou de serial ; un nom non vide est prioritaire sur un emplacement de profil.
- `UseAtEveryConnect` - Indicateur facultatif : false/0 par défaut - sélection unique ; true/1 ou autre entier non nul : enregistrez la sélection pour les connexions futures dans cette session.

## Valeur de retour

void - aucune valeur. Il s'agit de configurer l'entrée suivante, sans confirmer la connexion ou l'existence du personnage.

## Comportement

- Dans le gestionnaire, les noms occasionnels sont enregistrés lors des tentatives de réseau infructueuses et ne sont consommés qu'après l'entrée dans le monde. La prochaine connexion revient aux paramètres du profil. Un choix persistant dure jusqu'à la fin d'un nouveau paramètre ou jusqu'à la fin du propriétaire de la session ; Le fichier de profil du gestionnaire n'est pas écrasé. Le nouveau paramètre lors de la connexion s'applique à la prochaine connexion et n'est pas perdu une fois la connexion en cours terminée.
- Dans un client graphique distinct, le serveur est enregistré sous LastServerName, le personnage est enregistré sous LastCharacterManager. Après une connexion réussie, le personnage devient également le dernier utilisé : la disponibilité ne signifie pas un retour automatique au caractère précédent. Le remplacement permanent vit dans le processus actuel.
- La commande elle-même n'active pas la reconnexion automatique et ne rompt pas la connexion. Pour ce faire, SetARStatus, Connect et Disconnect sont utilisés séparément. Les noms doivent être présents dans les listes de serveurs ; la comparaison n'est pas sensible à la casse. Si la saisie automatique des caractères est désactivée dans le gestionnaire, la sélection manuelle demeure. Le nom self peut ne pas être connu hors ligne : spécifiez explicitement les noms. La commande ne modifie pas le compte, le mot de passe, IP, le port et le cryptage ; les valeurs vides sans nom actuel disponible n'effacent pas la sélection précédemment définie.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. SetARExtParams - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier exemple ne fonctionne qu'en ligne. Les deux lignes vides prennent les noms actuels ; true les enregistre pour les connexions répétées, SetARStatus(true) active la politique de reconnexion automatique. Il n'y a pas de reconnexion immédiate.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Le deuxième exemple sélectionne Exemple de caractère uniquement si ce nom est dans le vrai GetCharsListForShard. Le tableau est indexé avec 0 ; ToLowerInvariant compare les noms sans tenir compte de la casse. false signifie une entrée réussie, après la configuration, la reconnexion automatique est activée et Disconnect est appelé. Remplacez le nom par le vôtre. S'il n'y a pas de nom, la connexion est conservée. La pause automatique peut retarder le retour jusqu'à ce que la connexion soit rétablie.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Le troisième exemple est lancé à partir d’un script hors ligne en cours d’exécution. L'exemple de fragment et l'exemple de caractère sont explicitement spécifiés ; remplacez-les par de vrais noms. true préserve la sélection, false dans SetARStatus désactive les tentatives automatiques, Connect demande une entrée. Vous avez besoin des détails du compte enregistrés. Connect n'attend pas que le monde soit prêt ; Un script automatiquement mis en pause n'atteindra pas ces lignes sans reprendre.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
