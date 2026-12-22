# Commandes UO 13

<a name="entry-api-uo-getphysicalresist"></a>

[Українська](UO-Commands-14#entry-api-uo-getphysicalresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getphysicalresist) · [English](EN-UO-Commands-11#entry-api-uo-getphysicalresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getphysicalresist) · [Français](FR-UO-Commands-13#entry-api-uo-getphysicalresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getphysicalresist) · [Español](ES-UO-Commands-12#entry-api-uo-getphysicalresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getphysicalresist) · [日本語](JA-UO-Commands-13#entry-api-uo-getphysicalresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getphysicalresist)

<a name="entry-api-uo-getphysicalresist-uogetphysicalresist"></a>
## UO.GetPhysicalResist

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getphysicalresist-signatures-c"></a>
### Signatures C

```csharp
int UO.GetPhysicalResist();
```

Lit le champ de résistance du personnage actuel : armure physique/résistance.

<a name="entry-api-uo-getphysicalresist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getphysicalresist-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getphysicalresist-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PhysicalResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- PhysicalResistance - champ armure/statut du serveur : le serveur classique peut transmettre l'indice d'armure, et les règles avec résistances peuvent transmettre une résistance physique. API ne convertit pas de l'un à l'autre et ne calcule pas le pourcentage de réduction des dégâts. Armor et les alias physiques lisent le même champ.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getphysicalresist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getphysicalresist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetPhysicalResist();
UO.Print("GetPhysicalResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getphysicalresist-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetPhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getphysicalresist-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPhysicalResist();
    await Delay(500);
    var after = UO.GetPhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getphysicalresist-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getphysicalresist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getphysicalresist-uogetphysicalresist--uogetphysicalresist"></a>
#### `UO.GetPhysicalResist()` — `UO.GetPhysicalResist()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPhysicalResist]`](FR-Runtime-Helpers-B#helper-be8376b48fd93853).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](FR-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getping"></a>

[Українська](UO-Commands-15#entry-api-uo-getping) · [Русский](RU-UO-Commands-15#entry-api-uo-getping) · [English](EN-UO-Commands-11#entry-api-uo-getping) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getping) · [Français](FR-UO-Commands-13#entry-api-uo-getping) · [Italiano](IT-UO-Commands-12#entry-api-uo-getping) · [Español](ES-UO-Commands-12#entry-api-uo-getping) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getping) · [日本語](JA-UO-Commands-13#entry-api-uo-getping) · [한국어](KO-UO-Commands-13#entry-api-uo-getping)

<a name="entry-api-uo-getping-uogetping"></a>
## UO.GetPing

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getping-signatures-c"></a>
### Signatures C

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Lit le délai de réponse du serveur de jeu. Sans argument, utilise la dernière dimension ; avec un délai d'attente demande une nouvelle réponse.

<a name="entry-api-uo-getping-paramètres"></a>
### Paramètres

- `timeout` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.

<a name="entry-api-uo-getping-valeur-de-retour"></a>
### Valeur de retour

int, millisecondes. Valeur >= 0 – mesure ; Les ms 0 sont également acceptables. -1 - pas de mesure : pour un formulaire argumenté, la demande n'a pas été complétée ou la réponse n'a pas été reçue à temps. Ce n'est PAS bool ; 0 ne peut pas être considéré comme un échec et -1 comme une réussite.

<a name="entry-api-uo-getping-comportement"></a>
### Comportement

- GetPing() n'envoie rien et lit immédiatement le dernier ServerPing. L'ancienne valeur en elle-même ne prouve pas que la connexion fonctionne désormais. Il s'agit de la dernière mesure d'écho du serveur, pas du ping de l'indicateur TCP lissé/sauvegardé et non du ping ICMP (hôte). GetPing(timeout) attend une nouvelle réponse puis lit la dernière mesure du serveur.
- L'attente retarde le script d'appel plutôt que de confirmer l'action du jeu. La commande ne se reconnecte pas et ne modifie pas les paramètres réseau. Le serveur peut ne pas répondre à l'écho : un échec en soi ne prouve pas que la connexion est rompue. Le timing dépend également de la programmation des flux ; N'appelez pas une vérification active sur chaque image. L'arrêt du script interrompt l'attente.
- [UO.GetPing](FR-UO-Commands-13#entry-api-uo-getping) · [UO.CheckLag](FR-UO-Commands-03#entry-api-uo-checklag) · [UO.IsOnline](FR-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-getping-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getping-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="entry-api-uo-getping-1-getping---1---script-direct"></a>
#### 1. GetPing - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Lire le cache sans nouvelle requête réseau. L'exemple sélectionne 50 ou 200 ms pour attendre le script lui-même à un seuil de 250 ms. La dimension inconnue est traitée séparément. Ces chiffres sont un exemple de paramètre et non une limite universelle de serveur.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getping-2-getping--2--fonction-de-script"></a>
#### 2. GetPing — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- 1000 — attente maximale d'une nouvelle réponse en millisecondes. A -1 la procédure se termine. Si la mesure réussit, le masquage est demandé ; une réponse d'écho ne prouve pas une utilisation réussie de la compétence.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getping-3-getping---3---classe-de-scénario"></a>
#### 3. GetPing - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- MeanPing(échantillons, timeoutMs) affiché dans son intégralité : 3 tentatives de 500 ms ; les mesures infructueuses sont exclues de la moyenne. S'il n'y en a pas, -1 est renvoyé. échantillons limités à 1 – 10 ; UO.Wait(100) réduit le taux de requêtes entre les tentatives.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getping-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](FR-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](FR-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="entry-api-uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Paramètres:** `timeout` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](FR-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](FR-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getplayerstatustext"></a>

[Українська](UO-Commands-15#entry-api-uo-getplayerstatustext) · [Русский](RU-UO-Commands-15#entry-api-uo-getplayerstatustext) · [English](EN-UO-Commands-11#entry-api-uo-getplayerstatustext) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getplayerstatustext) · [Français](FR-UO-Commands-13#entry-api-uo-getplayerstatustext) · [Italiano](IT-UO-Commands-12#entry-api-uo-getplayerstatustext) · [Español](ES-UO-Commands-12#entry-api-uo-getplayerstatustext) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getplayerstatustext) · [日本語](JA-UO-Commands-13#entry-api-uo-getplayerstatustext) · [한국어](KO-UO-Commands-13#entry-api-uo-getplayerstatustext)

<a name="entry-api-uo-getplayerstatustext-uogetplayerstatustext"></a>
## UO.GetPlayerStatusText

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getplayerstatustext-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetPlayerStatusText(object? objID);
```

Génère un court texte du nom et de la santé de l'objet.

<a name="entry-api-uo-getplayerstatustext-paramètres"></a>
### Paramètres

- `objID` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

<a name="entry-api-uo-getplayerstatustext-valeur-de-retour"></a>
### Valeur de retour

string au format « nom HP/MaxHP ». Par exemple "Corbeau 75/100". Pour un objet inconnu, généralement "0/0" avec un espace en tête. Il s'agit de texte, pas de structure, de bool ou d'un aperçu de statut ouvert.

<a name="entry-api-uo-getplayerstatustext-comportement"></a>
### Comportement

- GetName/GetHP/GetMaxHP sont lus sans demander de mise à jour. N'analysez pas le texte par espace pour obtenir ID ou HP : le nom peut contenir des espaces, utilisez des commandes getter distinctes pour les nombres.

<a name="entry-api-uo-getplayerstatustext-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getplayerstatustext-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPlayerStatusText("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getplayerstatustext-1-montrez-votre-santé---script-direct"></a>
#### 1. Montrez votre santé - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=self - caractère actuel.
- Print affiche le texte terminé dans le journal.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

<a name="entry-api-uo-getplayerstatustext-2-vérifiez-la-cible-avant-de-lafficher---fonction-de-script"></a>
#### 2. Vérifiez la cible avant de l'afficher - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=serial de la dernière cible.
- Exists empêche la sortie d'un objet inconnu comme 0/0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getplayerstatustext-3-enregistrer-deux-instantanés---classe-de-script"></a>
#### 3. Enregistrer deux instantanés - Classe de script

**Paramètres et déroulement de l’exécution :**

- 500 - millisecondes entre les lectures.
- Le texte du nom/HP est comparé, pas toutes les caractéristiques du personnage.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getplayerstatustext-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getplayerstatustext-uogetplayerstatustextobjid--uogetplayerstatustextany"></a>
#### `UO.GetPlayerStatusText(objID)` — `UO.GetPlayerStatusText(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-423bfec096c42647).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](FR-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](FR-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpoisonresist"></a>

[Українська](UO-Commands-15#entry-api-uo-getpoisonresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getpoisonresist) · [English](EN-UO-Commands-11#entry-api-uo-getpoisonresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpoisonresist) · [Français](FR-UO-Commands-13#entry-api-uo-getpoisonresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpoisonresist) · [Español](ES-UO-Commands-12#entry-api-uo-getpoisonresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpoisonresist) · [日本語](JA-UO-Commands-13#entry-api-uo-getpoisonresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getpoisonresist)

<a name="entry-api-uo-getpoisonresist-uogetpoisonresist"></a>
## UO.GetPoisonResist

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getpoisonresist-signatures-c"></a>
### Signatures C

```csharp
int UO.GetPoisonResist();
```

Lit le champ de résistance du personnage actuel : poison.

<a name="entry-api-uo-getpoisonresist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getpoisonresist-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getpoisonresist-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PoisonResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpoisonresist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getpoisonresist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetPoisonResist();
UO.Print("GetPoisonResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpoisonresist-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetPoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getpoisonresist-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPoisonResist();
    await Delay(500);
    var after = UO.GetPoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getpoisonresist-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetPoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpoisonresist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpoisonresist-uogetpoisonresist--uogetpoisonresist"></a>
#### `UO.GetPoisonResist()` — `UO.GetPoisonResist()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`](FR-Runtime-Helpers-4#helper-4d4178d005117dde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](FR-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpoisoned"></a>

[Українська](UO-Commands-15#entry-api-uo-getpoisoned) · [Русский](RU-UO-Commands-15#entry-api-uo-getpoisoned) · [English](EN-UO-Commands-11#entry-api-uo-getpoisoned) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpoisoned) · [Français](FR-UO-Commands-13#entry-api-uo-getpoisoned) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpoisoned) · [Español](ES-UO-Commands-12#entry-api-uo-getpoisoned) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpoisoned) · [日本語](JA-UO-Commands-13#entry-api-uo-getpoisoned) · [한국어](KO-UO-Commands-13#entry-api-uo-getpoisoned)

<a name="entry-api-uo-getpoisoned-uogetpoisoned"></a>
## UO.GetPoisoned

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getpoisoned-signatures-c"></a>
### Signatures C

```csharp
int UO.GetPoisoned();
int UO.GetPoisoned(object? value);
```

Vérifie l'empoisonnement du personnage.

<a name="entry-api-uo-getpoisoned-paramètres"></a>
### Paramètres

- `value` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-getpoisoned-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsPoisoned, 0 n'a pas d'indicateur ou mobile est manquant. Le degré de poison et le temps restant ne sont pas restitués.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-getpoisoned-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Pour Poisoned/Flying la version du protocole est prise en compte : jusqu'à 7.0.0.0 le bit 0x04 signifie poison ; commençant par 7.0.0.0 cela signifie fuite et le poison est stocké séparément. Le vol n'est pas calculé à partir de Z.

<a name="entry-api-uo-getpoisoned-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getpoisoned-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetPoisoned();
UO.Print("GetPoisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpoisoned-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.GetPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpoisoned-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpoisoned-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.GetPoisoned();
        await Delay(500);
        var after = UO.GetPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpoisoned-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getpoisoned-uogetpoisoned--uogetpoisoned"></a>
#### `UO.GetPoisoned()` — `UO.GetPoisoned()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](FR-Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-5#helper-5da24316ddecfc1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](FR-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getpoisoned-uogetpoisonedvalue--uogetpoisonedany"></a>
#### `UO.GetPoisoned(value)` — `UO.GetPoisoned(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](FR-Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-2#helper-2d0fa617d0df9666).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](FR-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getprice"></a>

[Українська](UO-Commands-15#entry-api-uo-getprice) · [Русский](RU-UO-Commands-15#entry-api-uo-getprice) · [English](EN-UO-Commands-11#entry-api-uo-getprice) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getprice) · [Français](FR-UO-Commands-13#entry-api-uo-getprice) · [Italiano](IT-UO-Commands-12#entry-api-uo-getprice) · [Español](ES-UO-Commands-12#entry-api-uo-getprice) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getprice) · [日本語](JA-UO-Commands-13#entry-api-uo-getprice) · [한국어](KO-UO-Commands-13#entry-api-uo-getprice)

<a name="entry-api-uo-getprice-uogetprice"></a>
## UO.GetPrice

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getprice-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetPrice(object? objID);
```

Lit le Item.Price connu du client pour l'article serial.

<a name="entry-api-uo-getprice-paramètres"></a>
### Paramètres

- `objID` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="entry-api-uo-getprice-valeur-de-retour"></a>
### Valeur de retour

int — conversion non vérifiée de uint Item.Price en int. Un élément manquant donne 0 ; les prix supérieurs à 2147483647 sont affichés comme négatifs int.

<a name="entry-api-uo-getprice-comportement"></a>
### Comportement

- L'équipe ne demande pas de proposition de fournisseur. La valeur dépend des données précédemment reçues par le client. Zéro peut indiquer un prix inconnu/zéro ou l'absence d'un article ; pour vérifier un objet, utilisez Exists.

<a name="entry-api-uo-getprice-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getprice-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getprice-1-prix-de-larticle-sélectionné---script-direct"></a>
#### 1. Prix ​​de l'article sélectionné - script direct

**Paramètres et déroulement de l’exécution :**

- Le résultat est un Item.Price mis en cache.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getprice-2-zéro-serial--fonction-de-script"></a>
#### 2. Zéro serial – fonction de script

**Paramètres et déroulement de l’exécution :**

- Un élément manquant donne 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="entry-api-uo-getprice-3-aperçu-des-prix--classe-de-script"></a>
#### 3. Aperçu des prix – Classe de script

**Paramètres et déroulement de l’exécution :**

- Seul un nouvel appel relit le modèle ; la pause elle-même ne demande pas de prix.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getprice-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e2ce8e4784b7520d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](FR-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getprofile"></a>

[Українська](UO-Commands-15#entry-api-uo-getprofile) · [Русский](RU-UO-Commands-15#entry-api-uo-getprofile) · [English](EN-UO-Commands-12#entry-api-uo-getprofile) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getprofile) · [Français](FR-UO-Commands-13#entry-api-uo-getprofile) · [Italiano](IT-UO-Commands-12#entry-api-uo-getprofile) · [Español](ES-UO-Commands-12#entry-api-uo-getprofile) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getprofile) · [日本語](JA-UO-Commands-13#entry-api-uo-getprofile) · [한국어](KO-UO-Commands-13#entry-api-uo-getprofile)

<a name="entry-api-uo-getprofile-uogetprofile"></a>
## UO.GetProfile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getprofile-signatures-c"></a>
### Signatures C

```csharp
string UO.GetProfile(object? serial);
```

Lit la description du caractère public que le serveur envoie pour la fenêtre Profil. Utile pour lire des notes ou rechercher du texte dans la description du personnage sélectionné. Ce ne sont pas des paramètres de profil de gestionnaire.

<a name="entry-api-uo-getprofile-paramètres"></a>
### Paramètres

- `serial` — Character Serial : un nombre, une chaîne avec ID 0x... ou un sélecteur d'objet tel que "self" ou "lasttarget". Il ne s'agit pas d'un type de corps, d'un nom de fichier ou d'un profil de gestionnaire.

<a name="entry-api-uo-getprofile-valeur-de-retour"></a>
### Valeur de retour

string — texte de la description principale, sans titre ni signature. Une description vide est légale ; un résultat vierge est également possible s'il n'y a pas de réponse dans les 3 secondes. Ce n'est pas true/false. Une demande est envoyée à chaque appel ; si la description est déjà enregistrée dans la session, elle est renvoyée immédiatement, incluant un brouillon de la fenêtre ouverte. Cela ne garantit pas une nouvelle réponse du serveur.

<a name="entry-api-uo-getprofile-comportement"></a>
### Comportement

- La description et son brouillon appartiennent à la séance. La fermeture de la fenêtre de jeu les enregistre sans les publier, leur ouverture restaure la fenêtre Profil. La fermeture explicite de votre propre profil envoie le texte modifié une fois ; le texte de quelqu'un d'autre n'est pas envoyé. La nouvelle réponse du serveur remplace les anciennes données, la déconnexion de la connexion les efface. GetProfile ne modifie rien lui-même.

<a name="entry-api-uo-getprofile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getprofile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="entry-api-uo-getprofile-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- "self" - description de votre personnage ; pas la configuration du compte. Le texte reçu du serveur ou déjà enregistré dans la session est affiché.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getprofile-2-condition-de-jeu---fonction-scénario"></a>
#### 2. Condition de jeu - fonction scénario

**Paramètres et déroulement de l’exécution :**

- Nécessite un lasttarget existant. FindText recherche le mot « Guérisseur » sensible à la casse dans le texte libre. S'il y a une correspondance, AddObject enregistre le serial sélectionné sous le nom healerNote. Il s'agit d'une note d'utilisateur et non d'un justificatif de profession NPC.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-getprofile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La fonction entière HasPublicNote est donnée ci-dessous. Teste l'existence d'un objet et d'une sous-chaîne, renvoyant true/false. "Guilde" - texte de démonstration ; une réponse vide ne confirme pas l'absence d'un tel enregistrement sur le serveur.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getprofile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**Paramètres:** `serial` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](FR-Runtime-Helpers-B#helper-b2188aa159bbcf8f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](FR-Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getquantity"></a>

[Українська](UO-Commands-15#entry-api-uo-getquantity) · [Русский](RU-UO-Commands-15#entry-api-uo-getquantity) · [English](EN-UO-Commands-12#entry-api-uo-getquantity) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getquantity) · [Français](FR-UO-Commands-13#entry-api-uo-getquantity) · [Italiano](IT-UO-Commands-12#entry-api-uo-getquantity) · [Español](ES-UO-Commands-12#entry-api-uo-getquantity) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getquantity) · [日本語](JA-UO-Commands-13#entry-api-uo-getquantity) · [한국어](KO-UO-Commands-13#entry-api-uo-getquantity)

<a name="entry-api-uo-getquantity-uogetquantity"></a>
## UO.GetQuantity

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getquantity-signatures-c"></a>
### Signatures C

```csharp
int UO.GetQuantity(object? id);
```

Lit le nombre d'unités dans une pile d'éléments.

<a name="entry-api-uo-getquantity-paramètres"></a>
### Paramètres

- `id` est le Serial/ID de l'objet, pas graphic/type. Numéro, chaîne hexadécimale, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self. Pour cette commande, l'identifiant est requis.

<a name="entry-api-uo-getquantity-valeur-de-retour"></a>
### Valeur de retour

int — Champ de montant d'un article spécifique. Une pile d'unités 1000 renvoie généralement 1000 ; article unique - 1. Pour l'inconnu serial et pour le personnage, 0 revient. Il ne s'agit pas du nombre d'éléments enfants du coffre ni de la limite d'éléments de la commande MassMove.

<a name="entry-api-uo-getquantity-comportement"></a>
### Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action particulière.

<a name="entry-api-uo-getquantity-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getquantity-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="entry-api-uo-getquantity-1-afficher-la-taille-de-la-pile-trouvée---script-direct"></a>
#### 1. Afficher la taille de la pile trouvée - script direct

**Paramètres et déroulement de l’exécution :**

- FindType recherche un type d'or de n'importe quelle couleur dans un sac à dos.
- l'or contient un serial, donc le montant ne s'applique qu'à une pile trouvée.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquantity-2-vérifier-la-quantité-minimale---fonction-script"></a>
#### 2. Vérifier la quantité minimale - fonction script

**Paramètres et déroulement de l’exécution :**

- id=sample - dernier élément utilisé.
- 50 signifie ceux de la pile donnée. Les éléments individuels 50 ne sont pas comptés ici.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquantity-3-distinguer-le-nombre-de-piles-de-celles-ci---classe-de-scénario"></a>
#### 3. Distinguer le nombre de piles de celles-ci - classe de scénario

**Paramètres et déroulement de l’exécution :**

- FindCount fait référence aux résultats de la dernière recherche ; GetQuantity - à un serial.
- Les chiffres peuvent varier considérablement. La quantité MassMove limite les articles entiers, y compris les piles.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getquantity-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantityany"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Any)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `int` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-58cc05a6e2682fcf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](FR-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantityinteger"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Integer)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](FR-Runtime-Helpers-D#helper-db36dc7962fed657).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](FR-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantitystring"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(String)`

**Paramètres:** `id` (Any/Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](FR-Runtime-Helpers-0#helper-0218717cf47a5805).
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](FR-Runtime-Helpers-D#helper-db36dc7962fed657): `GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getquestarrow"></a>

[Українська](UO-Commands-15#entry-api-uo-getquestarrow) · [Русский](RU-UO-Commands-15#entry-api-uo-getquestarrow) · [English](EN-UO-Commands-12#entry-api-uo-getquestarrow) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getquestarrow) · [Français](FR-UO-Commands-13#entry-api-uo-getquestarrow) · [Italiano](IT-UO-Commands-12#entry-api-uo-getquestarrow) · [Español](ES-UO-Commands-12#entry-api-uo-getquestarrow) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getquestarrow) · [日本語](JA-UO-Commands-13#entry-api-uo-getquestarrow) · [한국어](KO-UO-Commands-13#entry-api-uo-getquestarrow)

<a name="entry-api-uo-getquestarrow-uogetquestarrow"></a>
## UO.GetQuestArrow

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getquestarrow-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? point);
```

Lit la position de la flèche de la tâche serveur. Permet au script de savoir où pointe la flèche reçue du serveur ; Elle ne lit pas la commande Track.

<a name="entry-api-uo-getquestarrow-paramètres"></a>
### Paramètres

- `point` - Espace réservé facultatif obsolète. La forme UO.GetQuestArrow(point) est conservée pour des raisons de compatibilité ; l'argument n'est ni lu ni modifié. Utilisez UO.GetQuestArrow() et son tableau de retour.

<a name="entry-api-uo-getquestarrow-valeur-de-retour"></a>
### Valeur de retour

Tableau [existe, x, y], exactement trois entiers. [0] - 1 (true), s'il y a une flèche de serveur, sinon 0 (false) ; [1] - X, [2] - Y. Sans flèche [0, 0, 0]. Seul le champ [0] est un attribut booléen ; le tableau entier n'est pas bool. S'il y a plusieurs flèches, la première enregistrée est lue, il n'y a pas de choix par ID.

<a name="entry-api-uo-getquestarrow-comportement"></a>
### Comportement

- Les flèches du serveur et locales sont stockées séparément. Track(0) ne supprime pas la flèche du serveur. Sans graphique, le marqueur est enregistré et apparaît à l'ouverture de la fenêtre. La fermeture de la fenêtre de jeu ne supprime pas les marqueurs ; rompre la connexion les efface. Le serveur peut déplacer ou supprimer sa flèche. Les coordonnées ne prouvent pas que l'objectif est réalisable.
- Coordonnées des cellules sur la carte actuelle, pas les pixels de la fenêtre. Le Z et le numéro de carte ne sont pas acceptés. Sélectionnez un point existant sur votre carte ; l'équipe ne vérifie pas le terrain, ne trace pas d'itinéraire ou ne suit pas une cible en mouvement.
- Espace réservé facultatif obsolète. La forme UO.GetQuestArrow(point) est conservée pour des raisons de compatibilité ; l'argument n'est ni lu ni modifié. Utilisez UO.GetQuestArrow() et son tableau de retour.

<a name="entry-api-uo-getquestarrow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getquestarrow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetQuestArrow();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getquestarrow-1-application-directe---script-direct"></a>
#### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, [0] est coché ; alors [1]/[2] peut être lu comme X/Y. Ne transmettez pas l'intégralité du tableau sous la forme serial ou bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquestarrow-2-condition-de-jeu---fonction-scénario"></a>
#### 2. Condition de jeu - fonction scénario

**Paramètres et déroulement de l’exécution :**

- Copie les coordonnées de la flèche du serveur vers le marqueur local Track. Ce n'est pas un mouvement. Si le serveur déplace ultérieurement la flèche, la flèche locale restera au même point.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquestarrow-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- ArrowDistance renvoie la distance UO.GetDistance(x,y) au point serveur ou −1 s'il n'y a pas de flèche. À une distance allant jusqu'à deux cellules, seul le Track local est supprimé, la flèche du serveur reste.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getquestarrow-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getquestarrow-uogetquestarrow--uogetquestarrow"></a>
#### `UO.GetQuestArrow()` — `UO.GetQuestArrow()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](FR-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a name="entry-api-uo-getquestarrow-uogetquestarrowpoint--uogetquestarrowany"></a>
#### `UO.GetQuestArrow(point)` — `UO.GetQuestArrow(Any)`

**Paramètres:** `point` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](FR-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getrace"></a>

[Українська](UO-Commands-15#entry-api-uo-getrace) · [Русский](RU-UO-Commands-15#entry-api-uo-getrace) · [English](EN-UO-Commands-12#entry-api-uo-getrace) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getrace) · [Français](FR-UO-Commands-13#entry-api-uo-getrace) · [Italiano](IT-UO-Commands-12#entry-api-uo-getrace) · [Español](ES-UO-Commands-12#entry-api-uo-getrace) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getrace) · [日本語](JA-UO-Commands-14#entry-api-uo-getrace) · [한국어](KO-UO-Commands-13#entry-api-uo-getrace)

<a name="entry-api-uo-getrace-uogetrace"></a>
## UO.GetRace

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getrace-signatures-c"></a>
### Signatures C

```csharp
int UO.GetRace();
```

Lit la race du personnage à partir du modèle client.

<a name="entry-api-uo-getrace-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getrace-valeur-de-retour"></a>
### Valeur de retour

int — 1=humain, 2=elfe, 3=gargouille selon le modèle client. 0 signifie qu'aucun caractère n'est chargé. Ce n'est pas body/graphic et non serial.

<a name="entry-api-uo-getrace-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getrace-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getrace-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(result));
```

<a name="entry-api-uo-getrace-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La race du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(value));
```

<a name="entry-api-uo-getrace-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La race du personnage est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetRace();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getrace-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Changement par rapport : race de personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.GetRace();
        await Delay(1000);
        var after = UO.GetRace();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrace-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getrace-uogetrace--uogetrace"></a>
#### `UO.GetRace()` — `UO.GetRace()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`](FR-Runtime-Helpers-0#helper-022aa6993b293706).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](FR-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresist"></a>

[Українська](UO-Commands-15#entry-api-uo-getresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getresist) · [English](EN-UO-Commands-12#entry-api-uo-getresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getresist) · [Français](FR-UO-Commands-13#entry-api-uo-getresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresist) · [Español](ES-UO-Commands-12#entry-api-uo-getresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresist) · [日本語](JA-UO-Commands-14#entry-api-uo-getresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getresist)

<a name="entry-api-uo-getresist-uogetresist"></a>
## UO.GetResist

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getresist-signatures-c"></a>
### Signatures C

```csharp
int UO.GetResist(object? resistance);
```

Lit l'une des résistances de votre personnage à l'aide d'un sélecteur numérique ou de chaîne.

<a name="entry-api-uo-getresist-paramètres"></a>
### Paramètres

- `resistance` — une résistance est requise. Nombres : 0=physique, 1=feu, 2=froid, 3=poison, 4=énergie. Lignes : physique/physique/armure, feu, froid, poison, énergie. La casse et les espaces de fin sont ignorés. Il n'y a pas de serial, type, hue, de vue ou de deuxième argument.

<a name="entry-api-uo-getresist-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getresist-comportement"></a>
### Comportement

- GetResistance distingue d'abord le type de valeur : les chaînes "1" et "0" sont des noms inconnus, donnent 0 et ne sont pas des sélecteurs numériques. Une non-chaîne double rejette la fraction à zéro : 1.9 -> feu, -0.9 -> physique. true=1 sélectionne le feu, false=0 sélectionne le physique ; Array/null est également converti en 0. Utilisez un entier explicite ou un nom valide. Les noms AddObject ne sont pas autorisés.
- GetResistance sélectionne exactement un champ de pont. Les nombres/noms inconnus donnent int 0 sans lire le champ. La commande ne supprime pas cinq valeurs de manière atomique et ne modifie pas la résistance.
- PhysicalResistance - champ armure/statut du serveur : le serveur classique peut transmettre l'indice d'armure, et les règles avec résistances peuvent transmettre une résistance physique. API ne convertit pas de l'un à l'autre et ne calcule pas le pourcentage de réduction des dégâts. Armor et les alias physiques lisent le même champ.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.

<a name="entry-api-uo-getresist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getresist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetResist("fire");
UO.Print("GetResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresist-1-sélectionnez-par-nom-avec-une-casse-différente---script-direct"></a>
#### 1. Sélectionnez par nom avec une casse différente - script direct

**Paramètres et déroulement de l’exécution :**

- résistance=" FiRe " sélectionne le feu après avoir supprimé les espaces de fin et n'est pas sensible à la casse. la valeur reste un nombre signé ; la vue n'apparaît pas.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresist-2-comparez-les-sélecteurs-numériques-et-de-chaîne---fonction-de-script"></a>
#### 2. Comparez les sélecteurs numériques et de chaîne - fonction de script

**Paramètres et déroulement de l’exécution :**

- 2 sélectionne le froid ; "poison" - poison. Ce sont des sélecteurs, pas serial. La comparaison de deux instantanés renvoie bool ; Poison Resistance ne dit pas si un personnage est empoisonné.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getresist-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.
- le sélecteur est passé de la fonction à GetResist sans modification ; l'exemple utilise "feu". La fonction vérifie la présence du Player, mais ne valide pas le sélecteur arbitraire et ne confirme pas la fraîcheur du statut. Utilisez le sélecteur dans la liste ci-dessus.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresist-uogetresistresistance--uogetresistany"></a>
#### `UO.GetResist(resistance)` — `UO.GetResist(Any)`

**Paramètres:** `resistance` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetResistance`](FR-Runtime-Helpers-5#helper-500232323ccbf448).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(resistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](FR-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](FR-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](FR-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](FR-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](FR-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private int GetResistance(InjectionValue resistance)

        {

            if (resistance.Kind != InjectionValueKind.String)

            {

                switch (NumberConversions.ToInt(resistance))

                {

                    case 0: return bridge.Armor;

                    case 1: return bridge.FireResistance;

                    case 2: return bridge.ColdResistance;

                    case 3: return bridge.PoisonResistance;

                    case 4: return bridge.EnergyResistance;

                    default: return 0;

                }

            }



            switch ((resistance.String ?? string.Empty).Trim().ToLowerInvariant())

            {

                case "physical":

                case "phys":

                case "armor": return bridge.Armor;

                case "fire": return bridge.FireResistance;

                case "cold": return bridge.ColdResistance;

                case "poison": return bridge.PoisonResistance;

                case "energy": return bridge.EnergyResistance;

                default: return 0;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistcold"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistcold) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistcold) · [English](EN-UO-Commands-12#entry-api-uo-getresistcold) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistcold) · [Français](FR-UO-Commands-13#entry-api-uo-getresistcold) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistcold) · [Español](ES-UO-Commands-12#entry-api-uo-getresistcold) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistcold) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistcold) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistcold)

<a name="entry-api-uo-getresistcold-uogetresistcold"></a>
## UO.GetResistCold

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getresistcold-signatures-c"></a>
### Signatures C

```csharp
int UO.GetResistCold();
```

Lit le champ de résistance du personnage actuel : froid.

<a name="entry-api-uo-getresistcold-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getresistcold-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getresistcold-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.ColdResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistcold-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getresistcold-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetResistCold();
UO.Print("GetResistCold: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistcold-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistcold-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistCold();
    await Delay(500);
    var after = UO.GetResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistcold-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistcold-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistcold-uogetresistcold--uogetresistcold"></a>
#### `UO.GetResistCold()` — `UO.GetResistCold()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistCold]`](FR-Runtime-Helpers-5#helper-58f32763fb5d5e3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](FR-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistenergy"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistenergy) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistenergy) · [English](EN-UO-Commands-12#entry-api-uo-getresistenergy) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistenergy) · [Français](FR-UO-Commands-13#entry-api-uo-getresistenergy) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistenergy) · [Español](ES-UO-Commands-13#entry-api-uo-getresistenergy) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistenergy) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistenergy) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistenergy)

<a name="entry-api-uo-getresistenergy-uogetresistenergy"></a>
## UO.GetResistEnergy

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getresistenergy-signatures-c"></a>
### Signatures C

```csharp
int UO.GetResistEnergy();
```

Lit le champ de résistance du personnage actuel : énergie.

<a name="entry-api-uo-getresistenergy-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getresistenergy-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getresistenergy-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.EnergyResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistenergy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getresistenergy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetResistEnergy();
UO.Print("GetResistEnergy: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistenergy-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistenergy-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistEnergy();
    await Delay(500);
    var after = UO.GetResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistenergy-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistenergy-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistenergy-uogetresistenergy--uogetresistenergy"></a>
#### `UO.GetResistEnergy()` — `UO.GetResistEnergy()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistEnergy]`](FR-Runtime-Helpers-C#helper-cf70a7a4f293c135).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](FR-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistfire"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistfire) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistfire) · [English](EN-UO-Commands-12#entry-api-uo-getresistfire) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistfire) · [Français](FR-UO-Commands-13#entry-api-uo-getresistfire) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistfire) · [Español](ES-UO-Commands-13#entry-api-uo-getresistfire) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistfire) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistfire) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistfire)

<a name="entry-api-uo-getresistfire-uogetresistfire"></a>
## UO.GetResistFire

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getresistfire-signatures-c"></a>
### Signatures C

```csharp
int UO.GetResistFire();
```

Lit le champ de résistance du personnage actuel : le feu.

<a name="entry-api-uo-getresistfire-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getresistfire-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getresistfire-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.FireResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistfire-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getresistfire-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetResistFire();
UO.Print("GetResistFire: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistfire-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistfire-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistFire();
    await Delay(500);
    var after = UO.GetResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistfire-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistfire-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistfire-uogetresistfire--uogetresistfire"></a>
#### `UO.GetResistFire()` — `UO.GetResistFire()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`](FR-Runtime-Helpers-E#helper-ee45721d127728a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](FR-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistphysical"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistphysical) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistphysical) · [English](EN-UO-Commands-12#entry-api-uo-getresistphysical) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistphysical) · [Français](FR-UO-Commands-13#entry-api-uo-getresistphysical) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresistphysical) · [Español](ES-UO-Commands-13#entry-api-uo-getresistphysical) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistphysical) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistphysical) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistphysical)

<a name="entry-api-uo-getresistphysical-uogetresistphysical"></a>
## UO.GetResistPhysical

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getresistphysical-signatures-c"></a>
### Signatures C

```csharp
int UO.GetResistPhysical();
```

Lit le champ de résistance du personnage actuel : armure physique/résistance.

<a name="entry-api-uo-getresistphysical-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getresistphysical-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getresistphysical-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PhysicalResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- PhysicalResistance - champ armure/statut du serveur : le serveur classique peut transmettre l'indice d'armure, et les règles avec résistances peuvent transmettre une résistance physique. API ne convertit pas de l'un à l'autre et ne calcule pas le pourcentage de réduction des dégâts. Armor et les alias physiques lisent le même champ.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistphysical-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getresistphysical-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetResistPhysical();
UO.Print("GetResistPhysical: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistphysical-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistphysical-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPhysical();
    await Delay(500);
    var after = UO.GetResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistphysical-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistphysical-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistphysical-uogetresistphysical--uogetresistphysical"></a>
#### `UO.GetResistPhysical()` — `UO.GetResistPhysical()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`](FR-Runtime-Helpers-2#helper-251466beab753bf2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](FR-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresistpoison"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistpoison) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistpoison) · [English](EN-UO-Commands-12#entry-api-uo-getresistpoison) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistpoison) · [Français](FR-UO-Commands-13#entry-api-uo-getresistpoison) · [Italiano](IT-UO-Commands-13#entry-api-uo-getresistpoison) · [Español](ES-UO-Commands-13#entry-api-uo-getresistpoison) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistpoison) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistpoison) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistpoison)

<a name="entry-api-uo-getresistpoison-uogetresistpoison"></a>
## UO.GetResistPoison

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getresistpoison-signatures-c"></a>
### Signatures C

```csharp
int UO.GetResistPoison();
```

Lit le champ de résistance du personnage actuel : poison.

<a name="entry-api-uo-getresistpoison-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getresistpoison-valeur-de-retour"></a>
### Valeur de retour

int est la valeur d'état signée, -32768..32767 dans le modèle client. La valeur négative est conservée. 0 peut être une réelle résistance, un manque de données ou un joueur manquant/détruit ; GetResist donne également 0 pour un sélecteur inconnu. Ce n'est pas bool, ID, une limite de compétence ou de résistance. 1 signifie un point, pas un succès.

<a name="entry-api-uo-getresistpoison-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- La lecture sur le fil de jeu prend Player.PoisonResistance si le joueur actuel existe et n'a pas été détruit ; sinon 0. L'équipement n'est pas trié, les bonus ne sont pas recalculés, le statut n'est pas demandé et il n'y a pas d'attente de mises à jour. Un fantôme présent n'est pas égal à un joueur détruit.
- Les champs élémentaires sont disponibles en CharacterStatus étendu (0x11), type >= 4. La commande elle-même ne vérifie pas l'époque du serveur. Le statut Compact/ancien sans ces champs quitte le cache précédent ; Le nouveau joueur est initialement 0. La résistance au poison n'est pas un drapeau Poisoned ; Ce n'est pas non plus une compétence de Résistance aux Sorts.
- CharacterStatus vérifie le corps requis avant de changer le nom, la santé et les propres caractéristiques, puis traduit chaque mot de résistance en un Int16 signé. Un corps obligatoire tronqué ne modifie pas les données précédentes. Le type de queue facultatif 6 conserve les mêmes règles ; les commandes de résistance n'en lisent pas les limites maximales.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande. C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistpoison-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getresistpoison-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetResistPoison();
UO.Print("GetResistPoison: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistpoison-1-imprimer-la-valeur-enregistrée---script-direct"></a>
#### 1. Imprimer la valeur enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat d’un appel. Convert.ToString formate le numéro du journal. Il n'y a pas d'arguments : vous pouvez lire votre propre personnage.

```csharp
var value = UO.GetResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistpoison-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- Entre avant et après, il y a UO.Wait(500) millisecondes ; la différence peut être négative. Les mises à jour intermédiaires peuvent être manquées. La pause fait référence à l'exemple, pas au délai API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPoison();
    await Delay(500);
    var after = UO.GetResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistpoison-3-fonction-de-test-de-résistance-minimale-complète---classe-de-script"></a>
#### 3. Fonction de test de résistance minimale complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=50 est un exemple d'exigence, pas de limite client. ResistanceAtLeast rejette le Player manquant, lit une valeur et renvoie bool : true ou false si valeur >= minimum. The resistance itself is not bool. La fonction est entièrement déclarée ci-dessous.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistpoison-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getresistpoison-uogetresistpoison--uogetresistpoison"></a>
#### `UO.GetResistPoison()` — `UO.GetResistPoison()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`](FR-Runtime-Helpers-E#helper-ea5977adf2a186ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](FR-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getrun"></a>

<a name="entry-api-uo-getrun-uogetrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="entry-api-uo-getrun-uo-getrun-signatures-c"></a>
<a name="entry-api-uo-getrun-signatures-c"></a>
### Signatures C

```csharp
int UO.GetRun();
int UO.GetRun(object? id);
```

Vérifie le drapeau en marche dans la dernière direction connue du mobile.

<a name="entry-api-uo-getrun-uo-getrun-paramètres"></a>
<a name="entry-api-uo-getrun-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou le nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. GetRun a également la forme GetRun() pour self.

<a name="entry-api-uo-getrun-uo-getrun-valeur-de-retour"></a>
<a name="entry-api-uo-getrun-valeur-de-retour"></a>
### Valeur de retour

int 1 - mobile chargé a l'attribut Direction.Running. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-getrun-uo-getrun-comportement"></a>
<a name="entry-api-uo-getrun-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

<a name="entry-api-uo-getrun-uo-getrun-scripts-c-autonomes"></a>
<a name="entry-api-uo-getrun-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getrun-uo-getrun-exemple-simple"></a>
<a name="entry-api-uo-getrun-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="entry-api-uo-getrun-uo-getrun-1-vérifiez-votre-propre-état---script-direct"></a>
<a name="entry-api-uo-getrun-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="entry-api-uo-getrun-uo-getrun-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
<a name="entry-api-uo-getrun-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ Direction.Running. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getrun-uo-getrun-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
<a name="entry-api-uo-getrun-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrun-uo-getrun-implémentation-de-la-commande"></a>
<a name="entry-api-uo-getrun-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getrun-uo-getrun-uogetrun--uogetrun"></a>
<a name="entry-api-uo-getrun-uogetrun--uogetrun"></a>
#### `UO.GetRun()` — `UO.GetRun()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](FR-Runtime-Helpers-7#helper-7a1dc780695f5b7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](FR-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a name="entry-api-uo-getrun-uo-getrun-uogetrunid--uogetrunany"></a>
<a name="entry-api-uo-getrun-uogetrunid--uogetrunany"></a>
#### `UO.GetRun(id)` — `UO.GetRun(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](FR-Runtime-Helpers-B#helper-b08929da7711b8ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](FR-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrun-uo-getrunmounttimer"></a>


<a name="entry-api-uo-getrunmounttimer"></a>

<a name="entry-api-uo-getrunmounttimer-uogetrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-signatures-c"></a>
<a name="entry-api-uo-getrunmounttimer-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetRunMountTimer();
```

Affiche l'intervalle configuré d'un pas de course d'un cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-paramètres"></a>
<a name="entry-api-uo-getrunmounttimer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-valeur-de-retour"></a>
<a name="entry-api-uo-getrunmounttimer-valeur-de-retour"></a>
### Valeur de retour

int de 100 à 2000 inclus - intervalle configuré en millisecondes. La valeur par défaut est 100. Il s'agit du nombre de fois, pas de true/false, ni de ID, et non du nombre de cellules passées.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-comportement"></a>
<a name="entry-api-uo-getrunmounttimer-comportement"></a>
### Comportement

- Le réglage s'applique au mode de conduite. La valeur standard et minimale autorisée est 100 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-scripts-c-autonomes"></a>
<a name="entry-api-uo-getrunmounttimer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-exemple-simple"></a>
<a name="entry-api-uo-getrunmounttimer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
<a name="entry-api-uo-getrunmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
#### 1. Vérifier l'intervalle actuel - script direct

**Paramètres et déroulement de l’exécution :**

- UO.GetRunMountTimer() est appelé sans arguments. delayMs — intervalle de course à cheval ; les autres modes ne sont pas mesurés ici.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
<a name="entry-api-uo-getrunmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
#### 2. Estimer la contribution des retards sur un itinéraire court - fonction scénario

**Paramètres et déroulement de l’exécution :**

- steps=5 est le nombre d'étapes à évaluer, pas un paramètre de commande. La multiplication donne uniquement la contribution des délais configurés ; il ne s'agit pas d'une promesse d'heure d'arrivée ou d'un délai d'attente d'itinéraire.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
<a name="entry-api-uo-getrunmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
#### 3. Supprimer le ralentissement précédemment ajouté - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent est comparé à 100 ms. L'intervalle standard est défini, les trois autres modes sont enregistrés. Le personnage ne bouge pas du défi lui-même.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-implémentation-de-la-commande"></a>
<a name="entry-api-uo-getrunmounttimer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
<a name="entry-api-uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
#### `UO.GetRunMountTimer()` — `UO.GetRunMountTimer()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-30b91a6684eafd46).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrunmounttimer-uo-getrununmounttimer"></a>


<a name="entry-api-uo-getrununmounttimer"></a>

<a name="entry-api-uo-getrununmounttimer-uogetrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-signatures-c"></a>
<a name="entry-api-uo-getrununmounttimer-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetRunUnMountTimer();
```

Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-paramètres"></a>
<a name="entry-api-uo-getrununmounttimer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-valeur-de-retour"></a>
<a name="entry-api-uo-getrununmounttimer-valeur-de-retour"></a>
### Valeur de retour

int de 200 à 2000 inclus - intervalle configuré en millisecondes. La valeur par défaut est 200. Il s'agit du nombre de fois, pas de true/false, ni de ID, et non du nombre de cellules passées.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-comportement"></a>
<a name="entry-api-uo-getrununmounttimer-comportement"></a>
### Comportement

- Le réglage s'applique au mode marche. La valeur standard et minimale autorisée est 200 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-scripts-c-autonomes"></a>
<a name="entry-api-uo-getrununmounttimer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-exemple-simple"></a>
<a name="entry-api-uo-getrununmounttimer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
<a name="entry-api-uo-getrununmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
#### 1. Vérifier l'intervalle actuel - script direct

**Paramètres et déroulement de l’exécution :**

- UO.GetRunUnmountTimer() est appelé sans arguments. delayMs - intervalle de course à pied ; les autres modes ne sont pas mesurés ici.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
<a name="entry-api-uo-getrununmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
#### 2. Estimer la contribution des retards sur un itinéraire court - fonction scénario

**Paramètres et déroulement de l’exécution :**

- steps=5 est le nombre d'étapes à évaluer, pas un paramètre de commande. La multiplication donne uniquement la contribution des délais configurés ; il ne s'agit pas d'une promesse d'heure d'arrivée ou d'un délai d'attente d'itinéraire.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
<a name="entry-api-uo-getrununmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
#### 3. Supprimer le ralentissement précédemment ajouté - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent est comparé à 200 ms. L'intervalle standard est défini, les trois autres modes sont enregistrés. Le personnage ne bouge pas du défi lui-même.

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
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-implémentation-de-la-commande"></a>
<a name="entry-api-uo-getrununmounttimer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
<a name="entry-api-uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
#### `UO.GetRunUnMountTimer()` — `UO.GetRunUnMountTimer()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-d1ff5c2d53324701).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrununmounttimer-uo-getwalkmounttimer"></a>


<a name="entry-api-uo-getscriptname"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptname) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptname) · [English](EN-UO-Commands-12#entry-api-uo-getscriptname) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptname) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptname) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptname) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptname) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptname) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptname) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptname)

<a name="entry-api-uo-getscriptname-uogetscriptname"></a>
## UO.GetScriptName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getscriptname-signatures-c"></a>
### Signatures C

```csharp
string UO.GetScriptName(object? scriptIndex);
```

Lit le nom d’affichage de l’exécution active.

<a name="entry-api-uo-getscriptname-paramètres"></a>
### Paramètres

- `scriptIndex` - Obligatoire ScriptIndex - entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial du sujet, le nom de la procédure, ou le ID du lancement depuis le IDE.

<a name="entry-api-uo-getscriptname-valeur-de-retour"></a>
### Valeur de retour

string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.

<a name="entry-api-uo-getscriptname-comportement"></a>
### Comportement

- Les lancements en cours et en pause sont pris en compte ; ceux complétés et ayant reçu une demande d’annulation sont exclus. Un script en cours d'exécution prend généralement en compte lui-même. Le simple chargement de l'onglet IDE n'est pas considéré comme un lancement.
- Les index sont les positions actuelles dans l'ordre de démarrage. Le démarrage/arrêt des scripts peut changer de position. Différents appels ne forment pas un instantané atomique commun ; relisez la liste avant la prochaine commande de contrôle.
- GetScriptsList donne les indices, GetScriptsCount la quantité, GetScriptState le code à trois états. Ne remplacez pas l'un par l'autre et ne traitez pas tout résultat non nul comme la valeur de true.
- ScriptIndex=0 - le premier lancement en cours, n'appelant pas nécessairement le script. SetScriptName modifie le nom d'affichage sans renommer le fichier.

<a name="entry-api-uo-getscriptname-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getscriptname-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetScriptName(0);
UO.Print("GetScriptName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptname-1-premier-appel-et-résultat---script-direct"></a>
#### 1. Premier appel et résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Exécutez le script C# donné. Le nombre 0, là où il est passé, désigne l'index ; les parenthèses vides signifient aucun argument. Le texte Print est uniquement un exemple de message.
- ScriptIndex=0 - le premier lancement en cours, n'appelant pas nécessairement le script. SetScriptName modifie le nom d'affichage sans renommer le fichier.
- string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

<a name="entry-api-uo-getscriptname-2-utilisation-dans-une-boucle-ou-une-condition---fonction-script"></a>
#### 2. Utilisation dans une boucle ou une condition - fonction script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un exemple spécifique de partage de commandes. L'indexation des tableaux commence à zéro ; Veuillez vérifier la longueur avant manipulation. UO.Wait(250), là où il est utilisé, attend 250 millisecondes.
- ScriptIndex=0 - le premier lancement en cours, n'appelant pas nécessairement le script. SetScriptName modifie le nom d'affichage sans renommer le fichier.
- string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

<a name="entry-api-uo-getscriptname-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sous Main se trouve la fonction entière. Ses paramètres et son résultat sont expliqués séparément de la commande API qu'il appelle.
- DescribeScript vérifie l'état et concatène le nom avec le chemin. Une pause entre les appels est possible ; "manquant" est la valeur de notre fonction, pas le résultat de GetScriptName.
- string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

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
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptname-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getscriptname-uogetscriptnamescriptindex--uogetscriptnameany"></a>
#### `UO.GetScriptName(scriptIndex)` — `UO.GetScriptName(Any)`

**Paramètres:** `scriptIndex` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1e01ecd282c95acb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`](FR-Runtime-Helpers-9#helper-979764bb197ce411): `bridge.GetScriptName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getscriptname": return new InjectionValue(bridge.GetScriptName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptpath"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptpath) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptpath) · [English](EN-UO-Commands-12#entry-api-uo-getscriptpath) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptpath) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptpath) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptpath) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptpath) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptpath) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptpath) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptpath)

<a name="entry-api-uo-getscriptpath-uogetscriptpath"></a>
## UO.GetScriptPath

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getscriptpath-signatures-c"></a>
### Signatures C

```csharp
string UO.GetScriptPath(object? scriptIndex);
```

Lit le chemin du fichier source de démarrage actif.

<a name="entry-api-uo-getscriptpath-paramètres"></a>
### Paramètres

- `scriptIndex` - Obligatoire ScriptIndex - entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial du sujet, le nom de la procédure, ou le ID du lancement depuis le IDE.

<a name="entry-api-uo-getscriptpath-valeur-de-retour"></a>
### Valeur de retour

string : chemin enregistré du fichier source ou "" s'il n'y a pas d'index. Lors de l'exécution du fichier, il s'agit généralement du chemin complet ; La commande ou la source peut ne pas avoir de fichier normal en mémoire.

<a name="entry-api-uo-getscriptpath-comportement"></a>
### Comportement

- Les lancements en cours et en pause sont pris en compte ; ceux complétés et ayant reçu une demande d’annulation sont exclus. Un script en cours d'exécution prend généralement en compte lui-même. Le simple chargement de l'onglet IDE n'est pas considéré comme un lancement.
- Les index sont les positions actuelles dans l'ordre de démarrage. Le démarrage/arrêt des scripts peut changer de position. Différents appels ne forment pas un instantané atomique commun ; relisez la liste avant la prochaine commande de contrôle.
- GetScriptsList donne les indices, GetScriptsCount la quantité, GetScriptState le code à trois états. Ne remplacez pas l'un par l'autre et ne traitez pas tout résultat non nul comme la valeur de true.
- ScriptIndex=0 sélectionne la première exécution en cours. Le résultat indique sa source ; la commande n'ouvre pas, n'enregistre pas et n'exécute pas ce fichier.

<a name="entry-api-uo-getscriptpath-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getscriptpath-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetScriptPath(0);
UO.Print("GetScriptPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptpath-1-premier-appel-et-résultat---script-direct"></a>
#### 1. Premier appel et résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Exécutez le script C# donné. Le nombre 0, là où il est passé, désigne l'index ; les parenthèses vides signifient aucun argument. Le texte Print est uniquement un exemple de message.
- ScriptIndex=0 sélectionne la première exécution en cours. Le résultat indique sa source ; la commande n'ouvre pas, n'enregistre pas et n'exécute pas ce fichier.
- string : chemin enregistré du fichier source ou "" s'il n'y a pas d'index. Lors de l'exécution du fichier, il s'agit généralement du chemin complet ; La commande ou la source peut ne pas avoir de fichier normal en mémoire.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptpath-2-utilisation-dans-une-boucle-ou-une-condition---fonction-script"></a>
#### 2. Utilisation dans une boucle ou une condition - fonction script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un exemple spécifique de partage de commandes. L'indexation des tableaux commence à zéro ; Veuillez vérifier la longueur avant manipulation. UO.Wait(250), là où il est utilisé, attend 250 millisecondes.
- ScriptIndex=0 sélectionne la première exécution en cours. Le résultat indique sa source ; la commande n'ouvre pas, n'enregistre pas et n'exécute pas ce fichier.
- string : chemin enregistré du fichier source ou "" s'il n'y a pas d'index. Lors de l'exécution du fichier, il s'agit généralement du chemin complet ; La commande ou la source peut ne pas avoir de fichier normal en mémoire.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

<a name="entry-api-uo-getscriptpath-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sous Main se trouve la fonction entière. Ses paramètres et son résultat sont expliqués séparément de la commande API qu'il appelle.
- ReadScriptPath remplace le paramètre de repli uniquement si le chemin est vide. Il s'agit d'une fonction distincte et non d'une nouvelle surcharge GetScriptPath.
- string : chemin enregistré du fichier source ou "" s'il n'y a pas d'index. Lors de l'exécution du fichier, il s'agit généralement du chemin complet ; La commande ou la source peut ne pas avoir de fichier normal en mémoire.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptpath-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getscriptpath-uogetscriptpathscriptindex--uogetscriptpathany"></a>
#### `UO.GetScriptPath(scriptIndex)` — `UO.GetScriptPath(Any)`

**Paramètres:** `scriptIndex` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-21f819697225012f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](FR-Runtime-Helpers-6#helper-6f6c1fa4aa5de610): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptstate"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptstate) · [English](EN-UO-Commands-12#entry-api-uo-getscriptstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptstate) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptstate) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptstate) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptstate) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptstate)

<a name="entry-api-uo-getscriptstate-uogetscriptstate"></a>
## UO.GetScriptState

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getscriptstate-signatures-c"></a>
### Signatures C

```csharp
int UO.GetScriptState(object? scriptIndex);
```

Lit l'état d'exécution par index.

<a name="entry-api-uo-getscriptstate-paramètres"></a>
### Paramètres

- `scriptIndex` - Obligatoire ScriptIndex - entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial du sujet, le nom de la procédure, ou le ID du lancement depuis le IDE.

<a name="entry-api-uo-getscriptstate-valeur-de-retour"></a>
### Valeur de retour

int - code d'état : 0 = non/inconnu, 1 = en cours d'exécution, 2 = pause. Ce n'est pas bool : comparez explicitement avec 1 ou 2.

<a name="entry-api-uo-getscriptstate-comportement"></a>
### Comportement

- Les lancements en cours et en pause sont pris en compte ; ceux complétés et ayant reçu une demande d’annulation sont exclus. Un script en cours d'exécution prend généralement en compte lui-même. Le simple chargement de l'onglet IDE n'est pas considéré comme un lancement.
- Les index sont les positions actuelles dans l'ordre de démarrage. Le démarrage/arrêt des scripts peut changer de position. Différents appels ne forment pas un instantané atomique commun ; relisez la liste avant la prochaine commande de contrôle.
- GetScriptsList donne les indices, GetScriptsCount la quantité, GetScriptState le code à trois états. Ne remplacez pas l'un par l'autre et ne traitez pas tout résultat non nul comme la valeur de true.
- La pause manuelle/de débogage et la pause d'arrêt configurée sont prises en compte. L'état 1 ne garantit pas que le script consomme actuellement du processeur ou reçoit des données du serveur.

<a name="entry-api-uo-getscriptstate-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getscriptstate-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetScriptState(0);
UO.Print("GetScriptState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptstate-1-premier-appel-et-résultat---script-direct"></a>
#### 1. Premier appel et résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Exécutez le script C# donné. Le nombre 0, là où il est passé, désigne l'index ; les parenthèses vides signifient aucun argument. Le texte Print est uniquement un exemple de message.
- La pause manuelle/de débogage et la pause d'arrêt configurée sont prises en compte. L'état 1 ne garantit pas que le script consomme actuellement du processeur ou reçoit des données du serveur.
- int - code d'état : 0 = non/inconnu, 1 = en cours d'exécution, 2 = pause. Ce n'est pas bool : comparez explicitement avec 1 ou 2.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

<a name="entry-api-uo-getscriptstate-2-utilisation-dans-une-boucle-ou-une-condition---fonction-script"></a>
#### 2. Utilisation dans une boucle ou une condition - fonction script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un exemple spécifique de partage de commandes. L'indexation des tableaux commence à zéro ; Veuillez vérifier la longueur avant manipulation. UO.Wait(250), là où il est utilisé, attend 250 millisecondes.
- La pause manuelle/de débogage et la pause d'arrêt configurée sont prises en compte. L'état 1 ne garantit pas que le script consomme actuellement du processeur ou reçoit des données du serveur.
- int - code d'état : 0 = non/inconnu, 1 = en cours d'exécution, 2 = pause. Ce n'est pas bool : comparez explicitement avec 1 ou 2.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptstate-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sous Main se trouve la fonction entière. Ses paramètres et son résultat sont expliqués séparément de la commande API qu'il appelle.
- IsScriptActive convertit 1 et 2 en true et 0 en false. GetScriptState lui-même renvoie toujours un code d'état numérique.
- int - code d'état : 0 = non/inconnu, 1 = en cours d'exécution, 2 = pause. Ce n'est pas bool : comparez explicitement avec 1 ou 2.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptstate-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getscriptstate-uogetscriptstatescriptindex--uogetscriptstateany"></a>
#### `UO.GetScriptState(scriptIndex)` — `UO.GetScriptState(Any)`

**Paramètres:** `scriptIndex` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-9499adacc04b2f7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`](FR-Runtime-Helpers-A#helper-ad680e5140d33730): `bridge.GetScriptState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getscriptstate": return new InjectionValue(bridge.GetScriptState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptscount"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptscount) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptscount) · [English](EN-UO-Commands-12#entry-api-uo-getscriptscount) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptscount) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptscount) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptscount) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptscount) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptscount) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptscount) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptscount)

<a name="entry-api-uo-getscriptscount-uogetscriptscount"></a>
## UO.GetScriptsCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getscriptscount-signatures-c"></a>
### Signatures C

```csharp
int UO.GetScriptsCount();
```

Compte les exécutions actives dans ce client.

<a name="entry-api-uo-getscriptscount-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getscriptscount-valeur-de-retour"></a>
### Valeur de retour

int >= 0 : nombre d'exécutions actives, y compris celles en pause. Il s'agit d'une quantité, pas de bool ou d'un index de script.

<a name="entry-api-uo-getscriptscount-comportement"></a>
### Comportement

- Les lancements en cours et en pause sont pris en compte ; ceux complétés et ayant reçu une demande d’annulation sont exclus. Un script en cours d'exécution prend généralement en compte lui-même. Le simple chargement de l'onglet IDE n'est pas considéré comme un lancement.
- Les index sont les positions actuelles dans l'ordre de démarrage. Le démarrage/arrêt des scripts peut changer de position. Différents appels ne forment pas un instantané atomique commun ; relisez la liste avant la prochaine commande de contrôle.
- GetScriptsList donne les indices, GetScriptsCount la quantité, GetScriptState le code à trois états. Ne remplacez pas l'un par l'autre et ne traitez pas tout résultat non nul comme la valeur de true.
- Il n'y a pas d'arguments. Le comptage ne trie pas la liste et ne modifie pas l'état des exécutions.

<a name="entry-api-uo-getscriptscount-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getscriptscount-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetScriptsCount();
UO.Print("GetScriptsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptscount-1-premier-appel-et-résultat---script-direct"></a>
#### 1. Premier appel et résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Exécutez le script C# donné. Le nombre 0, là où il est passé, désigne l'index ; les parenthèses vides signifient aucun argument. Le texte Print est uniquement un exemple de message.
- Il n'y a pas d'arguments. Le comptage ne trie pas la liste et ne modifie pas l'état des exécutions.
- int >= 0 : nombre d'exécutions actives, y compris celles en pause. Il s'agit d'une quantité, pas de bool ou d'un index de script.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

<a name="entry-api-uo-getscriptscount-2-utilisation-dans-une-boucle-ou-une-condition---fonction-script"></a>
#### 2. Utilisation dans une boucle ou une condition - fonction script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un exemple spécifique de partage de commandes. L'indexation des tableaux commence à zéro ; Veuillez vérifier la longueur avant manipulation. UO.Wait(250), là où il est utilisé, attend 250 millisecondes.
- Il n'y a pas d'arguments. Le comptage ne trie pas la liste et ne modifie pas l'état des exécutions.
- int >= 0 : nombre d'exécutions actives, y compris celles en pause. Il s'agit d'une quantité, pas de bool ou d'un index de script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getscriptscount-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sous Main se trouve la fonction entière. Ses paramètres et son résultat sont expliqués séparément de la commande API qu'il appelle.
- HasOtherScripts compare le décompte avec 1 : le script appelant occupe généralement une entrée. Contrairement à GetScriptsCount, la fonction d'assistance renvoie true/false.
- int >= 0 : nombre d'exécutions actives, y compris celles en pause. Il s'agit d'une quantité, pas de bool ou d'un index de script.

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptscount-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getscriptscount-uogetscriptscount--uogetscriptscount"></a>
#### `UO.GetScriptsCount()` — `UO.GetScriptsCount()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-9de90986fa11e19a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`](FR-Runtime-Helpers-D#helper-d51576b6e7175e89): `bridge.GetScriptsCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getscriptscount": return new InjectionValue(bridge.GetScriptsCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptslist"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptslist) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptslist) · [English](EN-UO-Commands-12#entry-api-uo-getscriptslist) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptslist) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptslist) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptslist) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptslist) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptslist) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptslist) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptslist)

<a name="entry-api-uo-getscriptslist-uogetscriptslist"></a>
## UO.GetScriptsList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getscriptslist-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.GetScriptsList();
```

Renvoie les index de script numériques actuels.

<a name="entry-api-uo-getscriptslist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getscriptslist-valeur-de-retour"></a>
### Valeur de retour

Tableau d'int : indices 0..N-1 ou un tableau vide. Les éléments sont des nombres, pas des noms ou des entrées de texte.

<a name="entry-api-uo-getscriptslist-comportement"></a>
### Comportement

- Les lancements en cours et en pause sont pris en compte ; ceux complétés et ayant reçu une demande d’annulation sont exclus. Un script en cours d'exécution prend généralement en compte lui-même. Le simple chargement de l'onglet IDE n'est pas considéré comme un lancement.
- Les index sont les positions actuelles dans l'ordre de démarrage. Le démarrage/arrêt des scripts peut changer de position. Différents appels ne forment pas un instantané atomique commun ; relisez la liste avant la prochaine commande de contrôle.
- GetScriptsList donne les indices, GetScriptsCount la quantité, GetScriptState le code à trois états. Ne remplacez pas l'un par l'autre et ne traitez pas tout résultat non nul comme la valeur de true.
- Il n'y a pas d'arguments. Passez chaque numéro au getter correspondant du nom, du chemin ou de l'état. Le tableau résultant est un instantané distinct ; le changer ne contrôle pas les scripts.

<a name="entry-api-uo-getscriptslist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getscriptslist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetScriptsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getscriptslist-1-premier-appel-et-résultat---script-direct"></a>
#### 1. Premier appel et résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Exécutez le script C# donné. Le nombre 0, là où il est passé, désigne l'index ; les parenthèses vides signifient aucun argument. Le texte Print est uniquement un exemple de message.
- Il n'y a pas d'arguments. Passez chaque numéro au getter correspondant du nom, du chemin ou de l'état. Le tableau résultant est un instantané distinct ; le changer ne contrôle pas les scripts.
- Tableau d'int : indices 0..N-1 ou un tableau vide. Les éléments sont des nombres, pas des noms ou des entrées de texte.

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

<a name="entry-api-uo-getscriptslist-2-utilisation-dans-une-boucle-ou-une-condition---fonction-script"></a>
#### 2. Utilisation dans une boucle ou une condition - fonction script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un exemple spécifique de partage de commandes. L'indexation des tableaux commence à zéro ; Veuillez vérifier la longueur avant manipulation. UO.Wait(250), là où il est utilisé, attend 250 millisecondes.
- Il n'y a pas d'arguments. Passez chaque numéro au getter correspondant du nom, du chemin ou de l'état. Le tableau résultant est un instantané distinct ; le changer ne contrôle pas les scripts.
- Tableau d'int : indices 0..N-1 ou un tableau vide. Les éléments sont des nombres, pas des noms ou des entrées de texte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptslist-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sous Main se trouve la fonction entière. Ses paramètres et son résultat sont expliqués séparément de la commande API qu'il appelle.
- FindNamedScript parcourt les index actuels et renvoie la première correspondance exacte du nom d'affichage ou -1. Les noms peuvent être répétés, les index peuvent être déplacés ultérieurement.
- Tableau d'int : indices 0..N-1 ou un tableau vide. Les éléments sont des nombres, pas des noms ou des entrées de texte.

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
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptslist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getscriptslist-uogetscriptslist--uogetscriptslist"></a>
#### `UO.GetScriptsList()` — `UO.GetScriptsList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-29d518509a5bdef2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](FR-Runtime-Helpers-8#helper-81fff8c572040f2d): `bridge.GetScriptsList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getserial"></a>

[Українська](UO-Commands-16#entry-api-uo-getserial) · [Русский](RU-UO-Commands-16#entry-api-uo-getserial) · [English](EN-UO-Commands-12#entry-api-uo-getserial) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getserial) · [Français](FR-UO-Commands-13#entry-api-uo-getserial) · [Italiano](IT-UO-Commands-13#entry-api-uo-getserial) · [Español](ES-UO-Commands-13#entry-api-uo-getserial) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getserial) · [日本語](JA-UO-Commands-14#entry-api-uo-getserial) · [한국어](KO-UO-Commands-13#entry-api-uo-getserial)

<a name="entry-api-uo-getserial-uogetserial"></a>
## UO.GetSerial

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getserial-signatures-c"></a>
### Signatures C

```csharp
string UO.GetSerial();
string UO.GetSerial(object? id);
```

Résout le nom de l'objet en son serial et formate serial sous forme de chaîne hexadécimale.

<a name="entry-api-uo-getserial-paramètres"></a>
### Paramètres

- `id` - Chaîne facultative : alias standard, nom AddObject ou texte numérique (décimal/hex). Sans argument, le serial du caractère actuel est utilisé.

<a name="entry-api-uo-getserial-valeur-de-retour"></a>
### Valeur de retour

string de la forme "0x40001234" est un objet serial/ID unique, huit chiffres hexadécimaux après 0x. Le nom non résolu donne "0x00000000". Ce n'est pas type. Le texte numérique est formaté même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.

<a name="entry-api-uo-getserial-comportement"></a>
### Comportement

- Les noms d'alias sont lus à partir de l'état actuel du script/client. La chaîne enregistrée serial ne change pas automatiquement si l'alias pointe ensuite vers un objet différent.

<a name="entry-api-uo-getserial-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getserial-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getserial-1-obtenez-id-de-votre-personnage---script-direct"></a>
#### 1. Obtenez ID de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre, self est sélectionné.
- serial — chaîne hexadécimale. La valeur 0x00000000 signifie aucun caractère serial.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="entry-api-uo-getserial-2-utiliser-en-toute-sécurité-le-nom-de-famille-sélectionné---fonction-de-script"></a>
#### 2. Utiliser en toute sécurité le nom de famille sélectionné - Fonction de script

**Paramètres et déroulement de l’exécution :**

- id="lasttarget" se résout en serial dernière cible.
- Exists vérifie l'existence d'un objet, GetName lit son nom connu du client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getserial-3-comparer-les-représentations-numériques---classe-de-script"></a>
#### 3. Comparer les représentations numériques - Classe de script

**Paramètres et déroulement de l’exécution :**

- id est une chaîne avec le nombre décimal serial 1073746484.
- Le résultat 0x40001234 montre le formatage. Ceci est un exemple de nombre, il ne crée pas d'objet et ne garantit pas son existence.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getserial-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getserial-uogetserial--uogetserial"></a>
#### `UO.GetSerial()` — `UO.GetSerial()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](FR-Runtime-Helpers-0#helper-07f22fdbc32123e6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a name="entry-api-uo-getserial-uogetserialid--uogetserialstring"></a>
#### `UO.GetSerial(id)` — `UO.GetSerial(String)`

**Paramètres:** `id` (String)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](FR-Runtime-Helpers-F#helper-f6aaa9b12f9ebb7d).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsex"></a>

[Українська](UO-Commands-16#entry-api-uo-getsex) · [Русский](RU-UO-Commands-16#entry-api-uo-getsex) · [English](EN-UO-Commands-12#entry-api-uo-getsex) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getsex) · [Français](FR-UO-Commands-13#entry-api-uo-getsex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getsex) · [Español](ES-UO-Commands-13#entry-api-uo-getsex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsex) · [日本語](JA-UO-Commands-14#entry-api-uo-getsex) · [한국어](KO-UO-Commands-13#entry-api-uo-getsex)

<a name="entry-api-uo-getsex-uogetsex"></a>
## UO.GetSex

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-getsex-signatures-c"></a>
### Signatures C

```csharp
int UO.GetSex();
```

Lit le code de sexe et de race à partir du modèle client.

<a name="entry-api-uo-getsex-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-getsex-valeur-de-retour"></a>
### Valeur de retour

int - code compatible : 0=humain mâle, 1=humaine femelle, 2=elfe mâle, 3=elfe femelle, 4=gargouille mâle, 5=gargouille femelle. Sans personnage également 0, alors vérifiez Exists(self) pour la disponibilité. Ce n'est pas une simple femelle bool.

<a name="entry-api-uo-getsex-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getsex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-getsex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getsex-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. Le sexe et le code de race sont stockés en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(value));
```

<a name="entry-api-uo-getsex-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. Le sexe et le code de race sont utilisés dans le calcul ou la condition indiquée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetSex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsex-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement est comparé : sexe et code racial. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.GetSex();
        await Delay(1000);
        var after = UO.GetSex();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-getsex-uogetsex--uogetsex"></a>
#### `UO.GetSex()` — `UO.GetSex()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetSex]`](FR-Runtime-Helpers-9#helper-9df7e57821925d77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](FR-Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Sex
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


