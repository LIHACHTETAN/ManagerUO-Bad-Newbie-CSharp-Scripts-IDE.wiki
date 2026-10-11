[Українська](API-UO-UOSay) · [Русский](RU-API-UO-UOSay) · [English](EN-API-UO-UOSay) · [Deutsch](DE-API-UO-UOSay) · [Français](FR-API-UO-UOSay) · [Italiano](IT-API-UO-UOSay) · [Español](ES-API-UO-UOSay) · [繁體中文](ZH-TW-API-UO-UOSay) · [日本語](JA-API-UO-UOSay) · [한국어](KO-API-UO-UOSay)

# UO.UOSay

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.UOSay(object? arg0);
```

Envoie le discours normal du personnage au serveur : par exemple, une adresse à un banquier ou une commande à un animal de compagnie.

## Paramètres

## Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

## Comportement

- Pour la version de protocole 2.0.0 et versions ultérieures, le client envoie la parole Unicode ; pour le plus âgé - discours ASCII. Le nom SayU ne force pas l'ancien protocole à Unicode. Sans couleur explicite, SpeechHue du profil est pris ; 0xFFFF dans UO.UOSayColor sélectionne également cette couleur. Le texte est envoyé au serveur, mais le script ne l'exécute pas sous forme de code.
- [UO.Print](FR-API-UO-Print) · [UO.CharPrint](FR-API-UO-CharPrint) · [UO.Say](FR-API-UO-Say) · [UO.ConColor](FR-API-UO-ConColor)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Contacter un banquier - script direct

**Paramètres et déroulement de l’exécution :**

- Connected est vérifié avant expédition. la banque est une ligne de discours, pas le nom API. Pour ouvrir une banque, vous avez généralement besoin d'un NPC approprié à proximité ; si le serveur utilise une expression différente, remplacez-la.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Commande à un animal sélectionné par son nom - fonction de script

**Paramètres et déroulement de l’exécution :**

- petName est le nom de votre animal, ici Shadow. Cela constitue une ligne. Shadow follow me. Il s'agit d'un ordre pour que votre animal vous suive, plutôt que UO.Follow, qui déplace votre personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Demander à la banque uniquement en cas de surcharge - classe de script

**Paramètres et déroulement de l’exécution :**

- RequestBankIfHeavy vérifie la connexion et le poids maximum positif fiable. Ce n'est qu'en cas de surcharge qu'il envoie une banque et renvoie 1 en signe d'une requête envoyée. 0—demande non envoyée. Ce résultat appartient à l'assistant et non à la commande vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
