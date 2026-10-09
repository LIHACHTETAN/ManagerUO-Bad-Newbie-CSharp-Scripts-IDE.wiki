# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est utilisé pour vérifier localement les obstacles avec pathfinder ; l'objet n'est pas créé sur le serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs legacy et n'ajoute pas de statique à pathfinder.

## Syntaxe exacte

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## Paramètres

- `StaticItem` — valeur de texte numérique graphic ou legacy.
- `WorldNum` — index cartographique pour l'enregistrement ou la statique locale.
- `graphic` — Statique ID de `0` à `65535`.
- `z` — hauteur. Lorsqu'elle est ajoutée à pathfinder, la valeur est limitée à la plage signed byte.
- `hue` — hue; une fois ajouté, il est limité à la plage allant de `0` à `65535`.
- `map` — index cartographique ; pour le traitement du gestionnaire, la plage est limitée à `0` – `255`.
- `x` — Statistiques utilisateur mondiales X ; Integer. Le gestionnaire accepte les coordonnées dans la carte actuellement chargée.
- `y` — Statistiques utilisateur mondiales Y ; Integer. Le gestionnaire accepte les coordonnées dans la carte actuellement chargée.

## Retour

Entrée positive créée par ID. Pour la forme à six paramètres, les valeurs négatives `graphic`, `x`, `y` ou `map`, ainsi que `graphic` au-dessus de `65535`, donnent `-1`. ID peut être transmis à `UO.UserStaticExists`, `UO.RemoveUserStatic` ou utilisé pour vérifier/supprimer une entrée legacy. Le ID renvoyé lui-même ne confirme pas que le statique sera visible ou appliqué sur le serveur.

## Comportement

- - `UO.AddUserStatic('tree', 0)` - puisque `tree` n'est pas un nombre, stocke une paire de valeurs originales sous forme d'enregistrement legacy dans l'état runtime ; pathfinder ne l'utilise pas.
- Un appel à deux paramètres avec le numérique graphic ajoute la statique de ce graphic aux coordonnées actuelles du personnage, avec les `z` et hue `0` du personnage.
- Un appel à six paramètres ajoute une statique avec le graphic donné, les coordonnées, la hauteur, le hue et la carte. Pathfinding en prend en compte uniquement sur la carte active et conformément aux flags graphic dans le client tiledata.

Ces entrées sont locales au client de script : elles ne créent pas d'objet de jeu, ne font pas de requête réseau et ne modifient pas les données de shard.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est utilisé pour la vérification des obstacles locaux par pathfinder ; l'objet n'est pas créé sur le serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs legacy et n'ajoute pas de statique à pathfinder. A ce stade, `GetX`, `GetY`, `GetZ` sont appelés. L'état de `NextUserStaticId`, `UserStatics` est lu ou modifié. Les branches d'erreur lancent NativeSubrutineException : les conditions sont données dans le code. - `UO.AddUserStatic('tree', 0)` - puisque `tree` n'est pas un nombre, stocke la paire de valeurs d'origine en tant qu'enregistrement legacy dans l'état runtime ; pathfinder ne l'utilise pas.
- Un appel à deux paramètres avec le numérique graphic ajoute la statique de ce graphic aux coordonnées actuelles du personnage, avec les `z` et hue `0` du personnage.
- Un appel à six paramètres ajoute une statique avec le graphic, les coordonnées, la hauteur, le hue et la carte donnés. Pathfinding en prend en compte uniquement sur la carte active et conformément aux flags graphic dans le client tiledata.

Ces entrées sont locales au client de script : elles ne créent pas d'objet de jeu, ne font pas de requête réseau et ne modifient pas les données de shard.

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 3. AddUserStatic

La méthode `AddUserStatic` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `AddUserStatic` sont appelés. L'état de `NextUserStaticId`, `UserStatics` est lu ou modifié.

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `AddUserStatic`.

#### 4. AddUserStatic

La méthode `AddUserStatic` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `AddUserStatic`.

#### 5. GetX

La méthode `GetX` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 6. GetY

La méthode `GetY` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 7. GetZ

La méthode `GetZ` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetZ`.

#### 8. AddUserStatic

La méthode `AddUserStatic` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `AddUserStatic` sont appelés.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AddUserStatic`.

Résultat de la commande externe : ID positif de l'enregistrement créé. Pour la forme à six paramètres, les valeurs négatives `graphic`, `x`, `y` ou `map`, ainsi que `graphic` au-dessus de `65535`, donnent `-1`. ID peut être transmis à `UO.UserStaticExists`, `UO.RemoveUserStatic` ou utilisé pour vérifier/supprimer une entrée legacy. Le ID renvoyé lui-même ne confirme pas que le statique sera visible ou appliqué sur le serveur.


## Exemples

### Enregistrez la paire sous le nom de données legacy ; le texte StaticItem ne crée pas d’obstacle pour pathfinder.

```vb
# Enregistrez la paire sous le nom de données legacy ; le texte StaticItem ne crée pas
# d’obstacle pour pathfinder.
#
# Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est
# utilisé pour vérifier localement les obstacles avec pathfinder ; l'objet n'est pas créé sur le
# serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs legacy et
# n'ajoute pas de statique à pathfinder.
#
# Entrée positive créée par ID. Pour la forme à six paramètres, les valeurs négatives `graphic`,
# `x`, `y` ou `map`, ainsi que `graphic` au-dessus de `65535`, donnent `-1`. ID peut être
# transmis à `UO.UserStaticExists`, `UO.RemoveUserStatic` ou utilisé pour vérifier/supprimer une
# entrée legacy. Le ID renvoyé lui-même ne confirme pas que le statique sera visible ou appliqué
# sur le serveur.

SUB Main()
    # Enregistrez la paire sous le nom de données legacy ; le texte StaticItem ne crée pas
    # d’obstacle pour pathfinder.

    # Enregistrez la paire sous le nom de données legacy ; le texte StaticItem ne crée pas d’obstacle pour pathfinder.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrez la paire sous le nom de données legacy ; le texte StaticItem ne crée pas d’obstacle pour pathfinder.

### Le numérique graphic est ajouté à la position du personnage sur la carte actuelle.

```vb
# Le numérique graphic est ajouté à la position du personnage sur la carte actuelle.
#
# Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est
# utilisé pour vérifier localement les obstacles avec pathfinder ; l'objet n'est pas créé sur le
# serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs legacy et
# n'ajoute pas de statique à pathfinder.
#
# Entrée positive créée par ID. Pour la forme à six paramètres, les valeurs négatives `graphic`,
# `x`, `y` ou `map`, ainsi que `graphic` au-dessus de `65535`, donnent `-1`. ID peut être
# transmis à `UO.UserStaticExists`, `UO.RemoveUserStatic` ou utilisé pour vérifier/supprimer une
# entrée legacy. Le ID renvoyé lui-même ne confirme pas que le statique sera visible ou appliqué
# sur le serveur.

SUB Main()
    # Le numérique graphic est ajouté à la position du personnage sur la carte actuelle.

    # Le numérique graphic est ajouté à la position du personnage sur la carte actuelle.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le numérique graphic est ajouté à la position du personnage sur la carte actuelle.

### Ajoutez explicitement static graphic local à la position spécifiée et à la carte spécifiée.

```vb
# Ajoutez explicitement static graphic local à la position spécifiée et à la carte spécifiée.
#
# Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est
# utilisé pour vérifier localement les obstacles avec pathfinder ; l'objet n'est pas créé sur le
# serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs legacy et
# n'ajoute pas de statique à pathfinder.
#
# Entrée positive créée par ID. Pour la forme à six paramètres, les valeurs négatives `graphic`,
# `x`, `y` ou `map`, ainsi que `graphic` au-dessus de `65535`, donnent `-1`. ID peut être
# transmis à `UO.UserStaticExists`, `UO.RemoveUserStatic` ou utilisé pour vérifier/supprimer une
# entrée legacy. Le ID renvoyé lui-même ne confirme pas que le statique sera visible ou appliqué
# sur le serveur.

SUB Main()
    # Ajoutez explicitement static graphic local à la position spécifiée et à la carte spécifiée.

    # Ajoutez explicitement static graphic local à la position spécifiée et à la carte spécifiée.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Explication des paramètres et du déroulement:**

- Ajoutez explicitement static graphic local à la position spécifiée et à la carte spécifiée.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
