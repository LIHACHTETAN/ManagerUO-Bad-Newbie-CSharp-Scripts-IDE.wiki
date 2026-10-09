# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime un instantané de diagnostic d'un objet connu du client.

## Syntaxe exacte

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## Paramètres

- `object` — serial/lien en option. Sans argument, bridge.LastTarget est utilisé.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Le message contient serial sous la forme 0xXXXXXXXXX, nom, graphic/type, hue et X/Y/Z. Les champs sont lus à partir du modèle local ; un objet manquant donne un nom vide et des champs nuls. La commande ne demande pas de nouveaux server properties.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Imprime un instantané de diagnostic d'un objet connu du client. A ce stade, `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ` sont appelés. Le message contient serial sous la forme 0xXXXXXXX, nom, graphic/type, hue et X/Y/Z. Les champs sont lus à partir du modèle local ; un objet manquant donne un nom vide et des champs nuls. La commande ne demande pas de nouveaux server properties.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetName`.

#### 3. GetGraphics

La méthode `GetGraphics` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGraphics`.

#### 4. GetColor

La méthode `GetColor` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetColor`.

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

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Instantané de la dernière cible

```vb
# Instantané de la dernière cible
#
# Imprime un instantané de diagnostic d'un objet connu du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un argument manquant signifie LastTarget.

    # Un argument manquant signifie LastTarget.
    UO.Dump()
END SUB
```

**Explication des paramètres et du déroulement:**

- Un argument manquant signifie LastTarget.

### Auto-tir

```vb
# Auto-tir
#
# Imprime un instantané de diagnostic d'un objet connu du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Tous les champs sont spécifiques à votre propre personnage.

    # Tous les champs sont spécifiques à votre propre personnage.
    UO.Dump('self')
END SUB
```

**Explication des paramètres et du déroulement:**

- Tous les champs sont spécifiques à votre propre personnage.

### Instantané de l'objet vérifié

```vb
# Instantané de l'objet vérifié
#
# Imprime un instantané de diagnostic d'un objet connu du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La vérification Exists sépare un modèle manquant d'un objet avec zéro champ.

    # La vérification Exists sépare un modèle manquant d'un objet avec zéro champ.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La vérification Exists sépare un modèle manquant d'un objet avec zéro champ.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
