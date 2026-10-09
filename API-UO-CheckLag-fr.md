# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie l’arrivée d’une nouvelle réponse serveur à temps, par exemple avant de continuer après un retard réseau.

## Syntaxe exacte

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## Paramètres

- `timeout` — timeout / timeoutMS : attente par tentative en millisecondes, convertie en Integer avec minimum 0. À 0, une requête peut partir mais sans attente. Ce n’est pas un délai infini.
- `timeoutMS` — timeout / timeoutMS : attente par tentative en millisecondes, convertie en Integer avec minimum 0. À 0, une requête peut partir mais sans attente. Ce n’est pas un délai infini.
- `retries` — retries est le nombre TOTAL de tentatives, pas les répétitions supplémentaires. Integer, minimum 1. (250, 3) : au plus trois tentatives de 250 ms, arrêt au premier succès.

## Retour

Integer Boolean : 1 = TRUE pour une réponse nouvelle, 0 = FALSE si requête impossible ou délai expiré. La forme Any à un argument renvoie aussi cet Integer, pas une latence ou un nombre de tentatives.

## Comportement

- CheckLag() : une tentative jusqu’à 10000 ms. CheckLag(timeoutMS) : une tentative avec ce délai. CheckLag(timeout, retries) : répétition jusqu’au succès ou épuisement du total.
- L’attente retarde le script appelant, sans confirmer une action de jeu. Ni reconnexion ni changement réseau. Un serveur peut ignorer l’écho : un échec ne prouve pas une déconnexion. L’ordonnancement influe sur la durée. Évitez une sonde par image ; arrêter le script interrompt l’attente.
- [UO.GetPing](API-UO-GetPing-fr) · [UO.CheckLag](API-UO-CheckLag-fr) · [UO.IsOnline](API-UO-IsOnline-fr)

### Fonctions internes : de l’appel au résultat

Vérifie l’arrivée d’une nouvelle réponse serveur à temps, par exemple avant de continuer après un retard réseau.

#### 1. CheckLag

timeout, retries

CheckLag() : une tentative jusqu’à 10000 ms. CheckLag(timeoutMS) : une tentative avec ce délai. CheckLag(timeout, retries) : répétition jusqu’au succès ou épuisement du total.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CheckLag`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing vérifie monde et connexion sur le thread du jeu, envoie un jeton via SendPingProbe puis attend son nouvel écho par Wait de 10 ms maximum. PingReceived actualise ServerPing. Un délai expiré ne réutilise pas une ancienne mesure réussie.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing vérifie monde et connexion sur le thread du jeu, envoie un jeton via SendPingProbe puis attend son nouvel écho par Wait de 10 ms maximum. PingReceived actualise ServerPing. Un délai expiré ne réutilise pas une ancienne mesure réussie.

Source du projet: `src/ClassicUO.Client/Network/NetStatistics.cs`; fonction `PingReceived`.

L’attente retarde le script appelant, sans confirmer une action de jeu. Ni reconnexion ni changement réseau. Un serveur peut ignorer l’écho : un échec ne prouve pas une déconnexion. L’ordonnancement influe sur la durée. Évitez une sonde par image ; arrêter le script interrompt l’attente.


## Exemples

### CheckLag — 1

```vb
# CheckLag — 1
#
# Vérifie l’arrivée d’une nouvelle réponse serveur à temps, par exemple avant de continuer après
# un retard réseau.
#
# Integer Boolean : 1 = TRUE pour une réponse nouvelle, 0 = FALSE si requête impossible ou délai
# expiré. La forme Any à un argument renvoie aussi cet Integer, pas une latence ou un nombre de
# tentatives.

SUB Main()
    # Sans paramètres, l’attente peut durer dix secondes. TRUE signifie nouvel écho. Hiding est une
    # requête séparée que le jeu peut refuser.

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Sans paramètres, l’attente peut durer dix secondes. TRUE signifie nouvel écho. Hiding est une requête séparée que le jeu peut refuser.

### CheckLag — 2

```vb
# CheckLag — 2
#
# Vérifie l’arrivée d’une nouvelle réponse serveur à temps, par exemple avant de continuer après
# un retard réseau.
#
# Integer Boolean : 1 = TRUE pour une réponse nouvelle, 0 = FALSE si requête impossible ou délai
# expiré. La forme Any à un argument renvoie aussi cet Integer, pas une latence ou un nombre de
# tentatives.

SUB Main()
    # 250 est l’attente par tentative, 3 le total. Un succès arrête les répétitions ; 0 empêche la
    # suite. Ce n’est ni une mesure de 250 ms ni trois tentatives supplémentaires.

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**Explication des paramètres et du déroulement:**

- 250 est l’attente par tentative, 3 le total. Un succès arrête les répétitions ; 0 empêche la suite. Ce n’est ni une mesure de 250 ms ni trois tentatives supplémentaires.

### CheckLag — 3

```vb
# CheckLag — 3
#
# Vérifie l’arrivée d’une nouvelle réponse serveur à temps, par exemple avant de continuer après
# un retard réseau.
#
# Integer Boolean : 1 = TRUE pour une réponse nouvelle, 0 = FALSE si requête impossible ou délai
# expiré. La forme Any à un argument renvoie aussi cet Integer, pas une latence ou un nombre de
# tentatives.

SUB Main()
    # CanContinue(timeoutMs, attempts) vérifie UO.IsOnline puis une nouvelle réponse. Ici FALSE = 0.
    # Les 500 ms et deux tentatives sont distincts ; aucune reconnexion automatique.

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- CanContinue(timeoutMs, attempts) vérifie UO.IsOnline puis une nouvelle réponse. Ici FALSE = 0. Les 500 ms et deux tentatives sont distincts ; aucune reconnexion automatique.

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
