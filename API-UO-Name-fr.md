# UO.Name

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom du personnage.

## Syntaxe exacte

```text
UO.Name() -> String
```

## Paramètres

Aucun paramètre.

## Retour

String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit selon la langue IDE.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. RegisterCharacterGetterAliases

Lit le nom du personnage.

Formulaires enregistrés :
```text
UO.Name() -> String
```

Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.

Fragment testé C# :
```csharp
            AddInteger(() => bridge.IsOnline(), "Online", "Connected", "IsOnline");
            AddText(() => bridge.GetName(bridge.Self), "Name", "CharName", "GetName");
            AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");

            foreach (string name in new[] { "UO.GetResist" })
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

String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit selon la langue IDE.


## Exemples

### Afficher le texte après la connexion

```vb
# Afficher le texte après la connexion
#
# Lit le nom du personnage.
#
# String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou
# absence d'objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit par langue
# IDE.

SUB Main()
    # Il n'y a pas de paramètres : lisez self.
    # La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

    VAR text = UO.Name()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas de paramètres : lisez self.
- La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

### Ajouter du texte au message du journal

```vb
# Ajouter du texte au message du journal
#
# Lit le nom du personnage.
#
# String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou
# absence d'objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit par langue
# IDE.

SUB Main()
    # Votre caractère est lu, la valeur est stockée sous forme de ligne.
    # L'opérateur + joint les chaînes ; STR n’est pas nécessaire pour ce résultat.

    VAR text = UO.Name()
    UO.Print('Player имя: ' + text)
END SUB
```

**Explication des paramètres et du déroulement:**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; STR n’est pas nécessaire pour ce résultat.

### Comparez deux photos

```vb
# Comparez deux photos
#
# Lit le nom du personnage.
#
# String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou
# absence d'objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit par langue
# IDE.

SUB Main()
    # Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
    # La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

    VAR previous = UO.Name()
    WAIT(1000)
    VAR current = UO.Name()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

---

[ru](API-UO-Name) · [en](API-UO-Name-en) · [uk](API-UO-Name-uk) · [de](API-UO-Name-de) · [fr](API-UO-Name-fr) · [it](API-UO-Name-it) · [es](API-UO-Name-es) · [zh-tw](API-UO-Name-zh-tw) · [ja](API-UO-Name-ja) · [ko](API-UO-Name-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
