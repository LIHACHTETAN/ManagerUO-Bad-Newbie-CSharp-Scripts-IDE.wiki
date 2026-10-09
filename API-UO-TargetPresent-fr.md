# UO.TargetPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie un curseur de sélection de cible actif dans le client.

## Syntaxe exacte

```text
UO.TargetPresent() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 — TargetManager.IsTargeting installé ; 0 - il n'y a pas de curseur actif. Le viseur local callback est également pris en compte. Il ne s'agit pas de serial ni de l'état de file d'attente WaitTarget.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Lit l'état une fois ; n'attend pas que le curseur apparaisse.
- Pour attendre un réticule du serveur après une action de jeu, utilisez WaitForTarget. Pour le résultat local ClientRequest* - WaitForClientTargetResponse.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie un curseur de sélection de cible actif dans le client.

Formulaires enregistrés :
```text
UO.TargetPresent() -> Any
```

Lit l'état une fois ; n'attend pas que le curseur apparaisse.

Fragment testé C# :
```csharp
case "targetpresent": return new InjectionValue(IsTargeting());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsTargeting

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour attendre un réticule du serveur après une action de jeu, utilisez WaitForTarget. Pour le résultat local ClientRequest* - WaitForClientTargetResponse.

Fragment testé C# :
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `IsTargeting`.

#### 3. IsTargeting

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour attendre un réticule du serveur après une action de jeu, utilisez WaitForTarget. Pour le résultat local ClientRequest* - WaitForClientTargetResponse.

Fragment testé C# :
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsTargeting`.

Integer 1 — TargetManager.IsTargeting installé ; 0 - il n'y a pas de curseur actif. Le viseur local callback est également pris en compte. Il ne s'agit pas de serial ni de l'état de file d'attente WaitTarget.


## Exemples

### Afficher l'état

```vb
# Afficher l'état
#
# Vérifie un curseur de sélection de cible actif dans le client.
#
# Integer 1 — TargetManager.IsTargeting installé ; 0 - il n'y a pas de curseur actif. Il est également pris en compte
# Viseur local callback. Il ne s'agit pas de serial ni de l'état de file d'attente WaitTarget.

SUB Main()
    # Il n'y a pas d'arguments.
    # Sorties 1 ou 0.

    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- Sorties 1 ou 0.

### Annuler le curseur ouvert

```vb
# Annuler le curseur ouvert
#
# Vérifie un curseur de sélection de cible actif dans le client.
#
# Integer 1 — TargetManager.IsTargeting installé ; 0 - il n'y a pas de curseur actif. Il est également pris en compte
# Viseur local callback. Il ne s'agit pas de serial ni de l'état de file d'attente WaitTarget.

SUB Main()
    # La condition est vérifiée par le curseur actif.
    # CancelTarget dans ce client efface également les réponses préparées.

    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La condition est vérifiée par le curseur actif.
- CancelTarget dans ce client efface également les réponses préparées.

### Après avoir demandé une action de jeu

```vb
# Après avoir demandé une action de jeu
#
# Vérifie un curseur de sélection de cible actif dans le client.
#
# Integer 1 — TargetManager.IsTargeting installé ; 0 - il n'y a pas de curseur actif. Il est également pris en compte
# Viseur local callback. Il ne s'agit pas de serial ni de l'état de file d'attente WaitTarget.

SUB Main()
    # UseSkill demande une compétence, WaitForTarget attend jusqu'à 3000 ms.
    # TargetToObject répond uniquement au serveur actif target ; en cas d'expiration du délai, la branche ne fonctionne pas
    # est en marche.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- UseSkill demande une compétence, WaitForTarget attend jusqu'à 3000 ms.
- TargetToObject répond uniquement au serveur actif target ; S'il y a un délai d'attente, la branche n'est pas exécutée.

---

[ru](API-UO-TargetPresent) · [en](API-UO-TargetPresent-en) · [uk](API-UO-TargetPresent-uk) · [de](API-UO-TargetPresent-de) · [fr](API-UO-TargetPresent-fr) · [it](API-UO-TargetPresent-it) · [es](API-UO-TargetPresent-es) · [zh-tw](API-UO-TargetPresent-zh-tw) · [ja](API-UO-TargetPresent-ja) · [ko](API-UO-TargetPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
