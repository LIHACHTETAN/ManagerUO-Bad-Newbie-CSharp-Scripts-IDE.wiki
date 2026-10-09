# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le Item.Price connu du client pour l'élément serial.

## Syntaxe exacte

```text
UO.GetPrice(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Objet Serial ou nom pris en charge self/backpack/lasttarget/objet enregistré ; les chaînes numériques et les chaînes 0x sont autorisées par runtime.

## Retour

Integer - Conversion unchecked de uint Item.Price en int. L'élément manquant donne 0 ; les prix supérieurs à 2147483647 sont affichés comme int négatifs.

## Comportement

- L'équipe ne demande pas de proposition de fournisseur. La valeur dépend des données précédemment reçues par le client. Zéro peut indiquer un prix inconnu/zéro ou l'absence d'un article ; pour vérifier l'objet, utilisez Exists.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le Item.Price connu du client pour l'élément serial. A ce stade, les `GetPrice` sont appelés. L'équipe ne demande pas de proposition de fournisseur. La valeur dépend des données précédemment reçues par le client. Zéro peut indiquer un prix inconnu/zéro ou l'absence d'un article ; pour vérifier l'objet, utilisez Exists.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetPrice

La méthode `GetPrice` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetPrice`.

Résultat de la commande externe : Integer - unchecked-conversion de uint Item.Price en int. L'élément manquant donne 0 ; les prix supérieurs à 2147483647 sont affichés comme int négatifs.


## Exemples

### Prix de l'article sélectionné

```vb
# Prix de l'article sélectionné
#
# Lit le Item.Price connu du client pour l'élément serial.
#
# Integer - Conversion unchecked de uint Item.Price en int. L'élément manquant donne 0 ; les
# prix supérieurs à 2147483647 sont affichés comme int négatifs.

SUB Main()
    # Le résultat est mis en cache Item.Price.

    # Le résultat est mis en cache Item.Price.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le résultat est mis en cache Item.Price.

### Zéro serial

```vb
# Zéro serial
#
# Lit le Item.Price connu du client pour l'élément serial.
#
# Integer - Conversion unchecked de uint Item.Price en int. L'élément manquant donne 0 ; les
# prix supérieurs à 2147483647 sont affichés comme int négatifs.

SUB Main()
    # L'élément manquant donne 0.

    # L'élément manquant donne 0.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'élément manquant donne 0.

### Aperçu des prix

```vb
# Aperçu des prix
#
# Lit le Item.Price connu du client pour l'élément serial.
#
# Integer - Conversion unchecked de uint Item.Price en int. L'élément manquant donne 0 ; les
# prix supérieurs à 2147483647 sont affichés comme int négatifs.

SUB Main()
    # Seul un nouvel appel relit le modèle ; la pause elle-même ne demande pas de prix.

    # Seul un nouvel appel relit le modèle ; la pause elle-même ne demande pas de prix.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**Explication des paramètres et du déroulement:**

- Seul un nouvel appel relit le modèle ; la pause elle-même ne demande pas de prix.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
