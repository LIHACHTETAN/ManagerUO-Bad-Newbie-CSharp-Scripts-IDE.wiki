# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.

## Syntaxe exacte

```text
UO.DropHere(object:Any) -> Integer
```

## Paramètres

- `object` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer.

## Retour

Integer 1 — la demande de transfert a été acceptée par le client ; 0 - non terminé. Il ne s'agit pas de serial ni d'une confirmation du serveur.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Un formulaire a été enregistré avec exactement un argument. Pour une partie de la pile, utilisez Drop(item,count) ou MoveItem.
- X/Y/Z sont extraits du personnage lors de l'appel. Aucun DragItem préalable requis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage. Un formulaire a été enregistré avec exactement un argument. Pour une partie de la pile, utilisez Drop(item,count) ou MoveItem. X/Y/Z sont extraits du personnage lors de l'appel. Aucun DragItem préalable requis.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : Integer 1 - la demande de transfert a été acceptée par le client ; 0 - non terminé. Il ne s'agit pas de serial ni d'une confirmation du serveur.


## Exemples

### Jetez un objet connu

```vb
# Jetez un objet connu
#
# Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.
#
# Integer 1 — la demande de transfert a été acceptée par le client ; 0 - non terminé. Il ne
# s'agit pas de serial ni d'une confirmation du serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # object - serial, remplacer par réel.
    # La pile entière est transférée au personnage.

    # object - serial, remplacer par réel.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**Explication des paramètres et du déroulement:**

- object - serial, remplacer par réel.
- La pile entière est transférée au personnage.

### Utiliser le nom enregistré

```vb
# Utiliser le nom enregistré
#
# Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.
#
# Integer 1 — la demande de transfert a été acceptée par le client ; 0 - non terminé. Il ne
# s'agit pas de serial ni d'une confirmation du serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # loot est spécifié via AddObject.
    # Exists vérifie la disponibilité, pas l'autorisation du serveur à migrer.

    # loot est spécifié via AddObject.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- loot est spécifié via AddObject.
- Exists vérifie la disponibilité, pas l'autorisation du serveur à migrer.

### Gérer les refus des clients

```vb
# Gérer les refus des clients
#
# Transfère l'intégralité de l'élément/de la pile spécifié au sol au point actuel du personnage.
#
# Integer 1 — la demande de transfert a été acceptée par le client ; 0 - non terminé. Il ne
# s'agit pas de serial ni d'une confirmation du serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # ok — Integer 1/0.
    # Pour confirmer le résultat du serveur, vérifiez séparément la position et le conteneur de
    # l'élément.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ok — Integer 1/0.
- Pour confirmer le résultat du serveur, vérifiez séparément la position et le conteneur de l'élément.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
