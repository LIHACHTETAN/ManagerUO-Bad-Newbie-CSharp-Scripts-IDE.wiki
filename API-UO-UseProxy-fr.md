# UO.UseProxy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Indique si cette session est configurée pour passer par un proxy.

## Syntaxe exacte

```text
UO.UseProxy() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 (True) si un proxy est configuré, sinon 0 (False). IF result, result = True ou result = 1 conviennent. True ne prouve ni disponibilité ni authentification.

## Comportement

- Sans argument. Lit la configuration de cette session, même hors ligne. Ne change pas le proxy, ne le contacte pas, ne reconnecte pas et ne révèle aucun secret. Full autonome sans proxy géré renvoie les valeurs directes. Modifier le profil et redémarrer sa session pour appliquer les changements ; connexion et transport de jeu utilisent le même profil.

### Fonctions internes : de l’appel au résultat

Sans argument. Lit la configuration de cette session, même hors ligne. Ne change pas le proxy, ne le contacte pas, ne reconnecte pas et ne révèle aucun secret. Full autonome sans proxy géré renvoie les valeurs directes. Modifier le profil et redémarrer sa session pour appliquer les changements ; connexion et transport de jeu utilisent le même profil.

#### 1. ExecuteLegacyManualAlias

Indique si cette session est configurée pour passer par un proxy.

Integer 1 (True) si un proxy est configuré, sinon 0 (False). IF result, result = True ou result = 1 conviennent. True ne prouve ni disponibilité ni authentification.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. Invoke

UsesProxy → Invoke. Sans argument. Lit la configuration de cette session, même hors ligne. Ne change pas le proxy, ne le contacte pas, ne reconnecte pas et ne révèle aucun secret. Full autonome sans proxy géré renvoie les valeurs directes. Modifier le profil et redémarrer sa session pour appliquer les changements ; connexion et transport de jeu utilisent le même profil.

Integer 1 (True) si un proxy est configuré, sinon 0 (False). IF result, result = True ou result = 1 conviennent. True ne prouve ni disponibilité ni authentification.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Invoke`.




## Exemples

### UO.UseProxy — 1

```vb
# UO.UseProxy — 1
#
# Indique si cette session est configurée pour passer par un proxy.
#
# Integer 1 (True) si un proxy est configuré, sinon 0 (False). IF result, result = True ou
# result = 1 conviennent. True ne prouve ni disponibilité ni authentification.

SUB Main()
    # Main renvoie le réglage courant. Avec proxy.example.invalid:1080 : "proxy.example.invalid",
    # 1080, UseProxy = 1. En direct : "", 0, 0. Le domaine est un exemple, pas un proxy disponible.

    RETURN UO.UseProxy()
END SUB
```

**Explication des paramètres et du déroulement:**

- Main renvoie le réglage courant. Avec proxy.example.invalid:1080 : "proxy.example.invalid", 1080, UseProxy = 1. En direct : "", 0, 0. Le domaine est un exemple, pas un proxy disponible.

### UO.UseProxy — 2

```vb
# UO.UseProxy — 2
#
# Indique si cette session est configurée pour passer par un proxy.
#
# Integer 1 (True) si un proxy est configuré, sinon 0 (False). IF result, result = True ou
# result = 1 conviennent. True ne prouve ni disponibilité ni authentification.

SUB Main()
    # RouteLabel compose hôte:port ou "direct" sans lire de compte ou mot de passe.

    RETURN RouteLabel()
END SUB

SUB RouteLabel()
    IF UO.UseProxy() THEN
        RETURN UO.ProxyIP() + ":" + CStr(UO.ProxyPort())
    END IF
    RETURN "direct"
END SUB
```

**Explication des paramètres et du déroulement:**

- RouteLabel compose hôte:port ou "direct" sans lire de compte ou mot de passe.

### UO.UseProxy — 3

```vb
# UO.UseProxy — 3
#
# Indique si cette session est configurée pour passer par un proxy.
#
# Integer 1 (True) si un proxy est configuré, sinon 0 (False). IF result, result = True ou
# result = 1 conviennent. True ne prouve ni disponibilité ni authentification.

SUB Main()
    # RequireRoute reçoit address="proxy.example.invalid", port=1080 et vérifie les trois réglages
    # avant UO.Connect. Une différence renvoie 0 sans connexion. Une correspondance demande la
    # connexion et renvoie 1, sans garantir la réussite. Remplacez les exemples et vérifiez
    # UO.Connected séparément.

    RETURN RequireRoute("proxy.example.invalid",1080)
END SUB

SUB RequireRoute(address,port)
    IF NOT UO.UseProxy() THEN
        RETURN 0
    END IF
    IF UO.ProxyIP() <> address OR UO.ProxyPort() <> port THEN
        RETURN 0
    END IF
    UO.Connect()
    RETURN 1
END SUB
```

**Explication des paramètres et du déroulement:**

- RequireRoute reçoit address="proxy.example.invalid", port=1080 et vérifie les trois réglages avant UO.Connect. Une différence renvoie 0 sans connexion. Une correspondance demande la connexion et renvoie 1, sans garantir la réussite. Remplacez les exemples et vérifiez UO.Connected séparément.

---

[ru](API-UO-UseProxy) · [en](API-UO-UseProxy-en) · [uk](API-UO-UseProxy-uk) · [de](API-UO-UseProxy-de) · [fr](API-UO-UseProxy-fr) · [it](API-UO-UseProxy-it) · [es](API-UO-UseProxy-es) · [zh-tw](API-UO-UseProxy-zh-tw) · [ja](API-UO-UseProxy-ja) · [ko](API-UO-UseProxy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
