# UO.SetRunUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Mode : course à pied. Règle l’intervalle des pas pour ralentir ou rétablir la vitesse standard. Ne permet pas de dépasser la cadence standard.

## Syntaxe exacte

```text
UO.SetRunUnmountTimer(Value:Any) -> Unit
```

## Paramètres

- `Value` — Entier obligatoire en millisecondes, 200..2000. Les valeurs inférieures, dont zéro et les nombres négatifs, deviennent 200 ; les valeurs supérieures à 2000 deviennent 2000.

## Retour

Unit : aucune valeur. Appeler dans une instruction séparée. UO.GetRunUnmountTimer() lit le réglage appliqué. Ce réglage ne confirme pas un déplacement.

## Comportement

- Seul ce mode change ; les trois autres ont leur propre délai. La commande ne déplace pas le personnage, ne le fait pas monter et ne choisit pas marche ou course.
- Le client partage ce réglage entre déplacements manuels, trajets de carte et scripts. Sauvegardez puis rétablissez toute modification temporaire ; évitez les changements concurrents.
- Le mode de vitesse du serveur et le vol influencent aussi le mode de déplacement. Obstacles, rotations, confirmations et réseau peuvent augmenter la durée. Les images manquées ne provoquent pas de rafale accélérée de rattrapage.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l’appel au résultat

Mode : course à pied. Règle l’intervalle des pas pour ralentir ou rétablir la vitesse standard. Ne permet pas de dépasser la cadence standard.

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Convertit Value en Integer et le borne. SetMovementTimers transmet les quatre délais au thread du jeu. ConfigureYokoMovementTimers vérifie encore les limites.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Convertit Value en Integer et le borne. SetMovementTimers transmet les quatre délais au thread du jeu. ConfigureYokoMovementTimers vérifie encore les limites.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Convertit Value en Integer et le borne. SetMovementTimers transmet les quatre délais au thread du jeu. ConfigureYokoMovementTimers vérifie encore les limites.

Source du projet: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; fonction `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk impose l’intervalle, la limite de file et le prochain instant autorisé. Un FPS plus élevé ne raccourcit pas ce délai. Le réglage lui-même n’envoie aucun paquet de mouvement.

Source du projet: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; fonction `Walk`.

PlayerMobile.Walk impose l’intervalle, la limite de file et le prochain instant autorisé. Un FPS plus élevé ne raccourcit pas ce délai. Le réglage lui-même n’envoie aucun paquet de mouvement.


## Exemples

### Rétablir la vitesse standard

```vb
# Rétablir la vitesse standard
#
# Mode : course à pied. Règle l’intervalle des pas pour ralentir ou rétablir la vitesse
# standard. Ne permet pas de dépasser la cadence standard.
#
# Unit : aucune valeur. Appeler dans une instruction séparée. UO.GetRunUnmountTimer() lit le
# réglage appliqué. Ce réglage ne confirme pas un déplacement.

SUB Main()
    # Value=200 ms rétablit ce mode sans lancer un trajet ni modifier les autres.

    # Value=200 ms rétablit ce mode sans lancer un trajet ni modifier les autres.
    UO.SetRunUnmountTimer(200)
END SUB
```

**Explication des paramètres et du déroulement:**

- Value=200 ms rétablit ce mode sans lancer un trajet ni modifier les autres.

### Ralentir temporairement une demande

```vb
# Ralentir temporairement une demande
#
# Mode : course à pied. Règle l’intervalle des pas pour ralentir ou rétablir la vitesse
# standard. Ne permet pas de dépasser la cadence standard.
#
# Unit : aucune valeur. Appeler dans une instruction séparée. UO.GetRunUnmountTimer() lit le
# réglage appliqué. Ce réglage ne confirme pas un déplacement.

SUB Main()
    # Value=300 ajoute 100 ms. Direction=2 signifie est ; Running=TRUE. Choisissez une direction
    # libre ; pour un mode à monture, le personnage doit déjà être monté. Step renvoie 7 pour une
    # demande confirmée ou une simple rotation : ni Boolean ni preuve d’un changement de case.
    # FINALLY rétablit le délai après la fin normale ou le traitement d’une erreur.

    # Ralentir temporairement une demande
    VAR previous = UO.GetRunUnmountTimer()
    TRY
        UO.SetRunUnmountTimer(300)
        # Direction=2, Running=TRUE; 7: confirmed / turn only.
        VAR result = UO.Step(2, TRUE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetRunUnmountTimer(previous)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- Value=300 ajoute 100 ms. Direction=2 signifie est ; Running=TRUE. Choisissez une direction libre ; pour un mode à monture, le personnage doit déjà être monté. Step renvoie 7 pour une demande confirmée ou une simple rotation : ni Boolean ni preuve d’un changement de case. FINALLY rétablit le délai après la fin normale ou le traitement d’une erreur.

### Vérifier la limite basse

```vb
# Vérifier la limite basse
#
# Mode : course à pied. Règle l’intervalle des pas pour ralentir ou rétablir la vitesse
# standard. Ne permet pas de dépasser la cadence standard.
#
# Unit : aucune valeur. Appeler dans une instruction séparée. UO.GetRunUnmountTimer() lit le
# réglage appliqué. Ce réglage ne confirme pas un déplacement.

SUB Main()
    # Value=1 est ramené à 200. L’exemple ne demande aucun déplacement et restaure le réglage
    # initial.

    # Vérifier la limite basse
    VAR previous = UO.GetRunUnmountTimer()
    TRY
        UO.SetRunUnmountTimer(1)
        VAR applied = UO.GetRunUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetRunUnmountTimer(previous)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- Value=1 est ramené à 200. L’exemple ne demande aucun déplacement et restaure le réglage initial.

---

[ru](API-UO-SetRunUnmountTimer) · [en](API-UO-SetRunUnmountTimer-en) · [uk](API-UO-SetRunUnmountTimer-uk) · [de](API-UO-SetRunUnmountTimer-de) · [fr](API-UO-SetRunUnmountTimer-fr) · [it](API-UO-SetRunUnmountTimer-it) · [es](API-UO-SetRunUnmountTimer-es) · [zh-tw](API-UO-SetRunUnmountTimer-zh-tw) · [ja](API-UO-SetRunUnmountTimer-ja) · [ko](API-UO-SetRunUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
