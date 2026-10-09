# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Active ou désactive la surveillance des changements dans l'état du personnage et vous permet de sélectionner une réaction unique ou répétitive. Par exemple, vous pouvez annuler le target restant une fois après votre décès ou recevoir des avertissements de faible endurance. Le gestionnaire est spécifié séparément de la condition ; le script principal doit continuer à exécuter UO.Wait.

## Syntaxe exacte

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## Paramètres

- `name` — Chaîne portant l'un des cinq noms suivants : ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Le cas n’est pas important ; le préfixe ev est acceptable, par exemple evChangeMana. Les espaces autour des bords sont supprimés. Il n'existe pas de catalogue numérique des événements ; un nom arbitraire ne crée pas de nouvel événement.
- `nameValue` — Même nom d'événement que name ; il s'agit du nom du premier paramètre sous une forme à quatre arguments, et non d'une valeur facultative.
- `stateValue` — True/1 active la surveillance, False/0 se désabonne. Transmettez les valeurs booléennes sans guillemets. Dans une conversion numérique, tout entier non nul inclut une observation. La désactivation n'attend ni n'arrête un gestionnaire déjà en cours d'exécution.
- `repeatOrHandler` — Le troisième argument a deux objectifs. Une chaîne non numérique non vide, telle que "OnManaChanged", spécifie un gestionnaire de répétition automatique. Number/Boolean spécifie la répétition uniquement : False/0 — une opération, True/1 — répétition ; aucun gestionnaire n'est affecté dans ce formulaire. La chaîne "1" est également numérique et ne constitue pas le nom de la procédure. Pour un gestionnaire unique, utilisez quatre arguments.
- `repeatValue` — Sous une forme avec quatre arguments : False/0 — supprime l'abonnement après la première transition détectée, True/1 — laisse-le pour les prochaines modifications. Un abonnement unique est également annulé lorsque le gestionnaire n'est pas trouvé ou que le gestionnaire refuse son lancement ; Ne confondez pas la détection d’un événement avec la réussite d’une procédure.
- `subNameValue` — La chaîne est le nom de la procédure accessible chargée SUB sans aucun argument requis, par exemple "OnHealthChanged". Le nom est transmis, pas l'appel entre parenthèses. Une chaîne vide/espace avec stateValue=True permet l'observation SANS gestionnaire. Pour désactiver, transmettez stateValue=False. Les préfixes compatibles valides "exec " et "_exec " sont supprimés ; Un nom simple est préférable. La procédure doit être présente dans le script chargé, ne pas être Private et réussir le test.

## Retour

Unit - aucune valeur. Appelez sur une ligne distincte, sans VAR result = et sans comparaison avec True/1. La finalisation de l'enregistrement ne confirme pas que le gestionnaire a été trouvé, démarré ou que le serveur a effectué une action. Si le nom de la procédure n'est pas trouvé sur l'événement, l'appel n'a pas lieu.

## Comportement

- Deux arguments : False désactive l'événement ; True permet une observation reproductible sans gestionnaire. Toute procédure portant un nom correspondant n'est pas automatiquement remplacée. Ce formulaire ne renvoie pas de résultat et ne remplace pas le contrôle HP/Mana/Dead.
- Trois arguments : une chaîne non vide, non reconnue comme un entier, traitée comme un nom de procédure et incluant la répétition ; la valeur numérique/Boolean spécifie repeat sans gestionnaire. Pour un scénario de travail clair, transmettez le nom SUB ou utilisez les quatre arguments.
- Les quatre arguments spécifient explicitement le nom de l'événement, l'activation, la répétition et le gestionnaire. Les deux paramètres booléens sont écrits sans guillemets. FALSE/0 = one-shot : l'abonnement est désabonné après la première transition détectée, et non après la fin du gestionnaire.
- Le réenregistrement d'un événement remplace ses paramètres précédents et mémorise l'état actuel comme nouveau point de référence. Les abonnements SetEvent et SetEventProc à un nom normalisé dans un script utilisent un seul enregistrement et ne s'accumulent pas.
- ChangeHitPoints compare le HP self actuel avec l'instantané précédent ; se déclenche à la fois lors de la perte et du rétablissement de la santé. ChangeMana et ChangeStamina réagissent de la même manière dans les deux sens. Il ne s'agit pas seulement de dégâts, de consommation de mana ou de fatigue.
- Death est déclenché lors de la transition vivant → mort. L'enregistrement d'un personnage déjà mort n'appelle pas immédiatement le gestionnaire ; mourir à nouveau après la résurrection peut le déclencher à nouveau.
- SeeNewPlayer compare l'ensemble des mobiles chargés, à l'exclusion de 0 et self. Le nom ne signifie pas tester le joueur réel : cela inclut NPC et les créatures. Un ou plusieurs nouveaux serial par vérification provoquent une tentative de démarrage. Le retour du mobile disparu de l'ensemble chargé peut également être considéré comme une nouvelle apparence. ID n'est pas transmis au gestionnaire - les objets nécessaires doivent être trouvés séparément.
- UO.Wait divise l'attente en intervalles allant jusqu'à 25 ms et vérifie les événements après chacun ; Wait(0) effectue également une vérification. Il s'agit d'interroger l'état disponible plutôt que d'intercepter chaque paquet réseau : des changements et des retours rapides entre les vérifications peuvent être manqués. Dans un cycle de calcul sans UO.Wait ou après l'achèvement de Main, il n'y a pas de surveillance constante.
- Le gestionnaire est lancé via le gestionnaire de procédures, séparément du Main en attente. Ne comptez pas sur une exécution synchrone ou sur le partage du VAR local. La relance d'une procédure déjà en cours et la configuration de la procédure pour interdire le chevauchement des procédures peuvent bloquer le lancement. Gardez les gestionnaires courts ; Lorsque l'interdiction des procédures parallèles est activée, vérifiez l'état directement dans la boucle principale.
- Un abonnement fait référence à une instance d'un script en cours d'exécution. Tirez-le dans Main, qui l'a créé : la commande du même nom dans un gestionnaire lancé séparément modifiera ses propres abonnements. La désinscription n’arrête pas un gestionnaire déjà en cours d’exécution. Utilisez TRY/FINALLY pour une sortie normale ou une erreur gérable ; forcer l'arrêt arrête également l'interrogation ultérieure de ce script.
- Un nom d'événement inconnu et non vide est rejeté avec un message système lors de l'enregistrement. Un nom vide ne fait rien. La présence d'un gestionnaire est vérifiée uniquement lorsqu'elle est déclenchée ; Il est préférable de détecter à l'avance une erreur dans son nom via SubExists et de vérifier le script dans IDE.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. SetEvent

Normalise les noms et enregistre l'instantané initial via CaptureLegacyEventSnapshot.

Un événement non pris en charge ne reste pas actif ; le nouveau gestionnaire remplace l'ancien pour ce nom.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

Lit les HP, mana, stamina, dead et les mobiles chargés, à l'exclusion des self et 0.

Crée des valeurs initiales pour détecter les modifications ultérieures.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

Divise l'attente en intervalles allant jusqu'à 25 ms. Après chaque appel DispatchLegacyEvents ; Zero Wait effectue également une vérification.

Le script donne au client la possibilité de mettre à jour l'état et de gérer l'annulation.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

Compare la nouvelle image avec la précédente. Pour un groupe de nouveaux mobiles, un nouveau serial suffit. Met à jour l'instantané et vérifie la présence de la procédure.

Lorsqu'un changement est détecté, appelle bridge.Exec(handler). Les paramètres d'événement ne sont pas transmis ; l'abonnement récurrent demeure.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

Trouve la procédure chargée et la transmet au gestionnaire.

Si la procédure n'est pas trouvée, le lancement n'a pas lieu.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

Vérifie la disponibilité, les options, l’annulation et les limites de lancement simultané.

Lancement asynchrone ; Unit ne constitue pas une confirmation que le gestionnaire a terminé.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Les formulaires avec deux et trois arguments sont réduits à SetEvent(name, state, repeat, handler). Les exemples ci-dessous contiennent tous les gestionnaires et désactivent les abonnements à la sortie.


## Exemples

### Annuler le target inachevé une fois après la mort

```vb
SUB OnFirstDeath()
    # Le gestionnaire s'exécute séparément et ne reçoit aucun argument.
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True - activer ; False - seul le premier changement vivant -> mort.
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # C'est également utile s'il n'y a pas eu de décès : on ne laisse pas l'abonnement actif.
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- L'observation dure huit secondes. Death n'appelle pas immédiatement un gestionnaire pour un personnage déjà mort. Le deuxième événement de décès après la résurrection n'est plus traité dans cet exemple.
- Le gestionnaire vérifie le curseur actif de la cible au moment de l'exécution et appelle ensuite CancelTarget. Une file d'attente préparée sans curseur actif n'est pas annulée dans cet exemple. Le script ne ressuscite pas le personnage, n'arrête pas tous les scripts et ne met pas fin à Main. N'exécutez pas l'exemple si vous souhaitez garder la cible active.

### Avertissement d'endurance répété : forme courte

```vb
SUB OnFatigue()
    # L'événement signifie tout changement et IF sélectionne une valeur faible.
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # La chaîne du troisième argument spécifie SUB ; répétition activée.
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina et ChangeStamina sont un seul nom normalisé.
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- 24 × 250 ms - six secondes. 10 est notre seuil dans le gestionnaire, pas l'argument supplémentaire SetEvent. L'augmentation de l'endurance est également provoquée par le gestionnaire, mais avec une valeur de 10, le message ne s'affiche pas.
- True, "OnFatigue" diffère de True, True : cette dernière option spécifie la répétition sans procédure. Le script n'augmente pas l'endurance et ne modifie pas la vitesse du serveur.

### Changer de gestionnaire de mana sans accumuler d'abonnements

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # Dans la deuxième phase, nous avertissons uniquement d'une valeur faible.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # Remplacez le gestionnaire ; OnManaLog ne démarre plus.
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- Pendant les deux premières secondes, chaque changement détecté déclenche OnManaLog. Pendant les trois secondes suivantes, OnLowMana est utilisé. L’enregistrement d’un deuxième gestionnaire ne le déclenche pas en soi.
- Le remplacement n’interrompt pas l’ancienne procédure déjà en cours. Ces gestionnaires courts n'utilisent pas les variables locales Main. Si l'imposition de procédures est interdite, le gestionnaire peut refuser le lancement - pour ce mode, cochez Mana directement dans Main.

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
