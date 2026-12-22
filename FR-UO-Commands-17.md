# Commandes UO 17

<a name="entry-api-uo-int2hex"></a>

[Українська](UO-Commands-19#entry-api-uo-int2hex) · [Русский](RU-UO-Commands-19#entry-api-uo-int2hex) · [English](EN-UO-Commands-15#entry-api-uo-int2hex) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int2hex) · [Français](FR-UO-Commands-17#entry-api-uo-int2hex) · [Italiano](IT-UO-Commands-16#entry-api-uo-int2hex) · [Español](ES-UO-Commands-16#entry-api-uo-int2hex) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int2hex) · [日本語](JA-UO-Commands-17#entry-api-uo-int2hex) · [한국어](KO-UO-Commands-17#entry-api-uo-int2hex)

<a name="entry-api-uo-int2hex-uoint2hex"></a>
## UO.Int2Hex

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-int2hex-signatures-c"></a>
### Signatures C

```csharp
string UO.Int2Hex(object? value);
```

Formate int sous forme de chaîne hexadécimale serial.

<a name="entry-api-uo-int2hex-paramètres"></a>
### Paramètres

- `value` - int ou texte numérique/hexadécimal ; double est tronqué à zéro avec un contrôle de débordement. L'alias de l'objet est introuvable.

<a name="entry-api-uo-int2hex-valeur-de-retour"></a>
### Valeur de retour

string "0xXXXXXXX" : huit chiffres hexadécimaux, tous 32 bits int. Une valeur négative est représentée en complément à deux.

<a name="entry-api-uo-int2hex-comportement"></a>
### Comportement

- NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.
- Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée par UO.Exists séparément.

<a name="entry-api-uo-int2hex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-int2hex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="entry-api-uo-int2hex-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Formate int sous forme de chaîne hexadécimale serial.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="entry-api-uo-int2hex-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="entry-api-uo-int2hex-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée par UO.Exists séparément.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int2hex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](FR-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-intelligence"></a>

[Українська](UO-Commands-19#entry-api-uo-intelligence) · [Русский](RU-UO-Commands-19#entry-api-uo-intelligence) · [English](EN-UO-Commands-15#entry-api-uo-intelligence) · [Deutsch](DE-UO-Commands-16#entry-api-uo-intelligence) · [Français](FR-UO-Commands-17#entry-api-uo-intelligence) · [Italiano](IT-UO-Commands-16#entry-api-uo-intelligence) · [Español](ES-UO-Commands-16#entry-api-uo-intelligence) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-intelligence) · [日本語](JA-UO-Commands-18#entry-api-uo-intelligence) · [한국어](KO-UO-Commands-17#entry-api-uo-intelligence)

<a name="entry-api-uo-intelligence-uointelligence"></a>
## UO.Intelligence

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-intelligence-signatures-c"></a>
### Signatures C

```csharp
int UO.Intelligence();
```

Lit l'intelligence actuelle (Intelligence, INT) du personnage.

<a name="entry-api-uo-intelligence-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-intelligence-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="entry-api-uo-intelligence-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Intelligence si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-intelligence-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-intelligence-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-intelligence-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-intelligence-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-intelligence-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-intelligence-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-intelligence-uointelligence--uointelligence"></a>
#### `UO.Intelligence()` — `UO.Intelligence()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`](FR-Runtime-Helpers-5#helper-5302cdcf012ea22f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](FR-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-invitetoparty"></a>

[Українська](UO-Commands-19#entry-api-uo-invitetoparty) · [Русский](RU-UO-Commands-20#entry-api-uo-invitetoparty) · [English](EN-UO-Commands-15#entry-api-uo-invitetoparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-invitetoparty) · [Français](FR-UO-Commands-17#entry-api-uo-invitetoparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-invitetoparty) · [Español](ES-UO-Commands-16#entry-api-uo-invitetoparty) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-invitetoparty) · [日本語](JA-UO-Commands-18#entry-api-uo-invitetoparty) · [한국어](KO-UO-Commands-17#entry-api-uo-invitetoparty)

<a name="entry-api-uo-invitetoparty-uoinvitetoparty"></a>
## UO.InviteToParty

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-invitetoparty-signatures-c"></a>
### Signatures C

```csharp
void UO.InviteToParty(object? objID);
```

Demande une invitation pour qu'un personnage rejoigne le groupe.

<a name="entry-api-uo-invitetoparty-paramètres"></a>
### Paramètres

- `objID` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

<a name="entry-api-uo-invitetoparty-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-invitetoparty-comportement"></a>
### Comportement

- PartyInvite place serial via _manager.QueueTarget, puis appelle RequestPartyInviteByTarget. Tout d'abord, la file d'attente de la cible est préparée, puis la demande d'invitation est envoyée.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="entry-api-uo-invitetoparty-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-invitetoparty-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.InviteToParty");
UO.InviteToParty(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-invitetoparty-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande une invitation pour qu'un personnage rejoigne le groupe.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PartyInvite place serial via _manager.QueueTarget, puis appelle RequestPartyInviteByTarget. Tout d'abord, la file d'attente de la cible est préparée, puis la demande d'invitation est envoyée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.InviteToParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-invitetoparty-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.InviteToParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-invitetoparty-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-invitetoparty-uoinvitetopartyobjid--uoinvitetopartyany"></a>
#### `UO.InviteToParty(objID)` — `UO.InviteToParty(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-5f7c0c873d001ef9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](FR-Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isactivespellability"></a>

[Українська](UO-Commands-19#entry-api-uo-isactivespellability) · [Русский](RU-UO-Commands-20#entry-api-uo-isactivespellability) · [English](EN-UO-Commands-15#entry-api-uo-isactivespellability) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isactivespellability) · [Français](FR-UO-Commands-17#entry-api-uo-isactivespellability) · [Italiano](IT-UO-Commands-16#entry-api-uo-isactivespellability) · [Español](ES-UO-Commands-16#entry-api-uo-isactivespellability) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isactivespellability) · [日本語](JA-UO-Commands-18#entry-api-uo-isactivespellability) · [한국어](KO-UO-Commands-17#entry-api-uo-isactivespellability)

<a name="entry-api-uo-isactivespellability-uoisactivespellability"></a>
## UO.IsActiveSpellAbility

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isactivespellability-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.IsActiveSpellAbility(object? spellName);
```

Vérifie si le serveur a signalé l'état actif de la capacité/du sort sélectionné. Utile avant de réactiver une capacité canalisée. Il n'allume rien, ne lance ni ne sélectionne de cible.

<a name="entry-api-uo-isactivespellability-paramètres"></a>
### Paramètres

- `spellName` - Le seul paramètre obligatoire : un nom anglais du catalogue de sorts ou l'intégralité du ID. Par exemple, « Confiance » et 402 représentent le même sort Bushido. Le cas n’est pas important ; les traits de soulignement dans le nom sont remplacés par des espaces. La droite numérique est également reconnue. Ne transmettez pas le caractère ID, le type d'objet ou le numéro de compétence.

<a name="entry-api-uo-isactivespellability-valeur-de-retour"></a>
### Valeur de retour

int : 1 - le serveur a signalé l'état actif de ce ID ; 0 - il n'existe actuellement aucun état actif de ce type. Dans C# vérifiez le résultat numérique : if (UO.IsActiveSpellAbility(402) != 0) { ... }. Il s'agit d'un signe logique, pas du numéro, de l'heure ou du résultat du dernier lancer. Nom inconnu, ID en dehors de 1…65535 et aucun état résultant donne également 0.

<a name="entry-api-uo-isactivespellability-comportement"></a>
### Comportement

- La liste met à jour le package serveur 0xBF/0x25 : l'activation ajoute ID, la désactivation le supprime. Fonctionne sans fenêtre graphique et sans bouton orthographique à l'écran. La fermeture d'une fenêtre enregistre l'état ; rompre la connexion l'efface. Répondre 0 ne prouve pas que le personnage est incapable de lancer le sort. Le serveur doit envoyer ce statut ; Ce n’est pas une vérification universelle pour tous les buffs. Pour les soins/rappels instantanés, un tel exemple ne confirme pas un lancer réussi. La durée du sort, le mana restant, la disponibilité et le succès ne sont pas déterminés par cette commande.

<a name="entry-api-uo-isactivespellability-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isactivespellability-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.IsActiveSpellAbility(402);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isactivespellability-1-vérification-de-létat-à-laide-de-id---script-direct"></a>
#### 1. Vérification de l'état à l'aide de ID - script direct

**Paramètres et déroulement de l’exécution :**

- 402 - ID Confiance. La variable active contient soit 1, soit 0 ; true équivaut ici à 1. Le message décrit l'état reçu, et non le résultat de la tentative de diffusion.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-2-ne-pas-répéter-la-capacité-active--fonction-de-script"></a>
#### 2. Ne pas répéter la capacité active – Fonction de script

**Paramètres et déroulement de l’exécution :**

- "Confiance" - le même ID 402. Cast n'accepte que le nom. La demande est envoyée une fois s'il n'y a pas de statut actif ; cela ne garantit pas le succès sur le serveur. N'exécutez pas cet extrait dans une boucle rapide ; la réponse du serveur peut être retardée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isactivespellability-3-en-attente-dun-accusé-de-réception-avec-limite---classe-de-script"></a>
#### 3. En attente d'un accusé de réception avec limite - Classe de script

**Paramètres et déroulement de l’exécution :**

- épeler - nom ou ID ; attendu — true pour allumer, false pour éteindre ; timeoutMs — limite d'attente en millisecondes. Main attend jusqu'à 500 ms avec des vérifications toutes les 25 ms et ne lance rien. La fonction renvoie true s'il y a une correspondance, sinon false. Il s’agit là d’une attente limitée d’un État local, et non d’une preuve de la raison de son changement ; le temps réel peut augmenter si le script est en pause ou en charge.

<a name="entry-api-uo-isactivespellability-sorts--sorts"></a>
### Sorts / Sorts

[Sorts/Sorts](FR-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isactivespellability-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isactivespellability-uoisactivespellabilityspellname--uoisactivespellabilityany"></a>
#### `UO.IsActiveSpellAbility(spellName)` — `UO.IsActiveSpellAbility(Any)`

**Paramètres:** `spellName` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a0ef094f08888bdb).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](FR-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](FR-Runtime-Helpers-4#helper-44f3cc04fa63cc80): `bridge.IsActiveSpell(spellId.Value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isactivespellability":

                {

                    int? spellId = arguments[0].Kind == InjectionValueKind.String

                        ? ConvertSpellName(Text(0).Replace('_', ' '))

                        : (int?)Arg(0);

                    return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isalive"></a>

[Українська](UO-Commands-19#entry-api-uo-isalive) · [Русский](RU-UO-Commands-20#entry-api-uo-isalive) · [English](EN-UO-Commands-15#entry-api-uo-isalive) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isalive) · [Français](FR-UO-Commands-17#entry-api-uo-isalive) · [Italiano](IT-UO-Commands-16#entry-api-uo-isalive) · [Español](ES-UO-Commands-16#entry-api-uo-isalive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isalive) · [日本語](JA-UO-Commands-18#entry-api-uo-isalive) · [한국어](KO-UO-Commands-17#entry-api-uo-isalive)

<a name="entry-api-uo-isalive-uoisalive"></a>
## UO.IsAlive

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isalive-signatures-c"></a>
### Signatures C

```csharp
int UO.IsAlive();
int UO.IsAlive(object? value);
```

Vérifie la présence d'un objet sans signe de mort.

<a name="entry-api-uo-isalive-paramètres"></a>
### Paramètres

- `value` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-isalive-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - le serial positif existe et n'est pas marqué comme mort. Le fameux item donne aussi 1 : ce n'est pas le filtre mobile. Un objet mort/manquant donne 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isalive-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-isalive-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isalive-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsAlive();
UO.Print("IsAlive: " + Convert.ToString(result));
```

<a name="entry-api-uo-isalive-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.IsAlive();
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

<a name="entry-api-uo-isalive-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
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
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isalive-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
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
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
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
<a name="entry-api-uo-isalive-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isalive-uoisalive--uoisalive"></a>
#### `UO.IsAlive()` — `UO.IsAlive()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](FR-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-D#helper-d27c0376e06b53de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](FR-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](FR-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isalive-uoisalivevalue--uoisaliveany"></a>
#### `UO.IsAlive(value)` — `UO.IsAlive(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsAlive]`](FR-Runtime-Helpers-B#helper-ba55d768f289fa3b).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-F#helper-f87b1785b761fc95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](FR-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](FR-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iscontainer"></a>

[Українська](UO-Commands-20#entry-api-uo-iscontainer) · [Русский](RU-UO-Commands-20#entry-api-uo-iscontainer) · [English](EN-UO-Commands-15#entry-api-uo-iscontainer) · [Deutsch](DE-UO-Commands-16#entry-api-uo-iscontainer) · [Français](FR-UO-Commands-17#entry-api-uo-iscontainer) · [Italiano](IT-UO-Commands-16#entry-api-uo-iscontainer) · [Español](ES-UO-Commands-16#entry-api-uo-iscontainer) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iscontainer) · [日本語](JA-UO-Commands-18#entry-api-uo-iscontainer) · [한국어](KO-UO-Commands-17#entry-api-uo-iscontainer)

<a name="entry-api-uo-iscontainer-uoiscontainer"></a>
## UO.IsContainer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-iscontainer-signatures-c"></a>
### Signatures C

```csharp
int UO.IsContainer(object? objID);
```

Vérifie l'indicateur Conteneur dans les données de tuile du type graphique de l'élément chargé.

<a name="entry-api-uo-iscontainer-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="entry-api-uo-iscontainer-valeur-de-retour"></a>
### Valeur de retour

int 1 - un élément connu a un attribut de conteneur dans ses données graphic. int 0 - il n'y a pas de signe de ce type, l'objet est mobile, inconnu ou supprimé. Il ne s'agit pas du nombre d'objets contenus dans le conteneur, ni du signe d'une décharge ouverte, ni d'une confirmation de l'accès au contenu.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-iscontainer-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.

<a name="entry-api-uo-iscontainer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-iscontainer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-iscontainer-1-vérifier-le-dernier-élément-utilisé---script-direct"></a>
#### 1. Vérifier le dernier élément utilisé - script direct

**Paramètres et déroulement de l’exécution :**

- item est le serial de l'objet lastobject, pas son type.
- La commande lit uniquement l'attribut du conteneur et ne l'ouvre pas.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-2-sélectionnez-le-conteneur-avant-la-recherche---fonction-de-script"></a>
#### 2. Sélectionnez le conteneur avant la recherche - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le sac doit être sélectionné à l'avance et son contenu doit être connu du client.
- FindType reçoit de l'or type, n'importe quel conteneur hue et serial. Un résultat vide ne prouve pas que le conteneur du serveur est vide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iscontainer-3-vérifier-séparément-la-présence-et-la-classification---classe-de-scénario"></a>
#### 3. Vérifier séparément la présence et la classification - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Exists et IsContainer répondent à des questions différentes sur le même serial.
- Si les données des tuiles ne conviennent pas ou ne sont pas encore disponibles, la classification peut différer de celle attendue ; ne l'utilisez pas pour vérifier les droits de la poitrine.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iscontainer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f9cab30a51909ffd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](FR-Runtime-Helpers-8#helper-88b67d2b832dbfba): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isdead"></a>

[Українська](UO-Commands-20#entry-api-uo-isdead) · [Русский](RU-UO-Commands-20#entry-api-uo-isdead) · [English](EN-UO-Commands-15#entry-api-uo-isdead) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isdead) · [Français](FR-UO-Commands-17#entry-api-uo-isdead) · [Italiano](IT-UO-Commands-16#entry-api-uo-isdead) · [Español](ES-UO-Commands-16#entry-api-uo-isdead) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isdead) · [日本語](JA-UO-Commands-18#entry-api-uo-isdead) · [한국어](KO-UO-Commands-17#entry-api-uo-isdead)

<a name="entry-api-uo-isdead-uoisdead"></a>
## UO.IsDead

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isdead-signatures-c"></a>
### Signatures C

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? objID);
```

Vérifie la mort du personnage.

<a name="entry-api-uo-isdead-paramètres"></a>
### Paramètres

- `objID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-isdead-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsDead, 0 n'a aucun signe ou mobile est absent. HP=0 en soi ne signifie pas la mort.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isdead-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-isdead-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isdead-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsDead();
UO.Print("IsDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-isdead-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.IsDead();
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

<a name="entry-api-uo-isdead-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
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
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isdead-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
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
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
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
<a name="entry-api-uo-isdead-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isdead-uoisdead--uoisdead"></a>
#### `UO.IsDead()` — `UO.IsDead()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsDead]`](FR-Runtime-Helpers-9#helper-96941adfa07041f7).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-D#helper-ded22418210aa33d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isdead-uoisdeadobjid--uoisdeadany"></a>
#### `UO.IsDead(objID)` — `UO.IsDead(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a5b0db07c0e3ce69).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](FR-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](FR-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isdead": return new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfemale"></a>

[Українська](UO-Commands-20#entry-api-uo-isfemale) · [Русский](RU-UO-Commands-20#entry-api-uo-isfemale) · [English](EN-UO-Commands-15#entry-api-uo-isfemale) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfemale) · [Français](FR-UO-Commands-17#entry-api-uo-isfemale) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfemale) · [Español](ES-UO-Commands-16#entry-api-uo-isfemale) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfemale) · [日本語](JA-UO-Commands-18#entry-api-uo-isfemale) · [한국어](KO-UO-Commands-17#entry-api-uo-isfemale)

<a name="entry-api-uo-isfemale-uoisfemale"></a>
## UO.IsFemale

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isfemale-signatures-c"></a>
### Signatures C

```csharp
int UO.IsFemale(object? objID);
```

Vérifie le signe du sexe féminin mobile.

<a name="entry-api-uo-isfemale-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="entry-api-uo-isfemale-valeur-de-retour"></a>
### Valeur de retour

int 1 — le mobile chargé a l'attribut IsFemale. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isfemale-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

<a name="entry-api-uo-isfemale-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isfemale-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsFemale("self");
UO.Print("IsFemale: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfemale-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfemale-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ IsFemale. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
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

<a name="entry-api-uo-isfemale-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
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
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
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
<a name="entry-api-uo-isfemale-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isfemale-uoisfemaleobjid--uoisfemaleany"></a>
#### `UO.IsFemale(objID)` — `UO.IsFemale(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1b6cddb396f31ce2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`](FR-Runtime-Helpers-E#helper-e2579705171399fd): `bridge.IsFemale(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isflying"></a>

[Українська](UO-Commands-20#entry-api-uo-isflying) · [Русский](RU-UO-Commands-20#entry-api-uo-isflying) · [English](EN-UO-Commands-15#entry-api-uo-isflying) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isflying) · [Français](FR-UO-Commands-17#entry-api-uo-isflying) · [Italiano](IT-UO-Commands-16#entry-api-uo-isflying) · [Español](ES-UO-Commands-16#entry-api-uo-isflying) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isflying) · [日本語](JA-UO-Commands-18#entry-api-uo-isflying) · [한국어](KO-UO-Commands-17#entry-api-uo-isflying)

<a name="entry-api-uo-isflying-uoisflying"></a>
## UO.IsFlying

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isflying-signatures-c"></a>
### Signatures C

```csharp
int UO.IsFlying();
int UO.IsFlying(object? value);
```

Vérifie si le personnage vole actuellement. Ceci est généralement nécessaire pour Gargoyle : par exemple, avant de démarrer un itinéraire ou avant de demander l'autorisation d'un vol. Répond à la question « Mon personnage vole-t-il maintenant ? » sans argument. La commande lit uniquement l'état : elle ne permet pas de voler, d'atterrir ou de déplacer le personnage.

<a name="entry-api-uo-isflying-paramètres"></a>
### Paramètres

- `value` - Caractère serial facultatif : nombre, chaîne hexadécimale, self, lasttarget ou nom stocké via UO.AddObject. Sans argument, votre personnage est utilisé. Il s'agit de ID du mobile spécifique, pas de graphic/type et non de la coordonnée de Z. Un nom inconnu, un mobile manquant/supprimé ou un élément donne 0.

<a name="entry-api-uo-isflying-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsFlying, 0 n'a pas d'indicateur ou mobile est manquant. L'altitude Z en elle-même ne signifie pas un vol.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isflying-comportement"></a>
### Comportement

- La principale application du jeu est le vol de Gargoyle. Cependant, le getter ne vérifie pas la course : dans ce client, il lit le bit 0x04 du mobile avec la version de protocole 7.0.0.0 et plus récente. Sur l'ancien protocole, il renvoie 0. Se tenir sur un toit, un Z élevé, des animations d'ailes ou la course de gargouilles elle-même ne sont pas des preuves de vol activées.
- Il existe un UO.ToggleFly() distinct pour changer d'état : il envoie une demande de commutation plutôt qu'une commande "allumer". Si vous êtes déjà en vol, un appel répété demande l'atterrissage. Le serveur peut échouer ; après y avoir été invité, relisez Flying avec une attente limitée. false est également possible sans personnage/données disponibles, alors vérifiez Connected avant de jouer l'action.
- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-isflying-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isflying-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsFlying();
UO.Print("IsFlying: " + Convert.ToString(result));
```

<a name="entry-api-uo-isflying-1-vérifier-le-mode-avant-la-prochaine-étape-de-script---script-direct"></a>
#### 1. Vérifier le mode avant la prochaine étape de script - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. true est égal à 1, false est égal à 0 ; si UO.Flying() { ... } est acceptable. Cet exemple ne change rien.

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isflying-2-vérifier-le-caractère-précédemment-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le caractère précédemment sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- ReadState(obj) prend serial/alias et renvoie l'état. La définition complète est ci-dessous ; l'absence d'objet est traitée avant la lecture. Le caractère de quelqu'un d'autre est également vérifié par rapport aux données déjà reçues par le client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isflying-3-demandez-un-vol-une-fois-et-attendez-le-résultat---classe-de-scénario"></a>
#### 3. Demandez un vol une fois et attendez le résultat - classe de scénario

**Paramètres et déroulement de l’exécution :**

- L'exemple concerne votre Gargouille sur un serveur prenant en charge le vol. EnsureFlight(timeoutMs) renvoie 1/true si un vol est observé, sinon 0/false. 2000 — limite d'attente en millisecondes ; vérifie toutes les 50 ms. Si vous êtes déjà en vol, ToggleFly n'est pas appelé. Au maximum une demande est envoyée, puis l'état de la réponse est vérifié. Le délai de pause/planification du script peut augmenter le temps réel.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isflying-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isflying-uoisflying--uoisflying"></a>
#### `UO.IsFlying()` — `UO.IsFlying()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](FR-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-3#helper-3e35189ea9b694e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](FR-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isflying-uoisflyingvalue--uoisflyingany"></a>
#### `UO.IsFlying(value)` — `UO.IsFlying(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`](FR-Runtime-Helpers-E#helper-eae99420bc1ba841).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-D#helper-d63df6285de649f8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](FR-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isfrozen"></a>

[Українська](UO-Commands-20#entry-api-uo-isfrozen) · [Русский](RU-UO-Commands-20#entry-api-uo-isfrozen) · [English](EN-UO-Commands-15#entry-api-uo-isfrozen) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isfrozen) · [Français](FR-UO-Commands-17#entry-api-uo-isfrozen) · [Italiano](IT-UO-Commands-16#entry-api-uo-isfrozen) · [Español](ES-UO-Commands-16#entry-api-uo-isfrozen) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isfrozen) · [日本語](JA-UO-Commands-18#entry-api-uo-isfrozen) · [한국어](KO-UO-Commands-17#entry-api-uo-isfrozen)

<a name="entry-api-uo-isfrozen-uoisfrozen"></a>
## UO.IsFrozen

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isfrozen-signatures-c"></a>
### Signatures C

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? value);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="entry-api-uo-isfrozen-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="entry-api-uo-isfrozen-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="entry-api-uo-isfrozen-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="entry-api-uo-isfrozen-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isfrozen-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsFrozen();
UO.Print("IsFrozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-isfrozen-1-testez-vous-via-true---script-direct"></a>
#### 1. Testez-vous via true - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides sélectionnent self. state stocke un instantané du drapeau ; true est la constante numérique 1.
- Un résultat de false n'exclut pas un mur, un manque d'endurance ou toute autre raison d'arrêt.

```csharp
var state = UO.IsFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isfrozen-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
#### 3. Attente limitée pour la levée de la paralysie - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 100 ms. Chaque appel sans argument lit à nouveau self.
- Après le cycle, la présence de self est vérifiée séparément. Il s'agit d'une observation pendant environ une seconde plus l'exécution des commandes, et non d'une suppression garantie de la paralysie.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isfrozen-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isfrozen-uoisfrozen--uoisfrozen"></a>
#### `UO.IsFrozen()` — `UO.IsFrozen()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](FR-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-D#helper-d7ddb55b1954e5a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isfrozen-uoisfrozenvalue--uoisfrozenany"></a>
#### `UO.IsFrozen(value)` — `UO.IsFrozen(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFrozen]`](FR-Runtime-Helpers-5#helper-53f9b1237827b20e).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-2#helper-20411d1e34bf6bde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgump"></a>

[Українська](UO-Commands-20#entry-api-uo-isgump) · [Русский](RU-UO-Commands-20#entry-api-uo-isgump) · [English](EN-UO-Commands-15#entry-api-uo-isgump) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgump) · [Français](FR-UO-Commands-17#entry-api-uo-isgump) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgump) · [Español](ES-UO-Commands-16#entry-api-uo-isgump) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgump) · [日本語](JA-UO-Commands-18#entry-api-uo-isgump) · [한국어](KO-UO-Commands-17#entry-api-uo-isgump)

<a name="entry-api-uo-isgump-uoisgump"></a>
## UO.IsGump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isgump-signatures-c"></a>
### Signatures C

```csharp
int UO.IsGump();
```

Vérifie s'il existe au moins un serveur Gump actif.

<a name="entry-api-uo-isgump-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-isgump-valeur-de-retour"></a>
### Valeur de retour

int — 1, si la liste n'est pas vide ; 0 si vide. C'est un signe de disponibilité, pas le nombre de fenêtres.

<a name="entry-api-uo-isgump-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

<a name="entry-api-uo-isgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgump-1-lecture-conditionnelle--script-direct"></a>
#### 1. Lecture conditionnelle – Script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. GetGumpInfo(0) lit le premier élément et peut renvoyer un tableau vide si la fenêtre a déjà été fermée.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgump-2-distinguer-quantité-et-présence---fonction-script"></a>
#### 2. Distinguer quantité et présence - fonction script

**Paramètres et déroulement de l’exécution :**

- Avec trois fenêtres stables présentes=1, count=3.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="entry-api-uo-isgump-3-attente-limitée---classe-de-script"></a>
#### 3. Attente limitée - Classe de script

**Paramètres et déroulement de l’exécution :**

- N'attendez pas plus d'environ 3000 ms, vérifiez toutes les 50 ms. Le cadeau final montre l'état après l'attente.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isgump-uoisgump--uoisgump"></a>
#### `UO.IsGump()` — `UO.IsGump()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1cbb65a27becb975).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](FR-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isgumpcanbeclosed"></a>

[Українська](UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [Русский](RU-UO-Commands-20#entry-api-uo-isgumpcanbeclosed) · [English](EN-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Français](FR-UO-Commands-17#entry-api-uo-isgumpcanbeclosed) · [Italiano](IT-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [Español](ES-UO-Commands-16#entry-api-uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) · [日本語](JA-UO-Commands-18#entry-api-uo-isgumpcanbeclosed) · [한국어](KO-UO-Commands-17#entry-api-uo-isgumpcanbeclosed)

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isgumpcanbeclosed-signatures-c"></a>
### Signatures C

```csharp
int UO.IsGumpCanBeClosed(object? gumpIndex);
```

Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.

<a name="entry-api-uo-isgumpcanbeclosed-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

<a name="entry-api-uo-isgumpcanbeclosed-valeur-de-retour"></a>
### Valeur de retour

int — 1, si la fenêtre existe et CanCloseWithRightClick est activée ; sinon 0. Ceci n’est pas dû à la fermeture ou à la présence d’un bouton Annuler.

<a name="entry-api-uo-isgumpcanbeclosed-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- NoClose interdit CloseSimpleGump ; la possibilité d'envoyer ButtonID au serveur est une action distincte.

<a name="entry-api-uo-isgumpcanbeclosed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isgumpcanbeclosed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isgumpcanbeclosed-1-clôture-conditionnelle---script-direct"></a>
#### 1. Clôture conditionnelle - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. La vérification et la clôture sont des défis différents ; l'indice peut changer entre eux.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-2-afficher-la-désactivation-de-la-fermeture---fonction-de-script"></a>
#### 2. Afficher la désactivation de la fermeture - Fonction de script

**Paramètres et déroulement de l’exécution :**

- closesable=0 sur une fenêtre existante signifie que la fenêtre ne peut pas être fermée, pas l'absence de la fenêtre.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isgumpcanbeclosed-3-index-non-valide---classe-de-script"></a>
#### 3. Index non valide - classe de script

**Paramètres et déroulement de l’exécution :**

- -1 n'est pas valide pour cette commande d'index et donne 0 ; Ce n'est pas la dernière sélection de fenêtre.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isgumpcanbeclosed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isgumpcanbeclosed-uoisgumpcanbeclosedgumpindex--uoisgumpcanbeclosedany"></a>
#### `UO.IsGumpCanBeClosed(gumpIndex)` — `UO.IsGumpCanBeClosed(Any)`

**Paramètres:** `gumpIndex` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-0852acc1d32907ac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](FR-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ishidden"></a>

[Українська](UO-Commands-20#entry-api-uo-ishidden) · [Русский](RU-UO-Commands-20#entry-api-uo-ishidden) · [English](EN-UO-Commands-15#entry-api-uo-ishidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ishidden) · [Français](FR-UO-Commands-17#entry-api-uo-ishidden) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishidden) · [Español](ES-UO-Commands-16#entry-api-uo-ishidden) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishidden) · [日本語](JA-UO-Commands-18#entry-api-uo-ishidden) · [한국어](KO-UO-Commands-17#entry-api-uo-ishidden)

<a name="entry-api-uo-ishidden-uoishidden"></a>
## UO.IsHidden

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ishidden-signatures-c"></a>
### Signatures C

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? objID);
```

Teste la furtivité du personnage.

<a name="entry-api-uo-ishidden-paramètres"></a>
### Paramètres

- `objID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-ishidden-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsHidden, 0 n'a pas d'indicateur ou mobile est manquant. Il s'agit d'un drapeau de serveur, pas d'une visibilité derrière un mur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-ishidden-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-ishidden-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ishidden-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsHidden();
UO.Print("IsHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishidden-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.IsHidden();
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

<a name="entry-api-uo-ishidden-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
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
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishidden-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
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
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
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
<a name="entry-api-uo-ishidden-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ishidden-uoishidden--uoishidden"></a>
#### `UO.IsHidden()` — `UO.IsHidden()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`](FR-Runtime-Helpers-4#helper-4469d9c3922925cf).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-7#helper-7cd04e3477019c82).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-ishidden-uoishiddenobjid--uoishiddenany"></a>
#### `UO.IsHidden(objID)` — `UO.IsHidden(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e5c948ce33aa8324).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ishouse"></a>

[Українська](UO-Commands-20#entry-api-uo-ishouse) · [Русский](RU-UO-Commands-20#entry-api-uo-ishouse) · [English](EN-UO-Commands-16#entry-api-uo-ishouse) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ishouse) · [Français](FR-UO-Commands-17#entry-api-uo-ishouse) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishouse) · [Español](ES-UO-Commands-16#entry-api-uo-ishouse) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishouse) · [日本語](JA-UO-Commands-18#entry-api-uo-ishouse) · [한국어](KO-UO-Commands-17#entry-api-uo-ishouse)

<a name="entry-api-uo-ishouse-uoishouse"></a>
## UO.IsHouse

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ishouse-signatures-c"></a>
### Signatures C

```csharp
int UO.IsHouse(object? objID);
```

Vérifie le drapeau multi pour un objet chargé : une maison, un navire ou une autre structure multi-tuiles.

<a name="entry-api-uo-ishouse-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="entry-api-uo-ishouse-valeur-de-retour"></a>
### Valeur de retour

int 1 : un élément avec l'attribut IsMulti. int 0 - élément régulier, objet mobile, inconnu ou distant. Le nom ne limite pas le résultat aux maisons : un navire peut aussi donner 1. L'équipe ne rend pas le propriétaire de la maison, la région ou la zone.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-ishouse-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.

<a name="entry-api-uo-ishouse-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ishouse-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishouse-1-vérifiez-le-design-sélectionné---script-direct"></a>
#### 1. Vérifiez le design sélectionné - script direct

**Paramètres et déroulement de l’exécution :**

- la cible doit contenir le serial du multi-objet, pas le graphic du mur individuel.
- 1 signifie classe multi ; Cela ne prouve pas que la structure soit un immeuble résidentiel.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-2-séparer-le-multi-de-lélément-régulier---fonction-de-script"></a>
#### 2. Séparer le multi de l'élément régulier - fonction de script

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, la présence est vérifiée, puis le mobile est exclu.
- Un zéro sans Exists pourrait signifier aucun objet, plutôt qu'un objet ordinaire.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-3-ne-pas-confondre-la-position-du-personnage-avec-lobjet-maison---classe-scénario"></a>
#### 3. Ne pas confondre la position du personnage avec l'objet maison - classe scénario

**Paramètres et déroulement de l’exécution :**

- self est mobile, donc le premier résultat est 0 même à l'intérieur de la maison.
- Pour tester une construction, transmettez son propre serial ; l'équipe ne cherche pas une maison autour du personnage.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ishouse-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](FR-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isminetile"></a>

[Українська](UO-Commands-20#entry-api-uo-isminetile) · [Русский](RU-UO-Commands-20#entry-api-uo-isminetile) · [English](EN-UO-Commands-16#entry-api-uo-isminetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isminetile) · [Français](FR-UO-Commands-17#entry-api-uo-isminetile) · [Italiano](IT-UO-Commands-16#entry-api-uo-isminetile) · [Español](ES-UO-Commands-16#entry-api-uo-isminetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isminetile) · [日本語](JA-UO-Commands-18#entry-api-uo-isminetile) · [한국어](KO-UO-Commands-17#entry-api-uo-isminetile)

<a name="entry-api-uo-isminetile-uoisminetile"></a>
## UO.IsMineTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isminetile-signatures-c"></a>
### Signatures C

```csharp
int UO.IsMineTile(object? x, object? y);
```

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

<a name="entry-api-uo-isminetile-paramètres"></a>
### Paramètres

- `x` — int X cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — int Y cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

<a name="entry-api-uo-isminetile-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'y a pas d'objet de ce type ou la cellule/carte est inaccessible.

<a name="entry-api-uo-isminetile-comportement"></a>
### Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Statique/Multi avec StaticFilters.IsRock ou un nom contenant une grotte, une montagne ou un rocher, insensible à la casse.
- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

<a name="entry-api-uo-isminetile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isminetile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-isminetile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-isminetile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsMineTile : Statique/Multi avec StaticFilters.IsRock ou un nom contenant une grotte, une montagne ou un rocher, insensible à la casse.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isminetile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isminetile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**Paramètres:** `x` (Any), `y` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](FR-Runtime-Helpers-3#helper-3488b2e2badf1f09).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](FR-Runtime-Helpers-5#helper-51970045b9265b56): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ismovable"></a>

[Українська](UO-Commands-20#entry-api-uo-ismovable) · [Русский](RU-UO-Commands-20#entry-api-uo-ismovable) · [English](EN-UO-Commands-16#entry-api-uo-ismovable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ismovable) · [Français](FR-UO-Commands-17#entry-api-uo-ismovable) · [Italiano](IT-UO-Commands-16#entry-api-uo-ismovable) · [Español](ES-UO-Commands-17#entry-api-uo-ismovable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ismovable) · [日本語](JA-UO-Commands-18#entry-api-uo-ismovable) · [한국어](KO-UO-Commands-17#entry-api-uo-ismovable)

<a name="entry-api-uo-ismovable-uoismovable"></a>
## UO.IsMovable

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ismovable-signatures-c"></a>
### Signatures C

```csharp
int UO.IsMovable(object? objID);
```

Vérifie les signes locaux de portabilité d'un élément connu à l'aide des règles de sélection Classic UO.

<a name="entry-api-uo-ismovable-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="entry-api-uo-ismovable-valeur-de-retour"></a>
### Valeur de retour

int 1 - l'article n'est pas retiré, ni multi, et n'est pas bloqué par la règle locale de poids/mobile pour les objets au sol. int 0 - mobile, multi, objet inconnu/supprimé ou objet bloqué au sol. 1 ne garantit pas un Drag/MoveItem réussi : la plage, l'accès, l'état du curseur et la décision finale du serveur sont vérifiés séparément.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-ismovable-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Au sol, un élément est considéré comme verrouillé lorsque le poids de sa saisie de données de tuile est supérieur à 90 et que le drapeau du serveur mobile est manquant. Les poids 90 et inférieurs ne nécessitent pas ce drapeau.
- A l’intérieur d’un conteneur, la règle du blocage d’un objet au sol ne s’applique pas. Le poids des données de tuile ici est un attribut de service, pas GetQuantity ni le poids actuel du caractère.
- D'autres documents client peuvent avoir des descriptions de poids différentes. Ceci décrit la règle réelle GameActions.PickUp de ce client.

<a name="entry-api-uo-ismovable-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ismovable-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismovable-1-vérifiez-le-dernier-élément-sans-bouger---script-direct"></a>
#### 1. Vérifiez le dernier élément sans bouger - script direct

**Paramètres et déroulement de l’exécution :**

- item — serial du dernier élément utilisé. Le nombre de biens meubles n'est pas leur quantité.
- L'exemple ne récupère rien et n'envoie rien au serveur.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="entry-api-uo-ismovable-2-estimez-séparément-le-signe-et-la-distance---fonction-de-script"></a>
#### 2. Estimez séparément le signe et la distance - fonction de script

**Paramètres et déroulement de l’exécution :**

- Pour un objet au sol, GetDistance indique la portée connue du client.
- Même avec moving=1, l'élément peut être trop éloigné. Un résultat positif n'indique pas l'autorisation du serveur de transférer.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismovable-3-vérifiez-toute-la-pile-trouvée---classe-de-script"></a>
#### 3. Vérifiez toute la pile trouvée - classe de script

**Paramètres et déroulement de l’exécution :**

- FindType sélectionne un or serial de n'importe quelle couleur dans le sac à dos.
- IsMovable vérifie l'intégralité de l'élément. GetQuantity lit le nombre d'unités séparément ; le résultat IsMovable ne remplace pas ce compteur.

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
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ismovable-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ismovable-uoismovableobjid--uoismovableany"></a>
#### `UO.IsMovable(objID)` — `UO.IsMovable(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-002b01986a2e192e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](FR-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ismoving"></a>

<a name="entry-api-uo-ismoving-uoismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="entry-api-uo-ismoving-uo-ismoving-signatures-c"></a>
<a name="entry-api-uo-ismoving-signatures-c"></a>
### Signatures C

```csharp
int UO.IsMoving();
```

Lit le déplacement actuel du personnage sur la carte du client.

<a name="entry-api-uo-ismoving-uo-ismoving-paramètres"></a>
<a name="entry-api-uo-ismoving-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-ismoving-uo-ismoving-valeur-de-retour"></a>
<a name="entry-api-uo-ismoving-valeur-de-retour"></a>
### Valeur de retour

Renvoie un entier. `1` indique un pas vers une autre case. `0` indique un arrêt, une rotation sur place ou l’attente du calcul du trajet.

Dans l’éditeur de scripts, `UO.IsMoving() == 1` et `UO.IsMoving() == true` sont équivalents, tout comme `UO.IsMoving() == 0` et `UO.IsMoving() == false`.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-ismoving-uo-ismoving-comportement"></a>
<a name="entry-api-uo-ismoving-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ismoving-uo-ismoving-scripts-c-autonomes"></a>
<a name="entry-api-uo-ismoving-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ismoving-uo-ismoving-exemple-simple"></a>
<a name="entry-api-uo-ismoving-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismoving-uo-ismoving-1-vérifiez-votre-propre-état---script-direct"></a>
<a name="entry-api-uo-ismoving-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. actif — numéro 1 ou 0 ; Le texte du message sert d'exemple de traitement de branchement.
- Renvoie un entier. `1` indique un pas vers une autre case. `0` indique un arrêt, une rotation sur place ou l’attente du calcul du trajet.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-2-vérifier-la-présence-dun-personnage-est-une-fonction-du-script"></a>
<a name="entry-api-uo-ismoving-2-vérifier-la-présence-dun-personnage-est-une-fonction-du-script"></a>
#### 2. Vérifier la présence d'un personnage est une fonction du script

**Paramètres et déroulement de l’exécution :**

- La commande n'a pas d'argument objet : même après Exists(self), elle ne lit que son propre état.
- Exists(self) vérifie la charge du joueur séparément du drapeau demandé. Le monde peut changer entre les contrôles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-3-remarquez-le-changement-détat-sans-attendre-indéfiniment---classe-de-script"></a>
<a name="entry-api-uo-ismoving-3-remarquez-le-changement-détat-sans-attendre-indéfiniment---classe-de-script"></a>
#### 3. Remarquez le changement d'état sans attendre indéfiniment - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans arguments se lisent self ; UO.Wait(500) - faites une pause d'une demi-seconde.
- Deux instantanés de drapeau sont comparés. Les transitions entre les prises de vue peuvent être ignorées ; ce n'est pas un abonnement à tous les événements du serveur.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ismoving-uo-ismoving-implémentation-de-la-commande"></a>
<a name="entry-api-uo-ismoving-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ismoving-uo-ismoving-uoismoving--uoismoving"></a>
<a name="entry-api-uo-ismoving-uoismoving--uoismoving"></a>
#### `UO.IsMoving()` — `UO.IsMoving()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMoving`](FR-Runtime-Helpers-3#helper-3926f7f50155d8c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](FR-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-ismoving-uo-isrunning"></a>


<a name="entry-api-uo-isnpc-explicit"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc-explicit) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc-explicit) · [English](EN-UO-Commands-16#entry-api-uo-isnpc-explicit) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc-explicit) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc-explicit) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc-explicit)

<a name="entry-api-uo-isnpc-explicit-uoisnpc"></a>
## UO.IsNPC

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isnpc-explicit-signatures-c"></a>
### Signatures C

```csharp
int UO.IsNPC(object? objID);
```

Vérifie le mobile chargé par rapport au serial explicitement passé.

<a name="entry-api-uo-isnpc-explicit-paramètres"></a>
### Paramètres

- `objID` - Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou name AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. Seul IsNpc a également une forme sans arguments enregistrés : self est utilisé.

<a name="entry-api-uo-isnpc-explicit-valeur-de-retour"></a>
### Valeur de retour

int 1 - chargé, non supprimé mobile. int 0 - un objet inconnu serial ou un objet distant. Le nom IsNPC ne signifie pas « personnage non-joueur uniquement » : votre propre personnage et les autres joueurs donnent également 1.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isnpc-explicit-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le gestionnaire de jeu traite IsNpc et IsNPC comme des variantes du même nom ; dans le code source C#, utilisez l'orthographe exacte du formulaire public. Ce résultat ne peut pas distinguer de manière fiable le joueur de NPC ; les règles de cette distinction dépendent du serveur.

Dans C# les caractères du nom sont sensibles à la casse : UO.IsNPC nécessite un argument ; la forme UO.IsNpc() sans arguments sélectionne self. Les deux noms vérifient mobile, y compris les joueurs, plutôt que exclusivement NPC.

<a name="entry-api-uo-isnpc-explicit-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isnpc-explicit-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-explicit-1-vérifiez-serial-de-votre-propre-personnage---script-direct"></a>
#### 1. Vérifiez serial de votre propre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Cette forme C# nécessite un argument. Son propre caractère donne également 1 ; Il s'agit d'un chèque mobile, pas exclusivement NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="entry-api-uo-isnpc-explicit-2-sélectionnez-la-cible-chargée-avant-de-lire-les-coordonnées---fonction-de-script"></a>
#### 2. Sélectionnez la cible chargée avant de lire les coordonnées - fonction de script

**Paramètres et déroulement de l’exécution :**

- La série est extraite de lasttarget. Les coordonnées ne sont lues que s'il existe mobile connu du client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="entry-api-uo-isnpc-explicit-3-comparez-le-personnage-et-le-sac-à-dos--classe-de-scénario"></a>
#### 3. Comparez le personnage et le sac à dos – Classe de scénario

**Paramètres et déroulement de l’exécution :**

- Le personnage qui entre dans le monde est un mobile et le sac à dos est un objet. Le résultat se réfère au moment de la lecture locale.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-explicit-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isnpc-explicit-uoisnpcobjid--uoisnpcany"></a>
#### `UO.IsNPC(objID)` — `UO.IsNPC(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-4f9734a5644faf2e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](FR-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isnpc"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc) · [English](EN-UO-Commands-16#entry-api-uo-isnpc) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc)

<a name="entry-api-uo-isnpc-uoisnpc"></a>
## UO.IsNpc

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isnpc-signatures-c"></a>
### Signatures C

```csharp
int UO.IsNpc();
int UO.IsNpc(object? id);
int UO.IsNPC(object? objID);
```

<a name="entry-api-uo-isnpc-paramètres"></a>
### Paramètres

- `id` - Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou name AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. Seul IsNpc a également une forme sans arguments enregistrés : self est utilisé.

<a name="entry-api-uo-isnpc-valeur-de-retour"></a>
### Valeur de retour

int 1 - chargé, non supprimé mobile. int 0 - un objet inconnu serial ou un objet distant. Le nom IsNPC ne signifie pas « personnage non-joueur uniquement » : votre propre personnage et les autres joueurs donnent également 1.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isnpc-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le gestionnaire de jeu traite IsNpc et IsNPC comme des variantes du même nom ; dans le code source C#, utilisez l'orthographe exacte du formulaire public. Ce résultat ne peut pas distinguer de manière fiable le joueur de NPC ; les règles de cette distinction dépendent du serveur.

<a name="entry-api-uo-isnpc-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isnpc-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-1-testez-votre-propre-personnage---script-direct"></a>
#### 1. Testez votre propre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Le formulaire sans argument sélectionne self. Le résultat 1/0 n'est pas serial et ne distingue pas NPC du joueur.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="entry-api-uo-isnpc-2-distinguer-mobile-objet-et-cible-inconnue---fonction-de-script"></a>
#### 2. Distinguer mobile, objet et cible inconnue - fonction de script

**Paramètres et déroulement de l’exécution :**

- Présélectionnez lasttarget. Tout d'abord, le chargement de l'objet est vérifié ; le classement mobile ne définit pas son hostilité.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="entry-api-uo-isnpc-3-lire-les-hits-connus-du-client-uniquement-depuis-un-mobile---classe-de-script"></a>
#### 3. Lire les hits connus du client uniquement depuis un mobile - classe de script

**Paramètres et déroulement de l’exécution :**

- Les hits d'autres personnes peuvent être normalisés par le serveur. Le chèque ne demande pas le statut complet.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isnpc-uoisnpc--uoisnpc"></a>
#### `UO.IsNpc()` — `UO.IsNpc()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](FR-Runtime-Helpers-C#helper-cced734cec54aba1).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](FR-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcinteger"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(Integer)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](FR-Runtime-Helpers-1#helper-1c54dea33128cbd9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](FR-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcstring"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(String)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](FR-Runtime-Helpers-9#helper-98435102d41d37e9).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](FR-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isobjectexists"></a>

[Українська](UO-Commands-20#entry-api-uo-isobjectexists) · [Русский](RU-UO-Commands-20#entry-api-uo-isobjectexists) · [English](EN-UO-Commands-16#entry-api-uo-isobjectexists) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isobjectexists) · [Français](FR-UO-Commands-17#entry-api-uo-isobjectexists) · [Italiano](IT-UO-Commands-17#entry-api-uo-isobjectexists) · [Español](ES-UO-Commands-17#entry-api-uo-isobjectexists) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isobjectexists) · [日本語](JA-UO-Commands-18#entry-api-uo-isobjectexists) · [한국어](KO-UO-Commands-17#entry-api-uo-isobjectexists)

<a name="entry-api-uo-isobjectexists-uoisobjectexists"></a>
## UO.IsObjectExists

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isobjectexists-signatures-c"></a>
### Signatures C

```csharp
int UO.IsObjectExists(object? objID);
```

Vérifie la présence d'un objet non supprimé dans le monde local du client.

<a name="entry-api-uo-isobjectexists-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

<a name="entry-api-uo-isobjectexists-valeur-de-retour"></a>
### Valeur de retour

int 1 - serial se résout désormais en élément chargé ou mobile. int 0 - l'objet est inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur le serveur et donner ici 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isobjectexists-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.

<a name="entry-api-uo-isobjectexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isobjectexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-isobjectexists-1-vérifiez-si-le-sac-à-dos-est-disponible---script-direct"></a>
#### 1. Vérifiez si le sac à dos est disponible - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument backpack est un alias serial du sac à dos de votre propre personnage.
- 1 ne signifie pas que le contenu du sac à dos a déjà été entièrement reçu ou qu'il a été ouvert.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isobjectexists-2-revérifiez-lenregistrement-serial---fonction-de-script"></a>
#### 2. Revérifiez l'enregistrement serial - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke le serial spécifique. La nouvelle valeur lasttarget ne la remplacera pas.
- Après la pause 500 ms, l'objet pourrait avoir disparu de la visibilité, le contrôle est donc effectué à nouveau.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isobjectexists-3-distinguer-le-formatage-id-de-la-présence-dobjet---classe-de-script"></a>
#### 3. Distinguer le formatage ID de la présence d'objet - classe de script

**Paramètres et déroulement de l’exécution :**

- GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a pas d'objet.
- Seule la vérification suivante rapporte la présence de ce serial dans le monde local actuel.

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
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isobjectexists-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isobjectexists-uoisobjectexistsobjid--uoisobjectexistsany"></a>
#### `UO.IsObjectExists(objID)` — `UO.IsObjectExists(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-77c6b6b10f4b9960).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](FR-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isonline"></a>

[Українська](UO-Commands-20#entry-api-uo-isonline) · [Русский](RU-UO-Commands-20#entry-api-uo-isonline) · [English](EN-UO-Commands-16#entry-api-uo-isonline) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isonline) · [Français](FR-UO-Commands-17#entry-api-uo-isonline) · [Italiano](IT-UO-Commands-17#entry-api-uo-isonline) · [Español](ES-UO-Commands-17#entry-api-uo-isonline) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isonline) · [日本語](JA-UO-Commands-18#entry-api-uo-isonline) · [한국어](KO-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-isonline-uoisonline"></a>
## UO.IsOnline

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isonline-signatures-c"></a>
### Signatures C

```csharp
int UO.IsOnline();
```

Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.

<a name="entry-api-uo-isonline-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-isonline-valeur-de-retour"></a>
### Valeur de retour

int. 1 - il y a un joueur, une carte chargée et une prise de jeu active en même temps ; sinon 0. Une fenêtre client ouverte, une liste de caractères ou une connexion TCP lors de la phase de connexion ne signifie pas 1. Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isonline-comportement"></a>
### Comportement

- Il n'y a pas de paramètres : serial, type, nom du personnage et IP ne peuvent pas être transférés. UO.Online(), UO.Connected() et UO.IsOnline() vérifient la même chose. Il s'agit de l'état du propriétaire de session donné, et non d'un autre profil de gestionnaire.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

<a name="entry-api-uo-isonline-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isonline-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="entry-api-uo-isonline-1-nexécutez-pas-la-compétence-de-jeu-hors-ligne---script-direct"></a>
#### 1. N'exécutez pas la compétence de jeu hors ligne - script direct

**Paramètres et déroulement de l’exécution :**

- false est équivalent à 0. return termine Main à UseSkill. Le masquage est le seul paramètre de UseSkill, le nom de la compétence. Avec 1 le script demande uniquement d'utiliser la compétence ; le résultat dépend de l'état du personnage et du serveur.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-2-demander-une-connexion-en-labsence-de-connexion---fonction-script"></a>
#### 2. Demander une connexion en l'absence de connexion - fonction script

**Paramètres et déroulement de l’exécution :**

- La comparaison avec 0 vérifie la connexion actuelle, pas le paramètre de reconnexion automatique. Connect sans arguments utilise les paramètres enregistrés et n'attend pas la fin de la connexion. La répétition d'une commande lors d'une connexion déjà démarrée ne doit pas créer de deuxième session.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-3-attendez-que-le-monde-soit-prêt-avec-une-limite-de-temps---classe-de-scénario"></a>
#### 3. Attendez que le monde soit prêt avec une limite de temps - classe de scénario

**Paramètres et déroulement de l’exécution :**

- WaitForWorld(timeoutMs) est une fonction définie par l'utilisateur entièrement affichée, pas une commande intégrée. 5000 — budget en ms, UO.Wait(50) — intervalle de contrôle. Une valeur négative donne false ; 0 ne permet qu'un monde tout fait. Timer mesure les secondes, donc la différence est multipliée par 1000. La pause automatique doit être désactivée à l'avance, sinon Main quitte. La fonction n'appelle pas Connect et n'annule pas l'entrée démarrée à l'expiration du délai.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isonline-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](FR-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](FR-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalysed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalysed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalysed) · [English](EN-UO-Commands-16#entry-api-uo-isparalysed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalysed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalysed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalysed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalysed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalysed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalysed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalysed)

<a name="entry-api-uo-isparalysed-uoisparalysed"></a>
## UO.IsParalysed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isparalysed-signatures-c"></a>
### Signatures C

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? value);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="entry-api-uo-isparalysed-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="entry-api-uo-isparalysed-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="entry-api-uo-isparalysed-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="entry-api-uo-isparalysed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isparalysed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsParalysed();
UO.Print("IsParalysed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalysed-1-testez-vous-via-true---script-direct"></a>
#### 1. Testez-vous via true - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides sélectionnent self. state stocke un instantané du drapeau ; true est la constante numérique 1.
- Un résultat de false n'exclut pas un mur, un manque d'endurance ou toute autre raison d'arrêt.

```csharp
var state = UO.IsParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
#### 3. Attente limitée pour la levée de la paralysie - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 100 ms. Chaque appel sans argument lit à nouveau self.
- Après le cycle, la présence de self est vérifiée séparément. Il s'agit d'une observation pendant environ une seconde plus l'exécution des commandes, et non d'une suppression garantie de la paralysie.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalysed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isparalysed-uoisparalysed--uoisparalysed"></a>
#### `UO.IsParalysed()` — `UO.IsParalysed()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](FR-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-1#helper-1fb103c9689c01b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalysed-uoisparalysedvalue--uoisparalysedany"></a>
#### `UO.IsParalysed(value)` — `UO.IsParalysed(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](FR-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-B#helper-bcd8eec7928b096b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalyzed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalyzed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalyzed) · [English](EN-UO-Commands-16#entry-api-uo-isparalyzed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalyzed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalyzed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalyzed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalyzed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalyzed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalyzed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalyzed)

<a name="entry-api-uo-isparalyzed-uoisparalyzed"></a>
## UO.IsParalyzed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isparalyzed-signatures-c"></a>
### Signatures C

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? objID);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="entry-api-uo-isparalyzed-paramètres"></a>
### Paramètres

- `objID` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="entry-api-uo-isparalyzed-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="entry-api-uo-isparalyzed-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="entry-api-uo-isparalyzed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isparalyzed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsParalyzed();
UO.Print("IsParalyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalyzed-1-testez-vous-via-true---script-direct"></a>
#### 1. Testez-vous via true - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides sélectionnent self. state stocke un instantané du drapeau ; true est la constante numérique 1.
- Un résultat de false n'exclut pas un mur, un manque d'endurance ou toute autre raison d'arrêt.

```csharp
var state = UO.IsParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
#### 3. Attente limitée pour la levée de la paralysie - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 100 ms. Chaque appel sans argument lit à nouveau self.
- Après le cycle, la présence de self est vérifiée séparément. Il s'agit d'une observation pendant environ une seconde plus l'exécution des commandes, et non d'une suppression garantie de la paralysie.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalyzed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isparalyzed-uoisparalyzed--uoisparalyzed"></a>
#### `UO.IsParalyzed()` — `UO.IsParalyzed()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalyzed]`](FR-Runtime-Helpers-1#helper-17490af25722c9a0).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-B#helper-b3451cd307baea21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalyzed-uoisparalyzedobjid--uoisparalyzedany"></a>
#### `UO.IsParalyzed(objID)` — `UO.IsParalyzed(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f92edbe70ba8eb0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ispoisoned"></a>

[Українська](UO-Commands-20#entry-api-uo-ispoisoned) · [Русский](RU-UO-Commands-20#entry-api-uo-ispoisoned) · [English](EN-UO-Commands-16#entry-api-uo-ispoisoned) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ispoisoned) · [Français](FR-UO-Commands-17#entry-api-uo-ispoisoned) · [Italiano](IT-UO-Commands-17#entry-api-uo-ispoisoned) · [Español](ES-UO-Commands-17#entry-api-uo-ispoisoned) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ispoisoned) · [日本語](JA-UO-Commands-18#entry-api-uo-ispoisoned) · [한국어](KO-UO-Commands-17#entry-api-uo-ispoisoned)

<a name="entry-api-uo-ispoisoned-uoispoisoned"></a>
## UO.IsPoisoned

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ispoisoned-signatures-c"></a>
### Signatures C

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? objID);
```

Vérifie l'empoisonnement du personnage.

<a name="entry-api-uo-ispoisoned-paramètres"></a>
### Paramètres

- `objID` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-ispoisoned-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsPoisoned, 0 n'a pas d'indicateur ou mobile est manquant. Le degré de poison et le temps restant ne sont pas restitués.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-ispoisoned-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Pour Poisoned/Flying la version du protocole est prise en compte : jusqu'à 7.0.0.0 le bit 0x04 signifie poison ; commençant par 7.0.0.0 cela signifie fuite et le poison est stocké séparément. Le vol n'est pas calculé à partir de Z.

<a name="entry-api-uo-ispoisoned-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ispoisoned-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsPoisoned();
UO.Print("IsPoisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-ispoisoned-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.IsPoisoned();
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

<a name="entry-api-uo-ispoisoned-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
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
    return UO.IsPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ispoisoned-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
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
        var before = UO.IsPoisoned();
        await Delay(500);
        var after = UO.IsPoisoned();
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
<a name="entry-api-uo-ispoisoned-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ispoisoned-uoispoisoned--uoispoisoned"></a>
#### `UO.IsPoisoned()` — `UO.IsPoisoned()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsPoisoned]`](FR-Runtime-Helpers-1#helper-18776c6d5ec0923c).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-7#helper-77179be6b00a1085).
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

<a name="entry-api-uo-ispoisoned-uoispoisonedobjid--uoispoisonedany"></a>
#### `UO.IsPoisoned(objID)` — `UO.IsPoisoned(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-26170c6b86d7e983).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](FR-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isrunning"></a>

<a name="entry-api-uo-isrunning-uoisrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="entry-api-uo-isrunning-uo-isrunning-signatures-c"></a>
<a name="entry-api-uo-isrunning-signatures-c"></a>
### Signatures C

```csharp
int UO.IsRunning(object? objID);
```

Vérifie le drapeau en marche dans la dernière direction connue du mobile.

<a name="entry-api-uo-isrunning-uo-isrunning-paramètres"></a>
<a name="entry-api-uo-isrunning-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="entry-api-uo-isrunning-uo-isrunning-valeur-de-retour"></a>
<a name="entry-api-uo-isrunning-valeur-de-retour"></a>
### Valeur de retour

int 1 - mobile chargé a l'attribut Direction.Running. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isrunning-uo-isrunning-comportement"></a>
<a name="entry-api-uo-isrunning-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

<a name="entry-api-uo-isrunning-uo-isrunning-scripts-c-autonomes"></a>
<a name="entry-api-uo-isrunning-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isrunning-uo-isrunning-exemple-simple"></a>
<a name="entry-api-uo-isrunning-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="entry-api-uo-isrunning-uo-isrunning-1-vérifiez-votre-propre-état---script-direct"></a>
<a name="entry-api-uo-isrunning-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="entry-api-uo-isrunning-uo-isrunning-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
<a name="entry-api-uo-isrunning-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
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
        var state = UO.IsRunning(target);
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

<a name="entry-api-uo-isrunning-uo-isrunning-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
<a name="entry-api-uo-isrunning-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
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
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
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
<a name="entry-api-uo-isrunning-uo-isrunning-implémentation-de-la-commande"></a>
<a name="entry-api-uo-isrunning-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isrunning-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
<a name="entry-api-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
#### `UO.IsRunning(objID)` — `UO.IsRunning(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-5e617299a76d225d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](FR-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-isrunning-uo-laststepquseddoor"></a>


<a name="entry-api-uo-istrade"></a>

[Українська](UO-Commands-20#entry-api-uo-istrade) · [Русский](RU-UO-Commands-21#entry-api-uo-istrade) · [English](EN-UO-Commands-16#entry-api-uo-istrade) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istrade) · [Français](FR-UO-Commands-17#entry-api-uo-istrade) · [Italiano](IT-UO-Commands-17#entry-api-uo-istrade) · [Español](ES-UO-Commands-17#entry-api-uo-istrade) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istrade) · [日本語](JA-UO-Commands-19#entry-api-uo-istrade) · [한국어](KO-UO-Commands-18#entry-api-uo-istrade)

<a name="entry-api-uo-istrade-uoistrade"></a>
## UO.IsTrade

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-istrade-signatures-c"></a>
### Signatures C

```csharp
int UO.IsTrade();
```

Vérifie une fenêtre d’échange sécurisée ouverte.

<a name="entry-api-uo-istrade-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-istrade-valeur-de-retour"></a>
### Valeur de retour

int : 1 (condition remplie) - il y a un échange ouvert ; 0 (condition non remplie) - non.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-istrade-comportement"></a>
### Comportement

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade nombre de fenêtres avec 1 ; TradeContainer/TradeOpponent/TradeName et toutes les formes de TradeCheck - à partir de 0. Il s'agit d'une compatibilité évidente de ce client : les ouvrages de référence externes pour différents moteurs utilisent des points de référence différents.
- La lecture s'effectue sur le fil du jeu en utilisant les fenêtres live du monde actuel. Les fenêtres fermées ne comptent pas. Les appels de lecture n'envoient pas de paquets et n'attendent pas de réponse. L'ordre de UI peut changer lors de l'ouverture, de la fermeture et du déplacement de la fenêtre vers le haut ; le numéro n'est pas un identifiant permanent.
- ConfirmTrade et son enregistrement TradeCheck envoient le paquet uniquement lorsque le consentement change. Le consentement de quelqu'un d'autre est déterminé par le serveur. CancelTrade envoie l'annulation une fois. 1/true est un état/traitement local et ne constitue pas une garantie de finalisation de l'échange. Les noms et les deux accords ne prouvent pas que la composition des éléments n'a pas changé.

<a name="entry-api-uo-istrade-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-istrade-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsTrade();
UO.Print("IsTrade: " + Convert.ToString(result));
```

<a name="entry-api-uo-istrade-1-lecture-ou-action-directe---script-direct"></a>
#### 1. Lecture ou action directe - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel est effectué une seule fois, le résultat est stocké dans valeur/résultat. 0 est le premier index, 1 est le premier nombre (voir la syntaxe de cette commande). HEX affiche le serial numérique ; Convert.ToString — nombre ou chaîne.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-istrade-2-autres-scripts-et-options---fonction-de-script"></a>
#### 2. Autres scripts et options - Fonction de script

**Paramètres et déroulement de l’exécution :**

- avant/après - deux instantanés distincts avec un intervalle de 500 millisecondes. La pause n'attend pas un échange précis ; Entre les lectures, l'état peut changer plusieurs fois.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.IsTrade();
    await Delay(500);
    var after = UO.IsTrade();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-istrade-3-assistant-complet-avec-toutes-les-fonctionnalités---classe-de-script"></a>
#### 3. Assistant complet avec toutes les fonctionnalités - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant est donné dans son intégralité et est en fait appelé depuis Main. Les vérifications Range/ID réduisent le risque d'erreur, mais plusieurs appels ne sont pas atomiques : la fenêtre peut changer entre eux. Pour l'action expectedPartner — caractère serial enregistré ; il ne s’agit pas d’une révision du prix ou du contenu de l’échange.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.IsTrade();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istrade-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-istrade-uoistrade--uoistrade"></a>
#### `UO.IsTrade()` — `UO.IsTrade()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-0#helper-0ccdc1949a57d12c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](FR-Runtime-Helpers-E#helper-eff247e972bae18d): `bridge.IsTrade()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-istreetile"></a>

[Українська](UO-Commands-20#entry-api-uo-istreetile) · [Русский](RU-UO-Commands-21#entry-api-uo-istreetile) · [English](EN-UO-Commands-16#entry-api-uo-istreetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istreetile) · [Français](FR-UO-Commands-17#entry-api-uo-istreetile) · [Italiano](IT-UO-Commands-17#entry-api-uo-istreetile) · [Español](ES-UO-Commands-17#entry-api-uo-istreetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istreetile) · [日本語](JA-UO-Commands-19#entry-api-uo-istreetile) · [한국어](KO-UO-Commands-18#entry-api-uo-istreetile)

<a name="entry-api-uo-istreetile-uoistreetile"></a>
## UO.IsTreeTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-istreetile-signatures-c"></a>
### Signatures C

```csharp
int UO.IsTreeTile(object? x, object? y);
```

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

<a name="entry-api-uo-istreetile-paramètres"></a>
### Paramètres

- `x` — int X cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — int Y cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

<a name="entry-api-uo-istreetile-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'y a pas d'objet de ce type ou la cellule/carte est inaccessible.

<a name="entry-api-uo-istreetile-comportement"></a>
### Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsTreeTile : Statique/Multi reconnu par StaticFilters.IsTree.
- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

<a name="entry-api-uo-istreetile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-istreetile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-istreetile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-istreetile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsTreeTile : Statique/Multi reconnu par StaticFilters.IsTree.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-istreetile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istreetile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**Paramètres:** `x` (Any), `y` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](FR-Runtime-Helpers-6#helper-6dcd41d0b81b99cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](FR-Runtime-Helpers-8#helper-8578db0117182c4c): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


