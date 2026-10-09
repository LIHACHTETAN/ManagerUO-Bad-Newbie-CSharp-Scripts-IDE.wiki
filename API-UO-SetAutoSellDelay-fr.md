# UO.SetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Définit un délai de vente automatique et enregistre le profil actuel.

## Syntaxe exacte

```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

## Paramètres

- `Value` — Nombre requis de millisecondes. Une valeur négative est limitée à 0, une valeur supérieure à 65535 est limitée au nombre 65535. 0 désactive le délai supplémentaire, mais ne désactive pas le trading automatique lui-même.

## Retour

Unit - aucune valeur de retour. Appelez sur une ligne distincte, puis utilisez GetAutoSellDelay() pour lire le paramètre effectif. S'il n'y a pas de profil, setter n'enregistre rien ; getter dans cet état donne la norme 3 ms.

## Comportement

- Le paramétrage est général pour le profil courant : les modifications dans un autre script ou UI sont visibles lors de sa prochaine lecture. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.
- La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.
- Il ne s'agit pas d'un retard dans le trading MassMove, Drag/Drop ou manuel. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé.
- Répertoires principaux :  et 
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Définit un délai de vente automatique et enregistre le profil actuel.

Formulaires enregistrés :
```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

Le paramétrage est général pour le profil courant : les modifications dans un autre script ou UI sont visibles lors de sa prochaine lecture. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.

Fragment testé C# :
```csharp
case "setautoselldelay":
                    state.AutoSellDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoSellDelay(state.AutoSellDelay);
                    return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetAutoSellDelay

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.

Fragment testé C# :
```csharp
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetAutoSellDelay`.

Unit - aucune valeur de retour. Appelez sur une ligne distincte, puis utilisez GetAutoSellDelay() pour lire le paramètre effectif. S'il n'y a pas de profil, setter n'enregistre rien ; getter dans cet état donne la norme 3 ms.


## Exemples

### Définir l'intervalle 350 ms

```vb
# Définir l'intervalle 350 ms
#
# Définit un délai de vente automatique et enregistre le profil actuel.
#
# Unit - aucune valeur de retour. Appelez sur une ligne distincte, puis utilisez
# GetAutoSellDelay() pour lire le paramètre actuel. S'il n'y a pas de profil setter, rien
# enregistre; getter dans cet état donne la norme 3 ms.

SUB Main()
    # Value=350 - millisecondes entre les opérations automatiques autorisées.
    # Le paramètre est enregistré dans le profil actuel et est visible par les autres scripts.

    UO.SetAutoSellDelay(350)
    UO.Print(STR(UO.GetAutoSellDelay()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Value=350 - millisecondes entre les opérations automatiques autorisées.
- Le paramètre est enregistré dans le profil actuel et est visible par les autres scripts.

### Supprimer le délai supplémentaire

```vb
# Supprimer le délai supplémentaire
#
# Définit un délai de vente automatique et enregistre le profil actuel.
#
# Unit - aucune valeur de retour. Appelez sur une ligne distincte, puis utilisez
# GetAutoSellDelay() pour lire le paramètre actuel. S'il n'y a pas de profil setter, rien
# enregistre; getter dans cet état donne la norme 3 ms.

SUB Main()
    # Value=0 a une signification indépendante ; n'est pas remplacé par la valeur non nulle précédente.
    # Seul le délai change. Des règles, des listes et un commutateur de trading automatique général sont définis
    # séparément.

    UO.SetAutoSellDelay(0)
    VAR actual = UO.GetAutoSellDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Value=0 a une signification indépendante ; n'est pas remplacé par la valeur non nulle précédente.
- Seul le délai change. Les règles, les listes et un commutateur de trading automatique général sont définis séparément.

### Appliquer la valeur calculée

```vb
# Appliquer la valeur calculée
#
# Définit un délai de vente automatique et enregistre le profil actuel.
#
# Unit - aucune valeur de retour. Appelez sur une ligne distincte, puis utilisez
# GetAutoSellDelay() pour lire le paramètre actuel. S'il n'y a pas de profil setter, rien
# enregistre; getter dans cet état donne la norme 3 ms.

SUB Main()
    # requested=70000 dépasse le maximum. applied lit le profil après les restrictions de setter.
    # Lorsque le profil est chargé, le résultat sera 65535. Pour revenir au délai standard, appelez explicitement
    # setter avec 3.

    VAR requested = 70000
    UO.SetAutoSellDelay(requested)
    VAR applied = UO.GetAutoSellDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explication des paramètres et du déroulement:**

- requested=70000 dépasse le maximum. applied lit le profil après les restrictions de setter.
- Lorsque le profil est chargé, le résultat sera 65535. Pour revenir au délai standard, appelez explicitement setter avec 3.

---

[ru](API-UO-SetAutoSellDelay) · [en](API-UO-SetAutoSellDelay-en) · [uk](API-UO-SetAutoSellDelay-uk) · [de](API-UO-SetAutoSellDelay-de) · [fr](API-UO-SetAutoSellDelay-fr) · [it](API-UO-SetAutoSellDelay-it) · [es](API-UO-SetAutoSellDelay-es) · [zh-tw](API-UO-SetAutoSellDelay-zh-tw) · [ja](API-UO-SetAutoSellDelay-ja) · [ko](API-UO-SetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
