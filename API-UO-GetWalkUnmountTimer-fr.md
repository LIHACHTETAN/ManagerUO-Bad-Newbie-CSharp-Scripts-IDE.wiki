# UO.GetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Mode : marche à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant un ralentissement temporaire.

## Syntaxe exacte

```text
UO.GetWalkUnmountTimer() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer : 400..2000 ms, valeur initiale 400. Délai configuré, pas un Boolean, ping, FPS, serial ou temps de réponse serveur mesuré. Aucun argument.

## Comportement

- Seul ce mode change ; les trois autres ont leur propre délai. La commande ne déplace pas le personnage, ne le fait pas monter et ne choisit pas marche ou course.
- Le client partage ce réglage entre déplacements manuels, trajets de carte et scripts. Sauvegardez puis rétablissez toute modification temporaire ; évitez les changements concurrents.
- Le mode de vitesse du serveur et le vol influencent aussi le mode de déplacement. Obstacles, rotations, confirmations et réseau peuvent augmenter la durée. Les images manquées ne provoquent pas de rafale accélérée de rattrapage.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l’appel au résultat

Mode : marche à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant un ralentissement temporaire.

#### 1. ExecuteClientApiCompatibility

state.WalkUnmountTimer

Lit la propriété d’état correspondante, sans paquet ni attente. La restauration d’état impose aussi le minimum.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

PlayerMobile.Walk impose l’intervalle, la limite de file et le prochain instant autorisé. Un FPS plus élevé ne raccourcit pas ce délai. Le réglage lui-même n’envoie aucun paquet de mouvement.


## Exemples

### Lire le délai

```vb
# Lire le délai
#
# Mode : marche à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant
# un ralentissement temporaire.
#
# Integer : 400..2000 ms, valeur initiale 400. Délai configuré, pas un Boolean, ping, FPS,
# serial ou temps de réponse serveur mesuré. Aucun argument.

SUB Main()
    # Sans arguments. delayMs contient le délai de ce mode seulement.

    # Sans arguments. delayMs contient le délai de ce mode seulement.
    VAR delayMs = UO.GetWalkUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Explication des paramètres et du déroulement:**

- Sans arguments. delayMs contient le délai de ce mode seulement.

### Estimer cinq pas

```vb
# Estimer cinq pas
#
# Mode : marche à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant
# un ralentissement temporaire.
#
# Integer : 400..2000 ms, valeur initiale 400. Délai configuré, pas un Boolean, ping, FPS,
# serial ou temps de réponse serveur mesuré. Aucun argument.

SUB Main()
    # steps=5 est une variable locale de l’exemple. Le produit estime la part des délais, pas une
    # heure d’arrivée garantie ni un délai maximal du trajet.

    # steps=5 est une variable locale de l’exemple. Le produit estime la part des délais, pas une heure d’arrivée garantie ni un délai maximal du trajet.
    VAR steps = 5
    VAR delayMs = UO.GetWalkUnmountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**Explication des paramètres et du déroulement:**

- steps=5 est une variable locale de l’exemple. Le produit estime la part des délais, pas une heure d’arrivée garantie ni un délai maximal du trajet.

### Rétablir la vitesse standard

```vb
# Rétablir la vitesse standard
#
# Mode : marche à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant
# un ralentissement temporaire.
#
# Integer : 400..2000 ms, valeur initiale 400. Délai configuré, pas un Boolean, ping, FPS,
# serial ou temps de réponse serveur mesuré. Aucun argument.

SUB Main()
    # Value=400 ms rétablit ce mode sans lancer un trajet ni modifier les autres.

    # Value=400 ms rétablit ce mode sans lancer un trajet ni modifier les autres.
    VAR previous = UO.GetWalkUnmountTimer()
    IF previous > 400 THEN
        UO.SetWalkUnmountTimer(400)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Value=400 ms rétablit ce mode sans lancer un trajet ni modifier les autres.

---

[ru](API-UO-GetWalkUnmountTimer) · [en](API-UO-GetWalkUnmountTimer-en) · [uk](API-UO-GetWalkUnmountTimer-uk) · [de](API-UO-GetWalkUnmountTimer-de) · [fr](API-UO-GetWalkUnmountTimer-fr) · [it](API-UO-GetWalkUnmountTimer-it) · [es](API-UO-GetWalkUnmountTimer-es) · [zh-tw](API-UO-GetWalkUnmountTimer-zh-tw) · [ja](API-UO-GetWalkUnmountTimer-ja) · [ko](API-UO-GetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
