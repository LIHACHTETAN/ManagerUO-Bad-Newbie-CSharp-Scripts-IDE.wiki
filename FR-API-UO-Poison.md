[Українська](API-UO-Poison) · [Русский](RU-API-UO-Poison) · [English](EN-API-UO-Poison) · [Deutsch](DE-API-UO-Poison) · [Français](FR-API-UO-Poison) · [Italiano](IT-API-UO-Poison) · [Español](ES-API-UO-Poison) · [繁體中文](ZH-TW-API-UO-Poison) · [日本語](JA-API-UO-Poison) · [한국어](KO-API-UO-Poison)

# UO.Poison

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

Utilise la compétence Empoisonnement, si nécessaire, sur une cible donnée.

## Paramètres

- `target` - Facultatif serial/alias cible. Aucun argument - seulement UseSkill("Empoisonnement"). Avec argument - UseSkillAtTarget("Empoisonnement", cible).

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- La commande héritée enregistrée n'est pas un getter pour la résistance au poison ou le statut du poison. La branche invoque la compétence et la défausse 1/0.
- Dans un formulaire avec cible, UseSkillAtTarget vérifie un serial positif, prépare la cible avant de demander la compétence ; si la compétence n'est pas acceptée, annule la cible. L'empoisonnement de la cible par le serveur n'est pas garanti.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Utilise la compétence Empoisonnement, si nécessaire, sur une cible donnée.

```csharp
UO.Poison();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- La commande héritée enregistrée n'est pas un getter pour la résistance au poison ou le statut du poison. La branche invoque la compétence et la défausse 1/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans un formulaire avec cible, UseSkillAtTarget vérifie un serial positif, prépare la cible avant de demander la compétence ; si la compétence n'est pas acceptée, annule la cible. L'empoisonnement de la cible par le serveur n'est pas garanti.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
