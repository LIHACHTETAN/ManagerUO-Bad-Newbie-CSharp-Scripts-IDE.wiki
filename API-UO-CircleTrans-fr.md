# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou modifie le paramètre de cercle de transparence du profil actif.

## Syntaxe exacte

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## Paramètres

- `enabled` — Integer : 0 est désactivé, toute valeur non nulle est activée. Sans argument, le paramètre est en lecture seule.

## Retour

Sans argument Integer 1/0 ; le formulaire avec un argument renvoie Unit.

## Comportement

- La lecture en l'absence de profil donne 0. Une entrée sans profil imprime une erreur ; s'il existe un profil, modifie UseCircleOfTransparency et enregistre le profil. Il s'agit d'une personnalisation visuelle du client.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. CircleTrans

Lit ou modifie le paramètre de cercle de transparence du profil actif. A ce stade, les `CircleTrans` sont appelés. La lecture en l'absence de profil donne 0. Une entrée sans profil imprime une erreur ; s'il existe un profil, modifie UseCircleOfTransparency et enregistre le profil. Il s'agit d'une personnalisation visuelle du client.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CircleTrans`.

#### 2. CircleTrans

La méthode `CircleTrans` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `CircleTrans` sont appelés.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CircleTrans`.

#### 3. CircleTrans

La méthode `CircleTrans` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CircleTrans`.

#### 4. CircleTrans

La méthode `CircleTrans` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CircleTrans`.

Résultat de la commande externe : Sans argument Integer 1/0 ; le formulaire avec un argument renvoie Unit.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Lit ou modifie le paramètre de cercle de transparence du profil actif.
#
# Sans argument Integer 1/0 ; le formulaire avec un argument renvoie Unit.

SUB Main()
    # La lecture ne change pas le profil.

    # La lecture ne change pas le profil.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**Explication des paramètres et du déroulement:**

- La lecture ne change pas le profil.

### Activer la transparence

```vb
# Activer la transparence
#
# Lit ou modifie le paramètre de cercle de transparence du profil actif.
#
# Sans argument Integer 1/0 ; le formulaire avec un argument renvoie Unit.

SUB Main()
    # L'enregistrement maintient le cercle de transparence activé.

    # L'enregistrement maintient le cercle de transparence activé.
    UO.CircleTrans(1)
END SUB
```

**Explication des paramètres et du déroulement:**

- L'enregistrement maintient le cercle de transparence activé.

### Restaurer la valeur précédente

```vb
# Restaurer la valeur précédente
#
# Lit ou modifie le paramètre de cercle de transparence du profil actif.
#
# Sans argument Integer 1/0 ; le formulaire avec un argument renvoie Unit.

SUB Main()
    # Le drapeau enregistré est restauré après un changement temporaire de réglage.

    # Le drapeau enregistré est restauré après un changement temporaire de réglage.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le drapeau enregistré est restauré après un changement temporaire de réglage.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
