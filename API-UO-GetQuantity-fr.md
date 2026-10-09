# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nombre d'unités dans une pile d'éléments.

## Syntaxe exacte

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## Paramètres

- `id` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self. Pour cette commande, id est requis.
- `ObjID` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self. Pour cette commande, id est requis.

## Retour

Integer — champ Amount d'un article spécifique. Une pile d'unités 1000 renvoie généralement 1000 ; article unique - 1. Pour l'inconnu serial et pour le personnage, 0 revient. Il ne s'agit pas du nombre d'articles enfants dans le coffre, ni de la limite items de la commande MassMove.

## Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetQuantity

Lit le nombre d'unités dans une pile d'éléments. Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur. Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetQuantity`.

#### 2. GetQuantity

La méthode `GetQuantity` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetQuantity` sont appelés.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

La méthode `ExecuteClientApiCompatibility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetQuantity` sont appelés.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

La méthode `GetQuantity` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetQuantity`.

Résultat de la commande externe : Integer - champ Amount d'un article spécifique. Une pile d'unités 1000 renvoie généralement 1000 ; article unique - 1. Pour l'inconnu serial et pour le personnage, 0 revient. Il ne s'agit pas du nombre d'articles enfants dans le coffre, ni de la limite items de la commande MassMove.


## Exemples

### Afficher la taille de la pile trouvée

```vb
# Afficher la taille de la pile trouvée
#
# Lit le nombre d'unités dans une pile d'éléments.
#
# Integer — champ Amount d'un article spécifique. Une pile d'unités 1000 renvoie généralement
# 1000 ; article unique - 1. Pour l'inconnu serial et pour le personnage, 0 revient. Il ne
# s'agit pas du nombre d'articles enfants dans le coffre, ni de la limite items de la commande
# MassMove.

SUB Main()
    # FindType recherche de l'or type de n'importe quelle couleur dans le sac à dos.
    # gold contient un serial, donc amount ne s'applique qu'à une seule pile trouvée.

    # FindType recherche de l'or type de n'importe quelle couleur dans le sac à dos.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindType recherche de l'or type de n'importe quelle couleur dans le sac à dos.
- gold contient un serial, donc amount ne s'applique qu'à une seule pile trouvée.

### Vérifier la quantité minimale

```vb
# Vérifier la quantité minimale
#
# Lit le nombre d'unités dans une pile d'éléments.
#
# Integer — champ Amount d'un article spécifique. Une pile d'unités 1000 renvoie généralement
# 1000 ; article unique - 1. Pour l'inconnu serial et pour le personnage, 0 revient. Il ne
# s'agit pas du nombre d'articles enfants dans le coffre, ni de la limite items de la commande
# MassMove.

SUB Main()
    # id=sample - dernier article utilisé.
    # 50 signifie ceux de cette pile. Le 50 de l’individu items n’est pas pris en compte ici.

    # id=sample - dernier article utilisé.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- id=sample - dernier article utilisé.
- 50 signifie ceux de cette pile. Le 50 de l’individu items n’est pas pris en compte ici.

### Distinguer le nombre de piles des unités

```vb
# Distinguer le nombre de piles des unités
#
# Lit le nombre d'unités dans une pile d'éléments.
#
# Integer — champ Amount d'un article spécifique. Une pile d'unités 1000 renvoie généralement
# 1000 ; article unique - 1. Pour l'inconnu serial et pour le personnage, 0 revient. Il ne
# s'agit pas du nombre d'articles enfants dans le coffre, ni de la limite items de la commande
# MassMove.

SUB Main()
    # FindCount fait référence aux derniers résultats de recherche ; GetQuantity - à un serial.
    # Les chiffres peuvent varier considérablement. MassMove quantity limite l'ensemble du items, y
    # compris les piles.

    # FindCount fait référence aux derniers résultats de recherche ; GetQuantity - à un serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindCount fait référence aux derniers résultats de recherche ; GetQuantity - à un serial.
- Les chiffres peuvent varier considérablement. MassMove quantity limite l'ensemble du items, y compris les piles.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
