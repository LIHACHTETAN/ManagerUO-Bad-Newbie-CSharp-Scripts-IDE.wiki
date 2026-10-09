# UO.GetFoundItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée une copie de la liste ID de la dernière recherche régulière.

## Syntaxe exacte

```text
UO.GetFoundItems() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Array<Integer> est un tableau distinct serial/ID dans l'ordre de la dernière recherche. Videz Array s’il n’y a aucune correspondance. Ne contient pas graphic, hue ou Amount. La modification du tableau renvoyé ne modifie pas la liste de recherche enregistrée.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1 – 5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance réinitialise FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Crée une copie de la liste ID de la dernière recherche régulière. A ce stade, les `GetFoundItems` sont appelés. Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur. Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir. Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1 – 5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané. Une nouvelle recherche sans correspondance réinitialise FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

```csharp
case "getfounditems":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

La méthode `GetFoundItems` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetFoundItems`.

Résultat de la commande externe : Array<Integer> - un tableau séparé serial/ID dans l'ordre de la dernière recherche. Videz Array s’il n’y a aucune correspondance. Ne contient pas graphic, hue ou Amount. La modification du tableau renvoyé ne modifie pas la liste de recherche enregistrée.


## Exemples

### Obtenir la taille de la liste

```vb
# Obtenir la taille de la liste
#
# Crée une copie de la liste ID de la dernière recherche régulière.
#
# Array<Integer> est un tableau distinct serial/ID dans l'ordre de la dernière recherche. Videz
# Array s’il n’y a aucune correspondance. Ne contient pas graphic, hue ou Amount. La
# modification du tableau renvoyé ne modifie pas la liste de recherche enregistrée.

SUB Main()
    # Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
    # Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste
    # vide donne 0.

    # Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste vide donne 0.

### Contourner tous les éléments trouvés ID

```vb
# Contourner tous les éléments trouvés ID
#
# Crée une copie de la liste ID de la dernière recherche régulière.
#
# Array<Integer> est un tableau distinct serial/ID dans l'ordre de la dernière recherche. Videz
# Array s’il n’y a aucune correspondance. Ne contient pas graphic, hue ou Amount. La
# modification du tableau renvoyé ne modifie pas la liste de recherche enregistrée.

SUB Main()
    # Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
    # items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas
    # au dernier index.

    # Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
- items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

### Vérifiez la première entrée avant de lire

```vb
# Vérifiez la première entrée avant de lire
#
# Crée une copie de la liste ID de la dernière recherche régulière.
#
# Array<Integer> est un tableau distinct serial/ID dans l'ordre de la dernière recherche. Videz
# Array s’il n’y a aucune correspondance. Ne contient pas graphic, hue ou Amount. La
# modification du tableau renvoyé ne modifie pas la liste de recherche enregistrée.

SUB Main()
    # Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
    # Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence
    # actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

    # Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le FindType habituel pour l'or dans le sac à dos est préfabriqué. Il n'y a pas de paramètres.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

---

[ru](API-UO-GetFoundItems) · [en](API-UO-GetFoundItems-en) · [uk](API-UO-GetFoundItems-uk) · [de](API-UO-GetFoundItems-de) · [fr](API-UO-GetFoundItems-fr) · [it](API-UO-GetFoundItems-it) · [es](API-UO-GetFoundItems-es) · [zh-tw](API-UO-GetFoundItems-zh-tw) · [ja](API-UO-GetFoundItems-ja) · [ko](API-UO-GetFoundItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
