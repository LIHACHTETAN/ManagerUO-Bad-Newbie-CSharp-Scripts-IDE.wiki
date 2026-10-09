# UO.IsParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l’indicateur de paralysie d’un mobile connu du client.

## Syntaxe exacte

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

## Paramètres

- `ObjID` — Serial/ID facultatif du mobile : entier, chaîne hexadécimale, self, lasttarget, autre alias standard ou nom AddObject. Ce n’est pas un graphic/type. Sans argument, self est choisi. Un alias inconnu donne 0 ; aucun curseur de ciblage ne s’ouvre.

## Retour

Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée restante et 0 ne garantit pas la possibilité de se déplacer.

## Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les variantes Is/Get, GetParalisa, Frozen et GetLocked lisent le même drapeau.
- La lecture est locale. Elle n’applique ni ne guérit la paralysie, n’attend pas sa fin et ne demande pas d’actualisation au serveur.
- Pour ce prédicat, value = TRUE, value = 1 et IF value sont équivalents. TRUE/FALSE s’écrivent sans guillemets. Le résultat est un indicateur, pas une quantité ou un ID.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. RegisterCharacterGetterAliases

Vérifie l'indicateur de paralysie du personnage connu du client.

Formulaires enregistrés :
```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

Utilisez Paralyzed pour tester l'indicateur de paralysie. Les variantes Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.

Fragment testé C# :
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.

Fragment testé C# :
```csharp
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 3. Dead

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Dead`.

#### 4. IsDead

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsDead`.

#### 5. GetHP

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetHP`.

#### 6. GetMaxHP

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMaxHP`.

#### 7. GetX

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 8. GetY

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 9. GetZ

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetZ`.

#### 10. GetDir

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetDir`.

#### 11. GetNotoriety

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetNotoriety`.

#### 12. Exists

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Exists`.

#### 13. Hidden

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Hidden`.

#### 14. Poisoned

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Poisoned`.

#### 15. GetLocked

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLocked`.

#### 16. Flying

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Flying`.

#### 17. IsMoving

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsMoving`.

#### 18. IsOnline

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsOnline`.

#### 19. GetName

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour le résultat de cette vérification, les conditions value = TRUE, value = 1 et IF value sont équivalentes. TRUE/FALSE sont écrits sans guillemets. La valeur préserve la signification de l'indicateur, pas la quantité ou ID.

Fragment vérifié C# :
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetName`.

Integer Boolean : 1 = TRUE - mobile chargé a l'indicateur IsParalyzed ; 0 = FALSE - aucun indicateur, mobile est inconnu, supprimé ou l'objet est un élément. Ce n’est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec le résultat de 0.


## Exemples

### Tester self avec TRUE

```vb
# Tester self avec TRUE
#
# Lit l’indicateur de paralysie d’un mobile connu du client.
#
# Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est
# absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée
# restante et 0 ne garantit pas la possibilité de se déplacer.

SUB Main()
    # Les parenthèses vides choisissent self. state conserve un instantané ; TRUE est la constante
    # numérique 1.
    # FALSE n’exclut pas un mur, une endurance épuisée ou une autre cause d’immobilité.

    VAR state = UO.IsParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les parenthèses vides choisissent self. state conserve un instantané ; TRUE est la constante numérique 1.
- FALSE n’exclut pas un mur, une endurance épuisée ou une autre cause d’immobilité.

### Tester le mobile sélectionné

```vb
# Tester le mobile sélectionné
#
# Lit l’indicateur de paralysie d’un mobile connu du client.
#
# Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est
# absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée
# restante et 0 ne garantit pas la possibilité de se déplacer.

SUB Main()
    # target conserve le serial de la dernière cible en hexadécimal. IsNpc vérifie un mobile chargé,
    # joueurs compris.
    # L’argument désigne ce target enregistré. Il n’ouvre pas de curseur et ne change pas
    # lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- target conserve le serial de la dernière cible en hexadécimal. IsNpc vérifie un mobile chargé, joueurs compris.
- L’argument désigne ce target enregistré. Il n’ouvre pas de curseur et ne change pas lasttarget.

### Attendre la fin avec une limite

```vb
# Attendre la fin avec une limite
#
# Lit l’indicateur de paralysie d’un mobile connu du client.
#
# Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est
# absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée
# restante et 0 ne garantit pas la possibilité de se déplacer.

SUB Main()
    # Au plus dix attentes de 100 ms. Chaque appel sans argument relit self.
    # Après la boucle, la présence de self est vérifiée séparément. L’observation dure environ une
    # seconde plus l’exécution ; elle ne garantit pas la guérison.

    VAR attempts = 0
    WHILE UO.IsParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Au plus dix attentes de 100 ms. Chaque appel sans argument relit self.
- Après la boucle, la présence de self est vérifiée séparément. L’observation dure environ une seconde plus l’exécution ; elle ne garantit pas la guérison.

---

[ru](API-UO-IsParalyzed) · [en](API-UO-IsParalyzed-en) · [uk](API-UO-IsParalyzed-uk) · [de](API-UO-IsParalyzed-de) · [fr](API-UO-IsParalyzed-fr) · [it](API-UO-IsParalyzed-it) · [es](API-UO-IsParalyzed-es) · [zh-tw](API-UO-IsParalyzed-zh-tw) · [ja](API-UO-IsParalyzed-ja) · [ko](API-UO-IsParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
