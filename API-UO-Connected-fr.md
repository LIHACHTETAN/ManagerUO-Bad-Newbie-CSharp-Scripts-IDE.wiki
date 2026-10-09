# UO.Connected

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie si la session actuelle est entrée dans le monde et si sa connexion de jeu est ouverte. À utiliser avant une action du personnage ou pendant l’attente de connexion.

## Syntaxe exacte

```text
UO.Connected() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer. 1 exige simultanément joueur, carte chargée et socket de jeu actif ; sinon 0. Une fenêtre ouverte, une liste de personnages ou un socket TCP pendant la connexion ne suffit pas. Integer Boolean : 1 = TRUE, 0 = FALSE. Comparez avec des nombres ou des constantes logiques sans guillemets.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Aucun paramètre : ne pas passer serial, type, nom ou IP. UO.Online(), UO.Connected() et UO.IsOnline() testent la même condition pour ce propriétaire de session, pas un autre profil du gestionnaire.
- Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

### Fonctions internes : de l’appel au résultat

Voici les véritables étapes internes C#. ReadState est une fonction auxiliaire entièrement définie dans l’exemple, pas une commande intégrée cachée.

#### 1. ExecuteClientApiCompatibility

`UO.Connected()` → `bridge.IsOnline()`.

Aucun paramètre : ne pas passer serial, type, nom ou IP. UO.Online(), UO.Connected() et UO.IsOnline() testent la même condition pour ce propriétaire de session, pas un autre profil du gestionnaire.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsOnline

IsOnline évalue World.InGame && NetClient.Socket.IsConnected dans le thread de session. World.InGame exige Player et Map. Le résultat devient 1 ou 0.

Invoke lit dans le thread du jeu ; un thread de travail attend le traitement par le gestionnaire. L’annulation du script interrompt cette attente. Aucun délai ni appel réseau supplémentaire.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsOnline`.

Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.


## Exemples

### Ne pas utiliser une compétence hors ligne

```vb
# Ne pas utiliser une compétence hors ligne
#
# Vérifie si la session actuelle est entrée dans le monde et si sa connexion de jeu est ouverte.
# À utiliser avant une action du personnage ou pendant l’attente de connexion.
#
# Integer. 1 exige simultanément joueur, carte chargée et socket de jeu actif ; sinon 0. Une
# fenêtre ouverte, une liste de personnages ou un socket TCP pendant la connexion ne suffit pas.
# Integer Boolean : 1 = TRUE, 0 = FALSE. Comparez avec des nombres ou des constantes logiques
# sans guillemets.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # FALSE vaut 0. RETURN quitte Main avant UseSkill. Hiding est son seul argument, le nom de
    # compétence. Avec 1, seule l’utilisation est demandée ; personnage et serveur décident de la
    # réussite.
    # Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La
    # connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.

    If UO.Connected() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**Explication des paramètres et du déroulement:**

- FALSE vaut 0. RETURN quitte Main avant UseSkill. Hiding est son seul argument, le nom de compétence. Avec 1, seule l’utilisation est demandée ; personnage et serveur décident de la réussite.
- Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.

### Demander la connexion hors ligne

```vb
# Demander la connexion hors ligne
#
# Vérifie si la session actuelle est entrée dans le monde et si sa connexion de jeu est ouverte.
# À utiliser avant une action du personnage ou pendant l’attente de connexion.
#
# Integer. 1 exige simultanément joueur, carte chargée et socket de jeu actif ; sinon 0. Une
# fenêtre ouverte, une liste de personnages ou un socket TCP pendant la connexion ne suffit pas.
# Integer Boolean : 1 = TRUE, 0 = FALSE. Comparez avec des nombres ou des constantes logiques
# sans guillemets.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # La comparaison avec 0 teste la connexion, pas le réglage de reconnexion automatique. Connect
    # sans argument utilise les réglages enregistrés sans attendre l’entrée. Une demande répétée
    # pendant la connexion ne doit pas créer une autre session.
    # Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La
    # connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.

    If UO.Connected() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Explication des paramètres et du déroulement:**

- La comparaison avec 0 teste la connexion, pas le réglage de reconnexion automatique. Connect sans argument utilise les réglages enregistrés sans attendre l’entrée. Une demande répétée pendant la connexion ne doit pas créer une autre session.
- Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.

### Attendre le monde avec un délai limité

```vb
# Attendre le monde avec un délai limité
#
# Vérifie si la session actuelle est entrée dans le monde et si sa connexion de jeu est ouverte.
# À utiliser avant une action du personnage ou pendant l’attente de connexion.
#
# Integer. 1 exige simultanément joueur, carte chargée et socket de jeu actif ; sinon 0. Une
# fenêtre ouverte, une liste de personnages ou un socket TCP pendant la connexion ne suffit pas.
# Integer Boolean : 1 = TRUE, 0 = FALSE. Comparez avec des nombres ou des constantes logiques
# sans guillemets.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # WaitForWorld(timeoutMs) est une fonction utilisateur entièrement définie. 5000 est le budget
    # en ms, WAIT(50) l’intervalle. Une valeur négative renvoie FALSE ; 0 accepte uniquement un
    # monde déjà prêt. Timer donne des secondes, donc multiplication par 1000. Désactiver auparavant
    # la pause automatique, sinon Main quitte. La fonction ne demande pas Connect et n’annule pas
    # une connexion en cours à expiration.
    # Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La
    # connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Connected()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**Explication des paramètres et du déroulement:**

- WaitForWorld(timeoutMs) est une fonction utilisateur entièrement définie. 5000 est le budget en ms, WAIT(50) l’intervalle. Une valeur négative renvoie FALSE ; 0 accepte uniquement un monde déjà prêt. Timer donne des secondes, donc multiplication par 1000. Désactiver auparavant la pause automatique, sinon Main quitte. La fonction ne demande pas Connect et n’annule pas une connexion en cours à expiration.
- Lit uniquement l’état local. Aucun ping, connexion, reprise de script ou test Internet. La connexion peut changer après lecture ; 1 ne garantit pas la réussite de l’action suivante.

---

[ru](API-UO-Connected) · [en](API-UO-Connected-en) · [uk](API-UO-Connected-uk) · [de](API-UO-Connected-de) · [fr](API-UO-Connected-fr) · [it](API-UO-Connected-it) · [es](API-UO-Connected-es) · [zh-tw](API-UO-Connected-zh-tw) · [ja](API-UO-Connected-ja) · [ko](API-UO-Connected-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
