# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Attend que le curseur cible actif apparaisse dans le délai imparti.

## Syntaxe exacte

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## Paramètres

- `MaxWaitTimeMS` — Attente maximale en millisecondes. Les valeurs nulles et négatives donnent un contrôle immédiat ; Ce n'est pas une attente interminable.

## Retour

Integer 1 — le curseur était actif pendant la vérification ; 0 - délai d'attente sans curseur. Le viseur local callback satisfait également à ce test. Ceci n'est pas une confirmation de l'utilisation du WaitTarget préparé : la réponse automatique peut déjà utiliser le curseur avant de vérifier.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- La vérification est effectuée avec des pauses allant jusqu'à 25 ms dans le fil de script et peut être interrompue en l'arrêtant.
- La méthode elle-même ne crée pas de réticule ni ne sélectionne de cible.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Attend que le curseur cible actif apparaisse dans le délai imparti.

Formulaires enregistrés :
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

La vérification est effectuée avec des pauses allant jusqu'à 25 ms dans le fil de script et peut être interrompue en l'arrêtant.

Fragment testé C# :
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La méthode elle-même ne crée pas de réticule ni ne sélectionne de cible.

Fragment testé C# :
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitUntilTargeting`.

Integer 1 — le curseur était actif pendant la vérification ; 0 - délai d'attente sans curseur. Le viseur local callback satisfait également à ce test. Ceci n'est pas une confirmation de l'utilisation du WaitTarget préparé : la réponse automatique peut déjà utiliser le curseur avant de vérifier.


## Exemples

### Attendez-vous à une vue de compétence

```vb
# Attendez-vous à une vue de compétence
#
# Attend que le curseur cible actif apparaisse dans le délai imparti.
#
# Integer 1 — le curseur était actif pendant le test ; 0 - délai d'attente sans curseur. Locale
# Le viseur callback satisfait également à ce test. Ceci n'est pas une preuve d'utilisation
# préparé par WaitTarget : la réponse automatique peut déjà utiliser le curseur avant de vérifier.

SUB Main()
    # MaxWaitTimeMS=3000, alors self est sélectionné.
    # WaitTargetSelf n'est pas prédéfini : cet exemple répond explicitement.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- MaxWaitTimeMS=3000, alors self est sélectionné.
- WaitTargetSelf n'est pas prédéfini : cet exemple répond explicitement.

### Un chèque

```vb
# Un chèque
#
# Attend que le curseur cible actif apparaisse dans le délai imparti.
#
# Integer 1 — le curseur était actif pendant le test ; 0 - délai d'attente sans curseur. Locale
# Le viseur callback satisfait également à ce test. Ceci n'est pas une preuve d'utilisation
# préparé par WaitTarget : la réponse automatique peut déjà utiliser le curseur avant de vérifier.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 ou 0 ; Il n'y a pas de longue pause.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**Explication des paramètres et du déroulement:**

- MaxWaitTimeMS=0.
- ready - 1 ou 0 ; Il n'y a pas de longue pause.

### Gérer le délai d'attente

```vb
# Gérer le délai d'attente
#
# Attend que le curseur cible actif apparaisse dans le délai imparti.
#
# Integer 1 — le curseur était actif pendant le test ; 0 - délai d'attente sans curseur. Locale
# Le viseur callback satisfait également à ce test. Ceci n'est pas une preuve d'utilisation
# préparé par WaitTarget : la réponse automatique peut déjà utiliser le curseur avant de vérifier.

SUB Main()
    # 500 - une demi-seconde.
    # L'absence de viseur peut signifier un échec de l'action ou de son traitement automatique : contrôle
    # magazine de jeux.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 500 - une demi-seconde.
- L'absence de vue peut signifier que l'action a échoué ou est en cours de traitement automatique : consultez le journal de jeu.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
