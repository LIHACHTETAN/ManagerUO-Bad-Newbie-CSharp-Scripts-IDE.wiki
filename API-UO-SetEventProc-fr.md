# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Attribue une procédure que le client exécutera lorsqu'un état observé change : par exemple, lorsque la santé est perdue, que le mana change ou qu'un nouveau mobile apparaît. Permet de séparer la réaction du cycle principal. L'enregistrement en lui-même ne déclenche rien : le script principal doit continuer à exécuter UO.Wait pour que le moteur compare les états.

## Syntaxe exacte

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## Paramètres

- `Eventname` — Chaîne portant l'un des cinq noms suivants : ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Le cas n’est pas important ; le préfixe ev est acceptable, par exemple evChangeMana. Les espaces autour des bords sont supprimés. Il n'existe pas de catalogue numérique des événements ; un nom arbitraire ne crée pas de nouvel événement.
- `Procname` — La chaîne est le nom de la procédure accessible chargée SUB sans aucun argument requis, par exemple "OnHealthChanged". Le nom est transmis, pas l'appel entre parenthèses. Une ligne vide/espace désabonne cet abonnement. Les préfixes compatibles valides "exec " et "_exec " sont supprimés ; Un nom simple est préférable. La procédure doit être présente dans le script chargé, ne pas être Private et réussir le test.

## Retour

Unit - aucune valeur. Appelez sur une ligne distincte, sans VAR result = et sans comparaison avec True/1. La finalisation de l'enregistrement ne confirme pas que le gestionnaire a été trouvé, démarré ou que le serveur a effectué une action. Si le nom de la procédure n'est pas trouvé sur l'événement, l'appel n'a pas lieu.

## Comportement

- Les deux arguments sont requis. L'abonnement est récurrent : les nouvelles modifications détectées provoquent de nouvelles tentatives de lancement. Dans un script en cours d'exécution, un gestionnaire est affecté à un nom d'événement normalisé ; la réinscription le remplace et met à jour l’instantané initial. SetEventProc(event, "") se désabonne dans le même script. Pour une réaction unique, utilisez SetEvent(event, True, False, "Handler").
- ChangeHitPoints compare le HP self actuel avec l'instantané précédent ; se déclenche à la fois lors de la perte et du rétablissement de la santé. ChangeMana et ChangeStamina réagissent de la même manière dans les deux sens. Il ne s'agit pas seulement de dégâts, de consommation de mana ou de fatigue.
- Death est déclenché lors de la transition vivant → mort. L'enregistrement d'un personnage déjà mort n'appelle pas immédiatement le gestionnaire ; mourir à nouveau après la résurrection peut le déclencher à nouveau.
- SeeNewPlayer compare l'ensemble des mobiles chargés, à l'exclusion de 0 et self. Le nom ne signifie pas tester le joueur réel : cela inclut NPC et les créatures. Un ou plusieurs nouveaux serial par vérification provoquent une tentative de démarrage. Le retour du mobile disparu de l'ensemble chargé peut également être considéré comme une nouvelle apparence. ID n'est pas transmis au gestionnaire - les objets nécessaires doivent être trouvés séparément.
- UO.Wait divise l'attente en intervalles allant jusqu'à 25 ms et vérifie les événements après chacun ; Wait(0) effectue également une vérification. Il s'agit d'interroger l'état disponible plutôt que d'intercepter chaque paquet réseau : des changements et des retours rapides entre les vérifications peuvent être manqués. Dans un cycle de calcul sans UO.Wait ou après l'achèvement de Main, il n'y a pas de surveillance constante.
- Le gestionnaire est lancé via le gestionnaire de procédures, séparément du Main en attente. Ne comptez pas sur une exécution synchrone ou sur le partage du VAR local. La relance d'une procédure déjà en cours et la configuration de la procédure pour interdire le chevauchement des procédures peuvent bloquer le lancement. Gardez les gestionnaires courts ; Lorsque l'interdiction des procédures parallèles est activée, vérifiez l'état directement dans la boucle principale.
- Un abonnement fait référence à une instance d'un script en cours d'exécution. Tirez-le dans Main, qui l'a créé : la commande du même nom dans un gestionnaire lancé séparément modifiera ses propres abonnements. La désinscription n’arrête pas un gestionnaire déjà en cours d’exécution. Utilisez TRY/FINALLY pour une sortie normale ou une erreur gérable ; forcer l'arrêt arrête également l'interrogation ultérieure de ce script.
- Un nom d'événement inconnu et non vide est rejeté avec un message système lors de l'enregistrement. Un nom vide ne fait rien. La présence d'un gestionnaire est vérifiée uniquement lorsqu'elle est déclenchée ; Il est préférable de détecter à l'avance une erreur dans son nom via SubExists et de vérifier le script dans IDE.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Un Procname vide provoque un déclenchement via SetEvent. Non vide permet un abonnement récurrent.

Renvoie Unit et n'appelle pas le gestionnaire lors de l'enregistrement.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

Normalise les noms et enregistre l'instantané initial via CaptureLegacyEventSnapshot.

Un événement non pris en charge ne reste pas actif ; le nouveau gestionnaire remplace l'ancien pour ce nom.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

Lit les HP, mana, stamina, dead et les mobiles chargés, à l'exclusion des self et 0.

Crée des valeurs initiales pour détecter les modifications ultérieures.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

Divise l'attente en intervalles allant jusqu'à 25 ms. Après chaque appel DispatchLegacyEvents ; Zero Wait effectue également une vérification.

Le script donne au client la possibilité de mettre à jour l'état et de gérer l'annulation.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

Compare la nouvelle image avec la précédente. Pour un groupe de nouveaux mobiles, un nouveau serial suffit. Met à jour l'instantané et vérifie la présence de la procédure.

Lorsqu'un changement est détecté, appelle bridge.Exec(handler). Les paramètres d'événement ne sont pas transmis ; l'abonnement récurrent demeure.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

Trouve la procédure chargée et la transmet au gestionnaire.

Si la procédure n'est pas trouvée, le lancement n'a pas lieu.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

Vérifie la disponibilité, les options, l’annulation et les limites de lancement simultané.

Lancement asynchrone ; Unit ne constitue pas une confirmation que le gestionnaire a terminé.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Vous trouverez ci-dessous des scripts autonomes avec le corps complet des gestionnaires, le temps d'observation et le nettoyage. Téléchargez un exemple complet ; les gestionnaires doivent être visibles dans la liste des procédures IDE.


## Exemples

### Surveiller les changements de santé pendant 10 secondes

```vb
SUB OnHealthChanged()
    # Effectué séparément. Nous relisons HP, aucun argument n'est reçu.
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # 40 dans le gestionnaire est le seuil que nous avons sélectionné, pas un paramètre d'événement.
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ms = secondes d'observation 10.
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- ChangeHitPoints regarde HP de son personnage. OnHealthChanged - nommez SUB en dessous/au-dessus de Main dans le même fichier téléchargé. UO.Wait sert des événements ; un deuxième argument vide désactive la répétition.
- Le gestionnaire avertit uniquement et ne sélectionne pas automatiquement le traitement. Lors du changement de HP 60 → 50 → 70, deux réactions sont effectuées ; Ce n'est pas un compteur d'accès.

### Surveillez votre mana et votre endurance pendant la préparation

```vb
SUB OnManaChanged()
    # Le seuil propre au script ne garantit pas la possibilité d'un quelconque casting.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # Nous supprimons les deux abonnements du même Main.
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- evChangeMana et ChangeMana forment un seul événement. Il existe deux abonnements indépendants et deux gestionnaires différents, et non deux gestionnaires portant le même nom. Les seuils 20 et 10 peuvent être modifiés.
- L'attente dure 5 secondes. La récupération des ressources est également détectée, mais IF n'émet pas d'avertissement lorsque la valeur est déjà supérieure au seuil.

### Remarquez le nouveau mobiles, puis désactivez la surveillance

```vb
SUB OnMobileAppeared()
    # Ce n’est pas forcément un joueur ni forcément un adversaire.
    # Nous obtenons la liste actuelle ; ce n'est pas une liste de nouveaux.
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # On attend encore une seconde : cet abonnement n'exécute plus le handler.
    UO.Wait(1000)
END SUB
```

**Explication des paramètres et du déroulement:**

- SeeNewPlayer détecte l'occurrence de serial dans l'ensemble chargé mobiles, y compris NPC. Charger cinq créatures à la fois ne garantit pas cinq invocations.
- GetMobiles() - lecture séparée de l'ensemble actuel, et non ID de l'événement. Pour sélectionner un ennemi, des conditions explicites sont nécessaires ; l’exemple n’attaque intentionnellement personne.

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
