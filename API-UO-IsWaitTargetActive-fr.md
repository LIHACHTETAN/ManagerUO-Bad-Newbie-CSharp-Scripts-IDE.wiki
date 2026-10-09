# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie si les réponses préparées restent dans la file d'attente target.

## Syntaxe exacte

```text
UO.IsWaitTargetActive() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 - il y a une cible retardée non annulée d'un objet, d'une tuile ou une annulation de la prochaine vue ; 0 - la file d'attente est vide. Il ne s'agit pas d'avoir un curseur ouvert ; pour le curseur, utilisez TargetPresent/Targeting.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- La file d'attente entière du client est lue. Si plusieurs procédures s'exécutent simultanément, les réponses de chacune d'elles sont prises en compte.
- Zéro signifie simplement qu’aucune réponse n’est en attente. Il ne confirme pas l'utilisation réussie d'une compétence ou d'un sort sur le serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie si les réponses préparées restent dans la file d'attente target.

Formulaires enregistrés :
```text
UO.IsWaitTargetActive() -> Any
```

La file d'attente entière du client est lue. Si plusieurs procédures s'exécutent simultanément, les réponses de chacune d'elles sont prises en compte.

Fragment testé C# :
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. Waiting

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Zéro signifie simplement qu’aucune réponse n’est en attente. Il ne confirme pas l'utilisation réussie d'une compétence ou d'un sort sur le serveur.

Fragment testé C# :
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Waiting`.

#### 3. GetWaitTargetQueue

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Zéro signifie simplement qu’aucune réponse n’est en attente. Il ne confirme pas l'utilisation réussie d'une compétence ou d'un sort sur le serveur.

Fragment testé C# :
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetWaitTargetQueue`.

Integer 1 - il y a une cible retardée non annulée d'un objet, d'une tuile ou une annulation de la prochaine vue ; 0 - la file d'attente est vide. Il ne s'agit pas d'avoir un curseur ouvert ; pour le curseur, utilisez TargetPresent/Targeting.


## Exemples

### Vérifier la préparation

```vb
# Vérifier la préparation
#
# Vérifie si les réponses préparées restent dans la file d'attente target.
#
# Integer 1 - il y a une cible retardée non annulée d'un objet, d'une tuile ou une annulation de la prochaine vue ; 0
# — la file d'attente est vide. Il ne s'agit pas d'avoir un curseur ouvert ; pour l'utilisation du curseur
# TargetPresent/Targeting.

SUB Main()
    # Après WaitTargetSelf et avant le serveur target, 1 est attendu.
    # CancelWaitTarget supprime la file d'attente ; le prochain contrôle donnera 0.

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**Explication des paramètres et du déroulement:**

- Après WaitTargetSelf et avant le serveur target, 1 est attendu.
- CancelWaitTarget supprime la file d'attente ; le prochain contrôle donnera 0.

### Je suis obligé d'attendre que la réponse soit dépensée

```vb
# Je suis obligé d'attendre que la réponse soit dépensée
#
# Vérifie si les réponses préparées restent dans la file d'attente target.
#
# Integer 1 - il y a une cible retardée non annulée d'un objet, d'une tuile ou une annulation de la prochaine vue ; 0
# — la file d'attente est vide. Il ne s'agit pas d'avoir un curseur ouvert ; pour l'utilisation du curseur
# TargetPresent/Targeting.

SUB Main()
    # Le contrôle n'a aucun paramètre. WAIT=50 ms, attentes maximales pour 20.
    # Si la réponse demeure, elle est annulée. Ajouter une vérification du résultat de l'action du serveur
    # séparément.

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le contrôle n'a aucun paramètre. WAIT=50 ms, attentes maximales pour 20.
- Si la réponse demeure, elle est annulée. Ajoutez une vérification du résultat de l'action du serveur séparément.

### Montrez la différence entre une rafale et une vue

```vb
# Montrez la différence entre une rafale et une vue
#
# Vérifie si les réponses préparées restent dans la file d'attente target.
#
# Integer 1 - il y a une cible retardée non annulée d'un objet, d'une tuile ou une annulation de la prochaine vue ; 0
# — la file d'attente est vide. Il ne s'agit pas d'avoir un curseur ouvert ; pour l'utilisation du curseur
# TargetPresent/Targeting.

SUB Main()
    # La première ligne montre les réponses différées, la seconde l'état de la vue.
    # Une file d'attente sans curseur et un curseur sans file d'attente sont possibles ; ces valeurs ne sont pas interchangeables.

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**Explication des paramètres et du déroulement:**

- La première ligne montre les réponses différées, la seconde l'état de la vue.
- Une file d'attente sans curseur et un curseur sans file d'attente sont possibles ; ces valeurs ne sont pas interchangeables.

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
