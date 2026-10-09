# UO.GetRunUnMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Mode : course à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant un ralentissement temporaire.

## Syntaxe exacte

```text
UO.GetRunUnMountTimer() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer : 200..2000 ms, valeur initiale 200. Délai configuré, pas un Boolean, ping, FPS, serial ou temps de réponse serveur mesuré. Aucun argument.

## Comportement

- Seul ce mode change ; les trois autres ont leur propre délai. La commande ne déplace pas le personnage, ne le fait pas monter et ne choisit pas marche ou course.
- Le client partage ce réglage entre déplacements manuels, trajets de carte et scripts. Sauvegardez puis rétablissez toute modification temporaire ; évitez les changements concurrents.
- Le mode de vitesse du serveur et le vol influencent aussi le mode de déplacement. Obstacles, rotations, confirmations et réseau peuvent augmenter la durée. Les images manquées ne provoquent pas de rafale accélérée de rattrapage.

### Fonctions internes : de l’appel au résultat

Mode : course à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant un ralentissement temporaire.

#### 1. ExecuteClientApiCompatibility

state.RunUnmountTimer

Lit la propriété d’état correspondante, sans paquet ni attente. La restauration d’état impose aussi le minimum.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

PlayerMobile.Walk impose l’intervalle, la limite de file et le prochain instant autorisé. Un FPS plus élevé ne raccourcit pas ce délai. Le réglage lui-même n’envoie aucun paquet de mouvement.


## Exemples

### Lire le délai

```vb
# Lire le délai
#
# Mode : course à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant
# un ralentissement temporaire.
#
# Integer : 200..2000 ms, valeur initiale 200. Délai configuré, pas un Boolean, ping, FPS,
# serial ou temps de réponse serveur mesuré. Aucun argument.

SUB Main()
    # Sans arguments. delayMs contient le délai de ce mode seulement.

    # Sans arguments. delayMs contient le délai de ce mode seulement.
    VAR delayMs = UO.GetRunUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Explication des paramètres et du déroulement:**

- Sans arguments. delayMs contient le délai de ce mode seulement.

### Estimer cinq pas

```vb
# Estimer cinq pas
#
# Mode : course à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant
# un ralentissement temporaire.
#
# Integer : 200..2000 ms, valeur initiale 200. Délai configuré, pas un Boolean, ping, FPS,
# serial ou temps de réponse serveur mesuré. Aucun argument.

SUB Main()
    # steps=5 est une variable locale de l’exemple. Le produit estime la part des délais, pas une
    # heure d’arrivée garantie ni un délai maximal du trajet.

    # steps=5 est une variable locale de l’exemple. Le produit estime la part des délais, pas une heure d’arrivée garantie ni un délai maximal du trajet.
    VAR steps = 5
    VAR delayMs = UO.GetRunUnmountTimer()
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
# Mode : course à pied. Lit l’intervalle de pas configuré en millisecondes. Conservez-le avant
# un ralentissement temporaire.
#
# Integer : 200..2000 ms, valeur initiale 200. Délai configuré, pas un Boolean, ping, FPS,
# serial ou temps de réponse serveur mesuré. Aucun argument.

SUB Main()
    # Value=200 ms rétablit ce mode sans lancer un trajet ni modifier les autres.

    # Value=200 ms rétablit ce mode sans lancer un trajet ni modifier les autres.
    VAR previous = UO.GetRunUnmountTimer()
    IF previous > 200 THEN
        UO.SetRunUnmountTimer(200)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Value=200 ms rétablit ce mode sans lancer un trajet ni modifier les autres.

---

[ru](API-UO-GetRunUnMountTimer) · [en](API-UO-GetRunUnMountTimer-en) · [uk](API-UO-GetRunUnMountTimer-uk) · [de](API-UO-GetRunUnMountTimer-de) · [fr](API-UO-GetRunUnMountTimer-fr) · [it](API-UO-GetRunUnMountTimer-it) · [es](API-UO-GetRunUnMountTimer-es) · [zh-tw](API-UO-GetRunUnMountTimer-zh-tw) · [ja](API-UO-GetRunUnMountTimer-ja) · [ko](API-UO-GetRunUnMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
