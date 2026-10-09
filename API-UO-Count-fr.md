# UO.Count

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Effectue une recherche et résume les unités des éléments trouvés.

## Syntaxe exacte

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
```

## Paramètres

- `type` — Graphic/type d'un article (par exemple 0x0EED), et non serial. -1 ou 0xFFFF - n'importe quel type.
- `ObjType` — Graphic/type d'un article (par exemple 0x0EED), et non serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Article Hue ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est -1.
- `Color` — Article Hue ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est -1.
- `container` — Dans Count(type,color,container) : my ou -1 numérique - tous les articles dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF désignent également le sol, et le spécifique serial signifie uniquement le contenu direct. CountEx accepte backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial reçu avant d'appeler : un null explicite sélectionne le sol, pas le conteneur manquant.
- `Container` — Dans Count(type,color,container) : my ou -1 numérique - tous les articles dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF désignent également le sol, et le spécifique serial signifie uniquement le contenu direct. CountEx accepte backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial reçu avant d'appeler : un null explicite sélectionne le sol, pas le conteneur manquant.

## Retour

Integer - la somme de max(1, Amount) des éléments trouvés ; chaque Mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

## Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, notamment l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris Mobile correspondant, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les restrictions FindDistance/FindVertical s'appliquent aux terrains ; Ignore est appliqué aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.
- En cela, Basic CountEx remplace le résultat global de la recherche de la même manière que Count. Ceci est différent de l'aide Stealth CountEx où les champs de recherche sont restaurés. Enregistrez UO.GetFoundItems() avant de compter si l'ancien tableau ID est toujours nécessaire.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Count

Effectue une recherche et résume les unités des éléments trouvés. Count, avec un ou deux arguments, recherche les éléments appartenant à self, notamment l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris Mobile correspondant, mais excluant self. Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les restrictions FindDistance/FindVertical s'appliquent aux terrains ; Ignore s'applique aux objets trouvés. Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet. En cela, Basic CountEx remplace le résultat global de la recherche de la même manière que Count. Ceci est différent de l'aide Stealth CountEx où les champs de recherche sont restaurés. Enregistrez UO.GetFoundItems() avant de compter si l'ancien tableau ID est toujours nécessaire.

```csharp
public int Count(InjectionValue type) 
            => Count(ResolveType(type), -1, -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Count`.

#### 2. Count

La méthode `Count` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int Count(InjectionValue type, InjectionValue color) 
            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Count`.

#### 3. Count

La méthode `Count` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)
            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Count`.

#### 4. Count

La méthode `Count` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Count` sont appelés.

```csharp
public int Count(int type, int color, int container)
            => bridge.Count(type, color, container);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Count`.

#### 5. Count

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
    # type=0x0EED, color=-1. Zone - sac à dos ; prendre en compte la différence de récursivité
    # Count/CountEx.
    # Une pile de 1000 donnera units=1000, pas 1.

    # type=0x0EED, color=-1. Zone - sac à dos ; prendre en compte la différence de récursivité Count/CountEx.
    VAR units = UO.Count(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**Explication des paramètres et du déroulement:**

- type=0x0EED, color=-1. Zone - sac à dos ; prendre en compte la différence de récursivité Count/CountEx.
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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
    VAR units = UO.Count(0x0EED, -1, 'backpack')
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

[ru](API-UO-Count) · [en](API-UO-Count-en) · [uk](API-UO-Count-uk) · [de](API-UO-Count-de) · [fr](API-UO-Count-fr) · [it](API-UO-Count-it) · [es](API-UO-Count-es) · [zh-tw](API-UO-Count-zh-tw) · [ja](API-UO-Count-ja) · [ko](API-UO-Count-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
