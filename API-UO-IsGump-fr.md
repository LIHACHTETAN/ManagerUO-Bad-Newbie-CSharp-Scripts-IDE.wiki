# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie s'il existe au moins un serveur Gump actif.

## Syntaxe exacte

```text
UO.IsGump() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer — 1, si la liste n'est pas vide ; 0 si vide. C'est un signe de disponibilité, pas le nombre de fenêtres.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie s'il existe au moins un serveur Gump actif.

Formulaires enregistrés :
```text
UO.IsGump() -> Integer
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpCount`.

Integer — 1, si la liste n'est pas vide ; 0 si vide. C'est un signe de disponibilité, pas le nombre de fenêtres.


## Exemples

### Lecture conditionnelle

```vb
# Lecture conditionnelle
#
# Vérifie s'il existe au moins un serveur Gump actif.
#
# Integer — 1, si la liste n'est pas vide ; 0 si vide. C'est un signe de disponibilité, pas le nombre de fenêtres.

SUB Main()
    # Il n'y a pas d'arguments. GetGumpInfo(0) lit le premier élément et peut renvoyer un tableau vide si la fenêtre
    # déjà fermé.

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments. GetGumpInfo(0) lit le premier élément et peut renvoyer un tableau vide si la fenêtre a déjà été fermée.

### Distinguer quantité et disponibilité

```vb
# Distinguer quantité et disponibilité
#
# Vérifie s'il existe au moins un serveur Gump actif.
#
# Integer — 1, si la liste n'est pas vide ; 0 si vide. C'est un signe de disponibilité, pas le nombre de fenêtres.

SUB Main()
    # Avec trois fenêtres stables present=1, count=3.

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**Explication des paramètres et du déroulement:**

- Avec trois fenêtres stables present=1, count=3.

### Attente limitée

```vb
# Attente limitée
#
# Vérifie s'il existe au moins un serveur Gump actif.
#
# Integer — 1, si la liste n'est pas vide ; 0 si vide. C'est un signe de disponibilité, pas le nombre de fenêtres.

SUB Main()
    # N'attendez pas plus d'environ 3000 ms, vérifiez toutes les 50 ms. Les derniers spectacles present
    # état après avoir attendu.

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**Explication des paramètres et du déroulement:**

- N'attendez pas plus d'environ 3000 ms, vérifiez toutes les 50 ms. Le present final affiche l'état après l'attente.

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
