# UO.CountGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Effectue une recherche et résume les unités des éléments trouvés.

## Syntaxe exacte

```text
UO.CountGround(type:Any) -> Integer
UO.CountGround(type:Any, color:Any) -> Integer
```

## Paramètres

- `type` — Graphic/type d'un article (par exemple 0x0EED), et non serial. -1 ou 0xFFFF - n'importe quel type.
- `ObjType` — Graphic/type d'un article (par exemple 0x0EED), et non serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Article Hue ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est -1.
- `Color` — Article Hue ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est -1.

## Retour

Integer - la somme de max(1, Amount) des éléments trouvés ; chaque Mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

## Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, notamment l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris Mobile correspondant, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les restrictions FindDistance/FindVertical s'appliquent aux terrains ; Ignore est appliqué aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.
- En cela, Basic CountEx remplace le résultat global de la recherche de la même manière que Count. Ceci est différent de l'aide Stealth CountEx où les champs de recherche sont restaurés. Enregistrez UO.GetFoundItems() avant de compter si l'ancien tableau ID est toujours nécessaire.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. CountGround

Effectue une recherche et résume les unités des éléments trouvés. Count, avec un ou deux arguments, recherche les éléments appartenant à self, notamment l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris Mobile correspondant, mais excluant self. Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les restrictions FindDistance/FindVertical s'appliquent aux terrains ; Ignore s'applique aux objets trouvés. Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet. En cela, Basic CountEx remplace le résultat global de la recherche de la même manière que Count. Ceci est différent de l'aide Stealth CountEx où les champs de recherche sont restaurés. Enregistrez UO.GetFoundItems() avant de compter si l'ancien tableau ID est toujours nécessaire.

```csharp
public int CountGround(InjectionValue type)
            => CountGround(type, new InjectionValue(-1));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CountGround`.

#### 2. CountGround

La méthode `CountGround` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Count` sont appelés.

```csharp
public int CountGround(InjectionValue type, InjectionValue color)
            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CountGround`.

#### 3. Count

La méthode `Count` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `FindDistance` est lu ou modifié.

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Count`.

Résultat de la commande externe : Integer - la somme de max(1, Amount) des éléments trouvés ; chaque Mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.


## Exemples

### Compter les unités d'or

```vb
# Compter les unités d'or
#
# Effectue une recherche et résume les unités des éléments trouvés.
#
# Integer - la somme de max(1, Amount) des éléments trouvés ; chaque Mobile ajoute 1. 0 aucune
# correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount,
# FindFullQuantity et GetFoundItems sont mis à jour en même temps.

SUB Main()
    # type=0x0EED, color=-1. La zone est le terrain à côté du personnage.
    # Une pile de 1000 donnera units=1000, pas 1.

    # type=0x0EED, color=-1. La zone est le terrain à côté du personnage.
    VAR units = UO.CountGround(0x0EED, -1)
    UO.Print('Units: ' + STR(units))
END SUB
```

**Explication des paramètres et du déroulement:**

- type=0x0EED, color=-1. La zone est le terrain à côté du personnage.
- Une pile de 1000 donnera units=1000, pas 1.

### Afficher les unités et le nombre d'objets séparément

```vb
# Afficher les unités et le nombre d'objets séparément
#
# Effectue une recherche et résume les unités des éléments trouvés.
#
# Integer - la somme de max(1, Amount) des éléments trouvés ; chaque Mobile ajoute 1. 0 aucune
# correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount,
# FindFullQuantity et GetFoundItems sont mis à jour en même temps.

SUB Main()
    # FindCount est lu immédiatement après Count, avant une autre recherche.
    # Deux piles de 50 donnent 2 items et 100 units.

    # FindCount est lu immédiatement après Count, avant une autre recherche.
    VAR units = UO.CountGround(0x0EED, -1)
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Explication des paramètres et du déroulement:**

- FindCount est lu immédiatement après Count, avant une autre recherche.
- Deux piles de 50 donnent 2 items et 100 units.

### Continuer seulement s'il y a une quantité suffisante

```vb
# Continuer seulement s'il y a une quantité suffisante
#
# Effectue une recherche et résume les unités des éléments trouvés.
#
# Integer - la somme de max(1, Amount) des éléments trouvés ; chaque Mobile ajoute 1. 0 aucune
# correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount,
# FindFullQuantity et GetFoundItems sont mis à jour en même temps.

SUB Main()
    # 100 est le seuil d'unités dans cet exemple.
    # Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités
    # peuvent changer entre la révision et le transfert.

    # 100 est le seuil d'unités dans cet exemple.
    VAR units = UO.CountGround(0x0EED, -1)
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 100 est le seuil d'unités dans cet exemple.
- Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités peuvent changer entre la révision et le transfert.

---

[ru](API-UO-CountGround) · [en](API-UO-CountGround-en) · [uk](API-UO-CountGround-uk) · [de](API-UO-CountGround-de) · [fr](API-UO-CountGround-fr) · [it](API-UO-CountGround-it) · [es](API-UO-CountGround-es) · [zh-tw](API-UO-CountGround-zh-tw) · [ja](API-UO-CountGround-ja) · [ko](API-UO-CountGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
