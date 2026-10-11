[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

Renvoie un entier aléatoire. La nouvelle forme UO.Random(min, max) sélectionne le nombre FROM min TO max inclus. La forme précédente UO.Random(max) est conservée : elle sélectionne de 0 à max−1. Le résultat peut être stocké dans une variable et utilisé comme délai, coordonnée, index ou condition.

## Paramètres

- `min` — Le premier argument de la forme à deux arguments SEULEMENT est la limite inférieure incluse, un entier de −2147483648 à 2147483647. Peut être négatif, nul ou positif. Ne devrait pas dépasser le maximum. Dans la forme à un argument, il n'y a pas de minimum et le nombre transmis signifie maximum.
- `max` — Sous forme de deux arguments, le deuxième argument, y compris la limite supérieure int de −2147483648 à 2147483647. Dans l'ancienne forme à un argument, un seul argument, EXCLU limite supérieure, un entier de 0 à 2147483647 ; Random(0) renvoie 0. Un maximum négatif sous forme d’un seul argument n’est pas autorisé.

## Valeur de retour

int est un entier pseudo-aléatoire. Avec deux arguments min ≤ résultat ≤ max ; les deux frontières peuvent tomber. Avec un argument positif 0 ≤ résultat < max. La répétition d'un numéro tiré précédemment est acceptable : l'équipe ne sélectionne pas de numéros sans répétitions.

## Comportement

- Exactement deux formulaires sont pris en charge : UO.Random(max) et UO.Random(min, max). Un appel sans arguments n'est pas enregistré. Pour une plage « de et vers », utilisez deux arguments.
- Random(5, 5) renvoie toujours 5. Random(10, 1) signale une erreur de plage : les limites ne sont pas échangées silencieusement. Random(-10, -1) est correct car −10 est inférieur à −1.
- Les deux frontières sont des entiers int ; pour les fractions décimales, vous pouvez sélectionner des unités entières de l'échelle souhaitée, puis les diviser. Par exemple, Random(0, 100) / 100.0 donne des valeurs discrètes de 0 à 1 par incréments de 0,01.
- La gamme complète de Random(-2147483648, 2147483647) est acceptable. L'implémentation n'ajoute pas 1 à max int et ne déborde donc pas à la limite supérieure. Pour les plages larges, la suppression des valeurs supplémentaires est utilisée afin que le reste de la division ne biaise pas la sélection.
- L'appel calcule le numéro localement, n'envoie pas de paquets et ne se met pas en pause. Pour une pause aléatoire, transmettez le résultat à UO.Wait. Votre script doit maintenir la latence minimale requise par le serveur.
- Stockez le résultat dans var si vous avez besoin du même nombre plusieurs fois. Deux appels distincts à Random peuvent renvoyer des valeurs différentes. La commande ne vérifie pas si la case sélectionnée est valable pour le déplacement ou le transfert : ceci est vérifié par la commande de jeu correspondante.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Nombre aléatoire de 1 à 6 - script direct

**Paramètres et déroulement de l’exécution :**

- min devient inférieur = 1, max devient supérieur = 6. Il y a exactement six valeurs possibles : 1, 2, 3, 4, 5 et 6.
- roll stocke un numéro reçu. Print affiche exactement ceci ; Convert.ToString convertit int en chaîne. L'exécuter à nouveau peut donner le même numéro.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2. Pause aléatoire entre 350 et 700 millisecondes - fonction script

**Paramètres et déroulement de l’exécution :**

- min=350 et max=700 définissent les limites de délai activées. Le résultat, tel que 350, 512 ou 700, est écrit dans un délai.
- UO.Wait reçoit un argument de retard en millisecondes. La pause se produit à UO.Wait ; Random calcule uniquement le nombre.
- Choisissez la limite inférieure en fonction des actions et des exigences de votre serveur. Le délai aléatoire ne remplace pas l'attente que le serveur réponde si l'action suivante nécessite cette réponse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3. Sélectionnez l'une des trois actions comme condition - classe de scénario

**Paramètres et déroulement de l’exécution :**

- min=1, max=3 : le choix est 1, 2 ou 3. Chaque branche correspond à l'un des numéros valides.
- L'appel à Random est exécuté une fois avant le if. Si vous le rappelez dans chaque condition, ce seront des élections différentes.
- Remplacez Print par les actions souhaitées dans votre script, en conservant les vérifications de condition, de plage et de réponse du serveur pour ces actions.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Sélectionnez un emplacement pour MassMove à l'intérieur du sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- Premier Random : min=50, max=90, résultat x. Deuxièmement : min=60, max=100, résultat y. Il s'agit de deux coordonnées indépendantes à l'intérieur du conteneur, et non de coordonnées d'écran ou de coordonnées de carte.
- Dans MassMove delay=350 ms, quantité=10 éléments entiers, type=0 est déterminé par le premier transfert manuel, destination=backpack, x/y sont extraits des variables, z=0.
- Après la commande, faites glisser l'échantillon avec la souris depuis le conteneur d'origine. Toute cette inclusion de MassMove utilise une position sélectionnée. La randomisation de la position de chaque élément individuel nécessite une boucle avec MoveItem séparé plutôt qu'un seul appel à MassMove.
- Sélectionnez la plage X/Y dans la zone disponible de votre sac à dos. Le serveur peut modifier l'emplacement des éléments.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5. Décalage négatif par rapport à la coordonnée d'origine - fonction script

**Paramètres et déroulement de l’exécution :**

- Dans les deux appels min=−2 et max=2 : −2, −1, 0, 1, 2 sont possibles. GetX/GetY lit les coordonnées du personnage sans arguments.
- x/y est juste une cellule calculée dans un carré autour du caractère. Cet exemple ne démarre pas le mouvement ni ne lance d'objets.
- Une cellule aléatoire peut être infranchissable ou au-delà du bord de la carte. Avant l'action du jeu, utilisez les vérifications appropriées des coordonnées et de l'itinéraire.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6. Compatibilité maintenue avec Random(max) - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Dans Random(count) il n'y a que max=10 : pas de limite supérieure, 0..9 possible. Le numéro 10 n'apparaît pas.
- Dans Random(0, count−1) min=0 et max=9 inclus : la plage valide est la même, mais l'appel fait un nouveau choix indépendant.
- le nombre doit être positif pour la sélection de l'index. Le cas spécial compatible Random(0)=0 ne signifie pas que la collection vide a un élément à l'index 0.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7. Limites égales et plage complète int - script direct

**Paramètres et déroulement de l’exécution :**

- min=7 et max=7 donnent un seul résultat 7.
- min=−100 et max=−50 ne donnent que des nombres négatifs, incluant les deux limites.
- Le dernier appel couvre l'intégralité du bit 32 signé int. Son résultat peut être positif, négatif ou nul.
- Les frontières passent du plus petit au plus grand. L'appel erroné à Random(10, 1) s'arrête avec le message min ne doit pas dépasser max ; il n'est pas nécessaire de l'utiliser pour une plage inversée.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```
