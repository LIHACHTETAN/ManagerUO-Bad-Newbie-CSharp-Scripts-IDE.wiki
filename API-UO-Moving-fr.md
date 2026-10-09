# UO.Moving

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie le mouvement de votre personnage.

## Syntaxe exacte

```text
UO.Moving() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer Boolean (1/0) : 1 - le Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ce n'est pas une confirmation de l'atteinte d'un objectif ou du nombre d'étapes.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. RegisterCharacterGetterAliases

Vérifie le mouvement de votre personnage.

Formulaires enregistrés :
```text
UO.Moving() -> Integer
```

Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.

Fragment testé C# :
```csharp
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
            AddInteger(() => bridge.IsMoving(), "Moving", "IsMoving");
            AddInteger(() => bridge.IsOnline(), "Online", "Connected", "IsOnline");
            AddText(() => bridge.GetName(bridge.Self), "Name", "CharName", "GetName");
            AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RegisterCharacterGetterAliases`.

#### 2. Dead

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Dead`.

#### 3. IsDead

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsDead`.

#### 4. GetHP

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetHP`.

#### 5. GetMaxHP

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMaxHP`.

#### 6. GetX

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 7. GetY

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 8. GetZ

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetZ`.

#### 9. GetDir

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetDir`.

#### 10. GetNotoriety

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetNotoriety`.

#### 11. Exists

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Exists`.

#### 12. Hidden

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Hidden`.

#### 13. Poisoned

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Poisoned`.

#### 14. GetLocked

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLocked`.

#### 15. Flying

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Flying`.

#### 16. IsMoving

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsMoving`.

#### 17. IsOnline

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsOnline`.

#### 18. GetName

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

Fragment testé C# :
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetName`.

Integer Boolean (1/0) : 1 - le Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ce n'est pas une confirmation de l'atteinte d'un objectif ou du nombre d'étapes.


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie le mouvement de votre personnage.
#
# Integer Boolean (1/0) : 1 - le Pathfinder automatique est actif ou il y a encore un caractère dans la file d'attente
# étapes; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ceci ne constitue pas une confirmation de la réalisation de l'objectif et ne signifie pas
# nombre d'étapes.

SUB Main()
    # Les parenthèses vides indiquent self. active - numéro 1 ou 0 ; le texte du message sert d'exemple de traitement
    # branches.
    # 1 - le Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux
    # sont manquants ou le personnage n'est pas chargé. Ceci n'est pas une confirmation de l'atteinte de l'objectif ou de la quantité
    # étapes.

    VAR active = UO.Moving()
    IF active THEN
        UO.Print('State is active')
    ELSE
        UO.Print('State is inactive or unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les parenthèses vides indiquent self. active - numéro 1 ou 0 ; Le texte du message sert d'exemple de traitement de branchement.
- 1 - le Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ce n'est pas une confirmation de la réalisation d'un objectif ou du nombre d'étapes.

### Vérifier en fonction de la disponibilité des personnages

```vb
# Vérifier en fonction de la disponibilité des personnages
#
# Vérifie le mouvement de votre personnage.
#
# Integer Boolean (1/0) : 1 - le Pathfinder automatique est actif ou il y a encore un caractère dans la file d'attente
# étapes; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ceci ne constitue pas une confirmation de la réalisation de l'objectif et ne signifie pas
# nombre d'étapes.

SUB Main()
    # La commande n'a pas d'argument objet : même après Exists(self), elle ne lit que le sien
    # état.
    # Exists(self) vérifie la charge de travail du joueur séparément de l'indicateur demandé. Entre les chèques
    # le monde peut changer.

    IF UO.Exists('self') THEN
        VAR state = UO.Moving()
        UO.Print('State 1/0: ' + STR(state))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La commande n'a pas d'argument objet : même après Exists(self), elle ne lit que son propre état.
- Exists(self) vérifie la charge de travail du joueur séparément de l'indicateur demandé. Le monde peut changer entre les contrôles.

### Remarquez le changement d'état sans attente interminable

```vb
# Remarquez le changement d'état sans attente interminable
#
# Vérifie le mouvement de votre personnage.
#
# Integer Boolean (1/0) : 1 - le Pathfinder automatique est actif ou il y a encore un caractère dans la file d'attente
# étapes; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ceci ne constitue pas une confirmation de la réalisation de l'objectif et ne signifie pas
# nombre d'étapes.

SUB Main()
    # Deux appels sans arguments lisent self ; WAIT(500) - faites une pause d'une demi-seconde.
    # Deux instantanés de drapeau sont comparés. Les transitions entre les prises de vue peuvent être ignorées ; ce n'est pas un abonnement
    # pour tous les événements du serveur.

    VAR before = UO.Moving()
    WAIT(500)
    VAR after = UO.Moving()
    IF before <> after THEN
        UO.Print('State changed from ' + STR(before) + ' to ' + STR(after))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Deux appels sans arguments lisent self ; WAIT(500) - faites une pause d'une demi-seconde.
- Deux instantanés de drapeau sont comparés. Les transitions entre les prises de vue peuvent être ignorées ; ce n'est pas un abonnement à tous les événements du serveur.

---

[ru](API-UO-Moving) · [en](API-UO-Moving-en) · [uk](API-UO-Moving-uk) · [de](API-UO-Moving-de) · [fr](API-UO-Moving-fr) · [it](API-UO-Moving-it) · [es](API-UO-Moving-es) · [zh-tw](API-UO-Moving-zh-tw) · [ja](API-UO-Moving-ja) · [ko](API-UO-Moving-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
