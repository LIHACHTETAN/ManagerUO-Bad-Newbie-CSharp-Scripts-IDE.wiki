# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou modifie le délai GrabDelay runtime utilisé par les transferts d'articles.

## Syntaxe exacte

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## Paramètres

- `value` — Délai facultatif en millisecondes ; bridge se limite à 50..10000.

## Retour

Sans argument Integer avec GrabDelay actuel. Le formulaire de saisie renvoie Unit, bien que les métadonnées des deux formulaires contiennent Any.

## Comportement

- SetDropDelay et GetDropDelay utilisent State.GrabDelay. Le paramètre spécifie le délai client des transferts, plutôt que la confirmation de leur achèvement par le serveur.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit ou modifie le délai GrabDelay runtime utilisé par les transferts d'articles. A ce stade, `SetDropDelay`, `GetDropDelay` sont appelés. SetDropDelay et GetDropDelay utilisent State.GrabDelay. Le paramètre spécifie le délai client des transferts, plutôt que la confirmation de leur achèvement par le serveur.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

La méthode `SetDropDelay` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `GrabDelay` est lu ou modifié.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetDropDelay`.

#### 3. GetDropDelay

La méthode `GetDropDelay` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `GrabDelay` est lu ou modifié.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetDropDelay`.

Résultat de la commande externe : Sans argument Integer avec GrabDelay actuel. Le formulaire de saisie renvoie Unit, bien que les métadonnées des deux formulaires contiennent Any.


## Exemples

### Retard de lecture

```vb
# Retard de lecture
#
# Lit ou modifie le délai GrabDelay runtime utilisé par les transferts d'articles.
#
# Sans argument Integer avec GrabDelay actuel. Le formulaire de saisie renvoie Unit, bien que
# les métadonnées des deux formulaires contiennent Any.

SUB Main()
    # Read renvoie des millisecondes.

    # Read renvoie des millisecondes.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**Explication des paramètres et du déroulement:**

- Read renvoie des millisecondes.

### Définir le délai

```vb
# Définir le délai
#
# Lit ou modifie le délai GrabDelay runtime utilisé par les transferts d'articles.
#
# Sans argument Integer avec GrabDelay actuel. Le formulaire de saisie renvoie Unit, bien que
# les métadonnées des deux formulaires contiennent Any.

SUB Main()
    # L'entrée définit 250 ms.

    # L'entrée définit 250 ms.
    UO.DropDelay(250)
END SUB
```

**Explication des paramètres et du déroulement:**

- L'entrée définit 250 ms.

### Bordure inférieure

```vb
# Bordure inférieure
#
# Lit ou modifie le délai GrabDelay runtime utilisé par les transferts d'articles.
#
# Sans argument Integer avec GrabDelay actuel. Le formulaire de saisie renvoie Unit, bien que
# les métadonnées des deux formulaires contiennent Any.

SUB Main()
    # Le zéro est limité à 50 ms, après quoi la valeur précédente est restaurée.

    # Le zéro est limité à 50 ms, après quoi la valeur précédente est restaurée.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le zéro est limité à 50 ms, après quoi la valeur précédente est restaurée.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
