# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la latence du serveur de jeu : sans argument, dernière mesure ; avec délai, nouvelle réponse.

## Syntaxe exacte

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## Paramètres

- `timeout` — timeout / timeoutMS : attente par tentative en millisecondes, convertie en Integer avec minimum 0. À 0, une requête peut partir mais sans attente. Ce n’est pas un délai infini.

## Retour

Integer en millisecondes : >= 0 est une mesure, même 0 ms. -1 signifie indisponible ; avec délai, requête impossible ou réponse trop tardive. Ce n’est pas Boolean : 0 n’est pas un échec, -1 pas un succès.

## Comportement

- GetPing() n’envoie rien et lit immédiatement le dernier ServerPing. Une ancienne mesure ne prouve pas une connexion saine maintenant. C’est l’écho serveur, pas l’indicateur lissé/de secours TCP ni ICMP Ping(host). GetPing(timeout) attend une nouvelle réponse puis lit la dernière mesure serveur.
- L’attente retarde le script appelant, sans confirmer une action de jeu. Ni reconnexion ni changement réseau. Un serveur peut ignorer l’écho : un échec ne prouve pas une déconnexion. L’ordonnancement influe sur la durée. Évitez une sonde par image ; arrêter le script interrompt l’attente.
- [UO.GetPing](API-UO-GetPing-fr) · [UO.CheckLag](API-UO-CheckLag-fr) · [UO.IsOnline](API-UO-IsOnline-fr)

### Fonctions internes : de l’appel au résultat

Lit la latence du serveur de jeu : sans argument, dernière mesure ; avec délai, nouvelle réponse.

#### 1. GetPing

timeout

GetPing() n’envoie rien et lit immédiatement le dernier ServerPing. Une ancienne mesure ne prouve pas une connexion saine maintenant. C’est l’écho serveur, pas l’indicateur lissé/de secours TCP ni ICMP Ping(host). GetPing(timeout) attend une nouvelle réponse puis lit la dernière mesure serveur.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetPing`.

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

### GetPing — 1

```vb
# GetPing — 1
#
# Lit la latence du serveur de jeu : sans argument, dernière mesure ; avec délai, nouvelle
# réponse.
#
# Integer en millisecondes : >= 0 est une mesure, même 0 ms. -1 signifie indisponible ; avec
# délai, requête impossible ou réponse trop tardive. Ce n’est pas Boolean : 0 n’est pas un
# échec, -1 pas un succès.

SUB Main()
    # Cache sans trafic nouveau : seuil 250 ms, attente du script de 50 ou 200 ms. Une mesure
    # inconnue est traitée séparément. Valeurs d’exemple, pas limites universelles du serveur.

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**Explication des paramètres et du déroulement:**

- Cache sans trafic nouveau : seuil 250 ms, attente du script de 50 ou 200 ms. Une mesure inconnue est traitée séparément. Valeurs d’exemple, pas limites universelles du serveur.

### GetPing — 2

```vb
# GetPing — 2
#
# Lit la latence du serveur de jeu : sans argument, dernière mesure ; avec délai, nouvelle
# réponse.
#
# Integer en millisecondes : >= 0 est une mesure, même 0 ms. -1 signifie indisponible ; avec
# délai, requête impossible ou réponse trop tardive. Ce n’est pas Boolean : 0 n’est pas un
# échec, -1 pas un succès.

SUB Main()
    # 1000 est le délai de réponse en millisecondes. -1 termine la procédure. Une mesure réussie
    # autorise une requête Hiding séparée, sans en confirmer le succès.

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**Explication des paramètres et du déroulement:**

- 1000 est le délai de réponse en millisecondes. -1 termine la procédure. Une mesure réussie autorise une requête Hiding séparée, sans en confirmer le succès.

### GetPing — 3

```vb
# GetPing — 3
#
# Lit la latence du serveur de jeu : sans argument, dernière mesure ; avec délai, nouvelle
# réponse.
#
# Integer en millisecondes : >= 0 est une mesure, même 0 ms. -1 signifie indisponible ; avec
# délai, requête impossible ou réponse trop tardive. Ce n’est pas Boolean : 0 n’est pas un
# échec, -1 pas un succès.

SUB Main()
    # MeanPing(samples, timeoutMs) complète : trois tentatives de 500 ms ; échecs exclus de la
    # moyenne, -1 si aucun succès. samples : 1–10 ; WAIT(100) espace les requêtes.

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- MeanPing(samples, timeoutMs) complète : trois tentatives de 500 ms ; échecs exclus de la moyenne, -1 si aucun succès. samples : 1–10 ; WAIT(100) espace les requêtes.

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
