[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Annule/définit la cible attendue ou envoie un paquet cible explicite.

## Paramètres

- `object` — Un argument : serial/alias est placé via WaitTargetObject. Sans arguments - CancelTarget.
- `targetKey` — Dans les formes 2/7 des arguments int de la requête cible ID, généralement UO.TargetID(). Il est transmis directement dans le package et ne nécessite aucune pression sur une touche.
- `target` — Formulaire 2 : serial/alias ou "lasttile". Forme 7 : objet serial ; "ground" laisse serial=0.
- `targetType` - Formulaire 7 uniquement : cible de type de protocole, généralement objet 0, tuile 1. Réductible à byte.
- `type` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.
- `x` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.
- `y` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.
- `z` - 7 forme uniquement : graphic et coordonnées mondiales pour la tuile/objet inconnu ; graphic/X/Y sont réduits à ushort, Z à sbyte. Pour un pont d'entité connu, les remplace par les champs d'entité réels.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Les formulaires sans argument suivent ExecuteLegacyManualAlias et contrôlent la file d'attente. Les formulaires 2/7 appellent Target directement et envoient Send_TargetObject, pas la file d'attente de la cible suivante.
- Sous la forme 2, « lasttile » prend le graphic/X/Y/Z de la tuile cible stockée ; son absence affiche un message. Un alias d'objet inconnu affiche également un message. La forme 7 avec targetType=0 tente de résoudre serial ; les autres types laissent serial=0.
- Bridge.Target ne vérifie pas le curseur/correspondance actif targetKey ; passer le courant ID. N'utilisez pas l'ancienne clé de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.
- Les formes explicites des arguments 2/7 envoient le paquet directement : le serial négatif devient 0, targetKey est réduit à uint ; cette branche n'efface pas le curseur/la file d'attente locale ni ne met à jour TicksTarget. TargetToObject/TargetToTile utilisent un chemin différent pour la visée active du client.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Annule/définit la cible attendue ou envoie un paquet cible explicite.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les formulaires sans argument suivent ExecuteLegacyManualAlias et contrôlent la file d'attente. Les formulaires 2/7 appellent Target directement et envoient Send_TargetObject, pas la file d'attente de la cible suivante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge.Target ne vérifie pas le curseur/correspondance actif targetKey ; passer le courant ID. N'utilisez pas l'ancienne clé de la demande précédente. L'appel n'attend pas d'être accepté par le serveur.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
