# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Mesure la distance dans les cellules en fonction des différences maximales X/Y. Il s’agit d’une estimation géométrique sans recherche de chemin.

## Syntaxe exacte

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## Paramètres

- `id` — Un argument : serial ou l'alias de l'objet chargé, la distance à laquelle vous souhaitez vous rendre.
- `ObjID` — Un argument : serial ou l'alias de l'objet chargé, la distance à laquelle vous souhaitez vous rendre.
- `x` — Deux arguments : destination monde. Le début est GetX(self), GetY(self).
- `y` — Deux arguments : destination monde. Le début est GetX(self), GetY(self).
- `id1` — Sous la forme à trois arguments - serial/alias de l'objet dont les coordonnées servent d'origine.
- `x1` — Sous forme de quatre arguments, les coordonnées d'origine. Aucun objet n'est nécessaire pour ce formulaire.
- `y1` — Sous forme de quatre arguments, les coordonnées d'origine. Aucun objet n'est nécessaire pour ce formulaire.
- `x2` — Dans les formulaires à trois/quatre arguments, la fin est coordonnée. Ne les confondez pas avec serial du deuxième objet.
- `y2` — Dans les formulaires à trois/quatre arguments, la fin est coordonnée. Ne les confondez pas avec serial du deuxième objet.

## Retour

Integer - max(abs(x2-x1), abs(y2-y1)) : horizontale, verticale et diagonale par rapport à une cellule adjacente ont une distance de 1. La hauteur et les obstacles Z ne sont pas pris en compte. Pour le serial inconnu, le formulaire à un argument renvoie 0 ; pour un objet existant en l'absence de caractère - 65535. Pour le id1 inconnu, la forme à trois arguments utilise (0,0), vérifiez donc d'abord Exists(id1).

## Comportement

- La forme d'objet unique utilise le centre de plage actuel World.RangeSize et la dernière position dans la file d'attente des pas de la foule en mouvement. Pendant la conduite, le résultat peut différer du calcul via GetX/GetY.
- Les formulaires de coordonnées fonctionnent avec les numéros transmis. Pour les coordonnées du jeu, utilisez la plage 0..65535 ; Les valeurs extrêmes Integer et le dépassement delta ne sont pas des coordonnées prises en charge.
- L'équipe ne promet pas que l'objectif sera réalisable. Pour déplacer, vous avez besoin de MoveXY/NewMoveXY et de vérifier son résultat ; les murs peuvent allonger le chemin réel.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetDistance

Mesure la distance dans les cellules en fonction des différences maximales X/Y. Il s’agit d’une estimation géométrique sans recherche de chemin. La forme d'objet unique utilise le centre de plage actuel World.RangeSize et la dernière position dans la file d'attente des pas de la foule en mouvement. Pendant la conduite, le résultat peut différer du calcul via GetX/GetY. Les formulaires de coordonnées fonctionnent avec les numéros transmis. Pour les coordonnées du jeu, utilisez la plage 0..65535 ; les valeurs extrêmes Integer et le dépassement de différence ne sont pas des coordonnées prises en charge. L'équipe ne promet pas que l'objectif sera réalisable. Pour déplacer, vous avez besoin de MoveXY/NewMoveXY et de vérifier son résultat ; les murs peuvent allonger le chemin réel.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDistance`.

#### 2. GetDistance

La méthode `GetDistance` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetDistance` sont appelés.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDistance`.

#### 3. GetDistance

La méthode `GetDistance` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetX`, `GetY` sont appelés.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDistance`.

#### 4. GetDistance

La méthode `GetDistance` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDistance`.

#### 5. GetDistance

La méthode `GetDistance` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetX`, `GetY` sont appelés.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDistance`.

#### 6. GetDistance

La méthode `GetDistance` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetHP`, `GetMaxHP`, `GetNotoriety` sont appelés.

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDistance`.

#### 7. ExecuteClientApiCompatibility

La méthode `ExecuteClientApiCompatibility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetDistance` sont appelés.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 8. GetDistance

La méthode `GetDistance` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetDistance`.

#### 9. GetX

La méthode `GetX` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 10. GetY

La méthode `GetY` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 11. GetHP

La méthode `GetHP` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetHP`.

#### 12. GetMaxHP

La méthode `GetMaxHP` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMaxHP`.

#### 13. GetNotoriety

La méthode `GetNotoriety` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetNotoriety`.

Résultat de la commande externe : Integer - max(abs(x2-x1), abs(y2-y1)) : l'horizontale, la verticale et la diagonale à la cellule adjacente ont une distance de 1. La hauteur et les obstacles Z ne sont pas pris en compte. Pour le serial inconnu, le formulaire à un argument renvoie 0 ; pour un objet existant en l'absence de caractère - 65535. Pour le id1 inconnu, la forme à trois arguments utilise (0,0), vérifiez donc d'abord Exists(id1).


## Exemples

### Vérifier la distance jusqu'à la cible

```vb
# Vérifier la distance jusqu'à la cible
#
# Mesure la distance dans les cellules en fonction des différences maximales X/Y. Il s’agit
# d’une estimation géométrique sans recherche de chemin.
#
# Integer - max(abs(x2-x1), abs(y2-y1)) : horizontale, verticale et diagonale par rapport à une
# cellule adjacente ont une distance de 1. La hauteur et les obstacles Z ne sont pas pris en
# compte. Pour le serial inconnu, le formulaire à un argument renvoie 0 ; pour un objet existant
# en l'absence de caractère - 65535. Pour le id1 inconnu, la forme à trois arguments utilise
# (0,0), vérifiez donc d'abord Exists(id1).

SUB Main()
    # target - serial, pas type. Le contrôle Exists empêche que le zéro d'un objet inconnu soit
    # confondu avec une cible proche.
    # distance<=2 vérifie la plage par rapport à X/Y. La visibilité et la praticabilité sont
    # vérifiées séparément.

    # target - serial, pas type. Le contrôle Exists empêche que le zéro d'un objet inconnu soit confondu avec une cible proche.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- target - serial, pas type. Le contrôle Exists empêche que le zéro d'un objet inconnu soit confondu avec une cible proche.
- distance<=2 vérifie la plage par rapport à X/Y. La visibilité et la praticabilité sont vérifiées séparément.

### Distance entre deux points

```vb
# Distance entre deux points
#
# Mesure la distance dans les cellules en fonction des différences maximales X/Y. Il s’agit
# d’une estimation géométrique sans recherche de chemin.
#
# Integer - max(abs(x2-x1), abs(y2-y1)) : horizontale, verticale et diagonale par rapport à une
# cellule adjacente ont une distance de 1. La hauteur et les obstacles Z ne sont pas pris en
# compte. Pour le serial inconnu, le formulaire à un argument renvoie 0 ; pour un objet existant
# en l'absence de caractère - 65535. Pour le id1 inconnu, la forme à trois arguments utilise
# (0,0), vérifiez donc d'abord Exists(id1).

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. Les différences sont 3 et 4.
    # Le résultat est 4, pas 7 et non euclidien 5.

    # x1=100, y1=200, x2=103, y2=204. Les différences sont 3 et 4.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**Explication des paramètres et du déroulement:**

- x1=100, y1=200, x2=103, y2=204. Les différences sont 3 et 4.
- Le résultat est 4, pas 7 et non euclidien 5.

### Partez de l'objet et de votre personnage

```vb
# Partez de l'objet et de votre personnage
#
# Mesure la distance dans les cellules en fonction des différences maximales X/Y. Il s’agit
# d’une estimation géométrique sans recherche de chemin.
#
# Integer - max(abs(x2-x1), abs(y2-y1)) : horizontale, verticale et diagonale par rapport à une
# cellule adjacente ont une distance de 1. La hauteur et les obstacles Z ne sont pas pris en
# compte. Pour le serial inconnu, le formulaire à un argument renvoie 0 ; pour un objet existant
# en l'absence de caractère - 65535. Pour le id1 inconnu, la forme à trois arguments utilise
# (0,0), vérifiez donc d'abord Exists(id1).

SUB Main()
    # Les deux arguments x/y utilisent la position actuelle de self. Les trois arguments id1/x2/y2
    # permettent de spécifier explicitement l'objet de départ.
    # A position constante, les deux quantités sont égales à 3. Les coordonnées doivent rester dans
    # les limites de la carte.

    # Les deux arguments x/y utilisent la position actuelle de self. Les trois arguments id1/x2/y2 permettent de spécifier explicitement l'objet de départ.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux arguments x/y utilisent la position actuelle de self. Les trois arguments id1/x2/y2 permettent de spécifier explicitement l'objet de départ.
- A position constante, les deux quantités sont égales à 3. Les coordonnées doivent rester dans les limites de la carte.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
