# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou modifie le paramètre d'exécution constante du profil actuel ClassicUO.

## Syntaxe exacte

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## Paramètres

- `enabled` — `0` désactive le fonctionnement constant ; toute valeur non nulle l'active.

## Retour

Le formulaire sans argument renvoie `1` si le paramètre est activé, sinon `0`. Le formulaire avec un argument renvoie `Unit`.

## Comportement

- La valeur est lue à partir du profil actuel. L'installation modifie `AlwaysRun` et enregistre le profil actuel. Sans profil actif, getter renvoie `0` et setter signale une erreur dans le journal client et ne modifie pas le paramètre.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. AlwaysRun

Lit ou modifie le paramètre d'exécution constante du profil ClassicUO actuel. A ce stade, les `AlwaysRun` sont appelés. La valeur est lue à partir du profil actuel. L'installation modifie `AlwaysRun` et enregistre le profil actuel. Sans profil actif, getter renvoie `0` et setter signale une erreur dans le journal client et ne modifie pas le paramètre.

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `AlwaysRun`.

#### 2. AlwaysRun

La méthode `AlwaysRun` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `AlwaysRun` sont appelés.

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `AlwaysRun`.

#### 3. AlwaysRun

La méthode `AlwaysRun` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AlwaysRun`.

#### 4. AlwaysRun

La méthode `AlwaysRun` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AlwaysRun`.

Résumé de la commande externe : Le formulaire sans arguments renvoie `1` si le paramètre est activé, sinon `0`. Le formulaire avec un argument renvoie `Unit`.


## Exemples

### Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé.

```vb
# Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé.
#
# Lit ou modifie le paramètre d'exécution constante du profil actuel ClassicUO.
#
# Le formulaire sans argument renvoie `1` si le paramètre est activé, sinon `0`. Le formulaire
# avec un argument renvoie `Unit`.

SUB Main()
    # Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé.

    # Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé.
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**Explication des paramètres et du déroulement:**

- Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé.

### Activez l'exécution constante et enregistrez les paramètres de profil actuels.

```vb
# Activez l'exécution constante et enregistrez les paramètres de profil actuels.
#
# Lit ou modifie le paramètre d'exécution constante du profil actuel ClassicUO.
#
# Le formulaire sans argument renvoie `1` si le paramètre est activé, sinon `0`. Le formulaire
# avec un argument renvoie `Unit`.

SUB Main()
    # Activez l'exécution constante et enregistrez les paramètres de profil actuels.

    # Activez l'exécution constante et enregistrez les paramètres de profil actuels.
    UO.AlwaysRun(1)
END SUB
```

**Explication des paramètres et du déroulement:**

- Activez l'exécution constante et enregistrez les paramètres de profil actuels.

### Désactivez l'exécution constante uniquement si elle est actuellement activée.

```vb
# Désactivez l'exécution constante uniquement si elle est actuellement activée.
#
# Lit ou modifie le paramètre d'exécution constante du profil actuel ClassicUO.
#
# Le formulaire sans argument renvoie `1` si le paramètre est activé, sinon `0`. Le formulaire
# avec un argument renvoie `Unit`.

SUB Main()
    # Désactivez l'exécution constante uniquement si elle est actuellement activée.

    # Désactivez l'exécution constante uniquement si elle est actuellement activée.
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Désactivez l'exécution constante uniquement si elle est actuellement activée.

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
