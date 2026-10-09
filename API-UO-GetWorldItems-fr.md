# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.

## Syntaxe exacte

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## Paramètres

- `type` — Le premier argument du formulaire filtré : graphic/type, -1 ou 0xFFFF - n'importe lequel. Ce n'est pas serial. Sans tous les arguments, un formulaire distinct sans filtrage est utilisé.
- `color` — Hue; -1 par défaut, n'importe quelle couleur. 0xFFFF accepte également n’importe quel hue.
- `distance` — Rayon dans les cellules selon X/Y. Une valeur négative ou une absence utilise FindDistance ; 0 signifie la même cellule. Pour un conteneur, c'est la distance jusqu'au conteneur qui est vérifiée, et non son X/Y interne.
- `container` — La valeur par défaut est la terre. ground, numérique 0/1 et leurs chaînes - masse. backpack, my et numérique -1 sont le contenu direct du sac à dos. Serial/hex-string/alias du conteneur - son contenu direct ; self sélectionne les éléments dont le parent est un personnage. Un nom inconnu et un sac à dos manquant donnent un tableau vide, pas un terrain.
- `nearest` — La valeur par défaut est FALSE. TRUE trie par distance, puis par numérique serial. Pour un conteneur, la distance pour tous les résultats est la même.
- `maxZ` — Différence de hauteur admissible par rapport à self. Une valeur négative ou une absence utilise FindVertical ; 0 nécessite la même hauteur. Dans un conteneur, la hauteur du conteneur lui-même est prise en compte.

## Retour

Array<Integer> - Éléments serial/ID, et non type, coordonnées ou Amount. Array vide sans correspondance. GetWorldItems() renvoie tous les éléments chargés en dehors des conteneurs sans Ignore/range/height ; GetWorldItems(type,...) utilise les filtres répertoriés et Ignore. Les lecteurs NPC/players ne sont inclus sous aucune forme.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- L'image FindItem/FindCount/GetFoundItems ne change pas. L'équipe n'ouvre pas le conteneur et ne fouille pas les sacs fermés.
- Pour désactiver les restrictions, -1 ne suffit pas : c'est un choix du paramètre actuel, pas un rayon infini. Spécifiez le distance/maxZ non négatif souhaité ou utilisez le formulaire sans argument pour tous les éléments de terrain chargés.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.

Formulaires enregistrés :
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.

Fragment testé C# :
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.

Fragment testé C# :
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RegisterCompactSearchApi`.

#### 3. GetWorldItems

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'image FindItem/FindCount/GetFoundItems ne change pas. L'équipe n'ouvre pas le conteneur et ne fouille pas les sacs fermés.

Fragment testé C# :
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetWorldItems`.

#### 4. GetFindVertical

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour désactiver les restrictions, -1 ne suffit pas : c'est un choix du paramètre actuel, pas un rayon infini. Spécifiez le distance/maxZ non négatif souhaité ou utilisez le formulaire sans argument pour tous les éléments de terrain chargés.

Fragment testé C# :
```csharp
public int GetFindVertical() => State.FindVertical;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetFindVertical`.

Array<Integer> - Éléments serial/ID, et non type, coordonnées ou Amount. Array vide sans correspondance. GetWorldItems() renvoie tous les éléments chargés en dehors des conteneurs sans Ignore/range/height ; GetWorldItems(type,...) utilise les filtres répertoriés et Ignore. Les lecteurs NPC/players ne sont inclus sous aucune forme.


## Exemples

### Comptez tous les objets terrestres chargés

```vb
# Comptez tous les objets terrestres chargés
#
# Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.
#
# Array<Integer> - Éléments serial/ID, et non type, coordonnées ou Amount. Array vide sans
# des coïncidences. GetWorldItems() renvoie tous les éléments chargés en dehors des conteneurs sans
# Ignore/plage/altitude ; GetWorldItems(type,...) utilise les filtres répertoriés et Ignore.
# Les lecteurs NPC/players ne sont inclus sous aucune forme.

SUB Main()
    # Aucun paramètre : formulaire spécial sans filtres.
    # Le résultat ne concerne pas tous les éléments de la carte ou du serveur. Ignore ne s’applique pas ici.

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Aucun paramètre : formulaire spécial sans filtres.
- Le résultat ne concerne pas tous les éléments de la carte ou du serveur. Ignore ne s’applique pas ici.

### Trouvez la pile la plus proche du type et de la couleur souhaités

```vb
# Trouvez la pile la plus proche du type et de la couleur souhaités
#
# Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.
#
# Array<Integer> - Éléments serial/ID, et non type, coordonnées ou Amount. Array vide sans
# des coïncidences. GetWorldItems() renvoie tous les éléments chargés en dehors des conteneurs sans
# Ignore/plage/altitude ; GetWorldItems(type,...) utilise les filtres répertoriés et Ignore.
# Les lecteurs NPC/players ne sont inclus sous aucune forme.

SUB Main()
    # type=0x0EED - or, color=-1 - n'importe lequel ; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # La première entrée est l'élément non ignorable correspondant le plus proche ; la distance ne vérifie pas les murs ou
    # disponibilité du transfert.

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- type=0x0EED - or, color=-1 - n'importe lequel ; distance=5, container=ground, nearest=TRUE, maxZ=3.
- La première entrée est l'élément non ignorable correspondant le plus proche ; la distance ne vérifie pas les murs et n’assure pas l’accessibilité.

### Calculer le contenu direct du sac à dos

```vb
# Calculer le contenu direct du sac à dos
#
# Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.
#
# Array<Integer> - Éléments serial/ID, et non type, coordonnées ou Amount. Array vide sans
# des coïncidences. GetWorldItems() renvoie tous les éléments chargés en dehors des conteneurs sans
# Ignore/plage/altitude ; GetWorldItems(type,...) utilise les filtres répertoriés et Ignore.
# Les lecteurs NPC/players ne sont inclus sous aucune forme.

SUB Main()
    # Tout type/color ; my choisit un sac à dos. La distance 20 et la différence Z 255 se réfèrent au conteneur.
    # FALSE conserve l'ordre d'origine.
    # Les lignes droites items sont comptées, pas celles des piles ni le contenu des sacs emboîtés. Sans sac à dos
    # renvoie Array vide.

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Tout type/color ; my choisit un sac à dos. La distance 20 et la différence Z 255 se réfèrent au conteneur. FALSE conserve l'ordre d'origine.
- Les lignes droites items sont comptées, pas celles des piles ni le contenu des sacs emboîtés. Sans le sac à dos, le Array vide est restitué.

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
