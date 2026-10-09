# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Exclut des itinéraires et requêtes suivants les chemins des cellules autour des objets du monde chargés sélectionnés par graphic et hue.

## Syntaxe exacte

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## Paramètres

- `ObjType` — Article Graphic/type, 0..65535. 0xFFFF ou -1 autorise tout type. Il ne s'agit pas du serial d'une instance spécifique.
- `Color` — Article Hue, 0..65535. 0xFFFF ou -1 autorise n’importe quelle couleur ; 0 signifie exactement hue 0.
- `Radius` — Rayon dans les cellules, 0..255 inclus. 0 exclut une cellule d'article. R exclut le carré max(abs(dx),abs(dy)) <= R qui l'entoure, y compris les carrés diagonaux.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.

## Comportement

- Des paramètres sont requis. Une plage inappropriée provoque une erreur de script plutôt qu’une troncature silencieuse des numéros.
- Les règles s'accumulent dans le runtime actuel. Les règles de correspondance sont combinées : le plus grand rayon est appliqué à un élément. ClearBadObjectList supprime toutes ces règles.
- Les éléments dynamiques chargés avec Container=0 sont pris en compte, y compris les portes disponibles pour le client. Les éléments à l'intérieur des conteneurs, NPC et les statistiques de carte ne sont pas sélectionnés par ce filtre. Pour les caractères, utilisez avoidMobiles, pour les cellules individuelles - SetBadLocation.
- Lorsque vous démarrez MoveXY/NewMoveXY/MoveXYZ/PMove ou GetPathArray/GetPathArray3D, un instantané des règles et des positions des éléments est créé. D'autres modifications apportées au monde et à la liste ne modifient pas cet instantané ; un nouveau lancement reçoit de nouvelles données.
- Le filtre n'envoie rien au serveur, ne force pas le conteneur fermé à charger le contenu et ne modifie pas le mouvement manuel. Les règles X/Y n'ont pas de restriction distincte pour Z.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Exclut des itinéraires et requêtes suivants les chemins des cellules autour des objets du monde chargés sélectionnés par graphic et hue.

Formulaires enregistrés :
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

Des paramètres sont requis. Une plage inappropriée provoque une erreur de script plutôt qu’une troncature silencieuse des numéros.

Fragment testé C# :
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ResolveType

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les règles s'accumulent dans le runtime actuel. Les règles de correspondance sont combinées : le plus grand rayon est appliqué à un élément. ClearBadObjectList supprime toutes ces règles.

Fragment testé C# :
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ResolveType`.

#### 3. ResolveType

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les éléments dynamiques chargés avec Container=0 sont pris en compte, y compris les portes accessibles au client. Les éléments à l'intérieur des conteneurs, NPC et les statistiques de carte ne sont pas sélectionnés par ce filtre. Pour les caractères, utilisez avoidMobiles, pour les cellules individuelles - SetBadLocation.

Fragment testé C# :
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ResolveType`.

#### 4. ResolveType

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Lorsque vous démarrez MoveXY/NewMoveXY/MoveXYZ/PMove ou GetPathArray/GetPathArray3D, un instantané des règles et des positions des éléments est créé. D'autres modifications apportées au monde et à la liste ne modifient pas cet instantané ; un nouveau lancement reçoit de nouvelles données.

Fragment testé C# :
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ResolveType`.

#### 5. IsTargeting

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le filtre n'envoie rien au serveur, ne force pas le conteneur fermé à charger le contenu et ne modifie pas le mouvement manuel. Les règles X/Y n'ont pas de restriction distincte pour Z.

Fragment testé C# :
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsTargeting`.

#### 6. GetWaitTargetQueue

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le filtre n'envoie rien au serveur, ne force pas le conteneur fermé à charger le contenu et ne modifie pas le mouvement manuel. Les règles X/Y n'ont pas de restriction distincte pour Z.

Fragment testé C# :
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetWaitTargetQueue`.

#### 7. CancelTarget

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le filtre n'envoie rien au serveur, ne force pas le conteneur fermé à charger le contenu et ne modifie pas le mouvement manuel. Les règles X/Y n'ont pas de restriction distincte pour Z.

Fragment testé C# :
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CancelTarget`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni le nombre d'étapes.


## Exemples

### Contourner les objets d'un certain type

```vb
# Contourner les objets d'un certain type
#
# Exclut des itinéraires suivants et interroge les chemins des cellules autour des objets du monde chargés,
# sélectionné par graphic et hue.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # ObjType=0x398C - exemple graphic : remplacez par le type d'obstacle sur votre serveur. Color=0xFFFF
    # choisit n'importe quelle couleur; Radius=1 élimine le carré 3×3 autour de chaque élément correspondant.
    # NewMoveXY va cinq cellules vers l'est, avec exactement X/Y, à pied, sans callback et avec timeout=5000
    # Mme. ok=1 signifie atteindre l'objectif ; 0 ne confirme pas le contournement.

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjType=0x398C - exemple graphic : remplacez par le type d'obstacle sur votre serveur. Color=0xFFFF sélectionne n'importe quelle couleur ; Radius=1 élimine le carré 3×3 autour de chaque élément correspondant.
- NewMoveXY parcourt cinq cellules vers l'est, avec exactement X/Y, à pied, sans callback et avec timeout=5000 ms. ok=1 signifie atteindre l'objectif ; 0 ne confirme pas le contournement.

### Vérifiez le chemin avec une couleur exacte sans mouvement

```vb
# Vérifiez le chemin avec une couleur exacte sans mouvement
#
# Exclut des itinéraires suivants et interroge les chemins des cellules autour des objets du monde chargés,
# sélectionné par graphic et hue.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # Color=0x0044 sélectionne uniquement ce hue et Radius=0 exclut uniquement la cellule occupée par l'élément.
    # ClearBadObjectList supprime les règles de type et de couleur précédentes.
    # GetPathArray renvoie les enregistrements [x,y,z], y compris l'origine. Un tableau vide signifie
    # absence de chemin complet dans le cadre des restrictions actuelles. Le personnage reste en place.

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Color=0x0044 sélectionne uniquement ce hue et Radius=0 exclut uniquement la cellule occupée par l'élément. ClearBadObjectList supprime les règles de type et de couleur précédentes.
- GetPathArray renvoie les enregistrements [x,y,z], y compris l'origine. Un tableau vide signifie qu'il n'y a pas de chemin complet compte tenu des contraintes actuelles. Le personnage reste en place.

### Exclure temporairement les cellules de tous les objets du monde

```vb
# Exclure temporairement les cellules de tous les objets du monde
#
# Exclut des itinéraires suivants et interroge les chemins des cellules autour des objets du monde chargés,
# sélectionné par graphic et hue.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ni un numéro
# étapes.

SUB Main()
    # ObjType=-1 et Color=-1 - tous deux wildcard. Radius=0 exclut les cellules de tous les éléments chargés
    # monde, mais pas NPC et pas le contenu des sacs.
    # Le nettoyage s’applique aux demandes futures. Le path déjà reçu est enregistré ; c'est un tableau de coordonnées, et
    # itinéraire non actif.

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjType=-1 et Color=-1 - tous deux wildcard. Radius=0 exclut les cellules de tous les objets du monde chargés, mais pas NPC ni le contenu des sacs.
- Le nettoyage s’applique aux demandes futures. Le path déjà reçu est enregistré ; il s'agit d'un tableau de coordonnées, pas de l'itinéraire actif.

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
