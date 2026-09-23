# UO.UseProxy

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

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

#### 2. UsesProxy

Sans argument. Lit la configuration de cette session, même hors ligne. Ne change pas le proxy, ne le contacte pas, ne reconnecte pas et ne révèle aucun secret. Full autonome sans proxy géré renvoie les valeurs directes. Modifier le profil et redémarrer sa session pour appliquer les changements ; connexion et transport de jeu utilisent le même profil.

Integer 1 (True) si un proxy est configuré, sinon 0 (False). IF result, result = True ou result = 1 conviennent. True ne prouve ni disponibilité ni authentification.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UsesProxy`.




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

[Русский](API-UO-UseProxy) · [English](API-UO-UseProxy-en) · [Українська](API-UO-UseProxy-uk) · [Français](API-UO-UseProxy-fr) · [Deutsch](API-UO-UseProxy-de) · [Italiano](API-UO-UseProxy-it) · [Español](API-UO-UseProxy-es) · [繁體中文](API-UO-UseProxy-zh-tw) · [日本語](API-UO-UseProxy-ja) · [한국어](API-UO-UseProxy-ko)
