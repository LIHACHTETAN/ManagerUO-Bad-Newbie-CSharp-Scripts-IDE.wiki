# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie la date de la dernière perte de connexion au jeu. Sert au diagnostic et à estimer la durée d’une connexion terminée, pas à compter les tentatives.

## Syntaxe exacte

```text
UO.DisconnectedTime() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Decimal : jours depuis 1899-12-30 avec fraction de jour. Après une perte : instant où le client l’a constatée ; avant la première perte : création du propriétaire de session. Ni indicateur hors ligne ni millisecondes.

## Comportement

- Aucun argument. Les scripts du même propriétaire de session partagent l’historique ; démarrage tardif, pause et fermeture de l’IDE ne le changent pas. Un nouveau processus repart de zéro ; ce n’est pas un journal exhaustif.
- Un échec de connexion sans entrée dans le monde n’est pas une connexion réussie. Des vérifications hors ligne répétées ne modifient pas la date de perte. Utiliser UO.Connected() pour l’état actuel, pas une date non nulle.
- Horloge locale de l’ordinateur. Différence multipliée par 86400 = secondes calendaires ; changement d’horloge ou de fuseau peut la fausser. Utiliser Timer() monotone pour les délais. Des appels séparés ne constituent pas un instantané atomique ; la date n’est pas un identifiant unique.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

### Fonctions internes : de l’appel au résultat

Étapes internes C# réelles. Les fonctions utilisateur sont définies intégralement dans les exemples.

#### 1. EnterWorld

EnterWorld enregistre l’entrée ; Update détecte la perte de transport ; Clear enregistre la sortie avant le nettoyage du monde, en conservant l’historique.

Aucun argument. Les scripts du même propriétaire de session partagent l’historique ; démarrage tardif, pause et fermeture de l’IDE ne le changent pas. Un nouveau processus repart de zéro ; ce n’est pas un journal exhaustif.

Source du projet: `src/ClassicUO.Client/Network/PacketHandlers.cs`; fonction `EnterWorld`.

#### 2. Update

EnterWorld enregistre l’entrée ; Update détecte la perte de transport ; Clear enregistre la sortie avant le nettoyage du monde, en conservant l’historique.

Aucun argument. Les scripts du même propriétaire de session partagent l’historique ; démarrage tardif, pause et fermeture de l’IDE ne le changent pas. Un nouveau processus repart de zéro ; ce n’est pas un journal exhaustif.

Source du projet: `src/ClassicUO.Client/Game/World.cs`; fonction `Update`.

#### 3. Clear

EnterWorld enregistre l’entrée ; Update détecte la perte de transport ; Clear enregistre la sortie avant le nettoyage du monde, en conservant l’historique.

Un échec de connexion sans entrée dans le monde n’est pas une connexion réussie. Des vérifications hors ligne répétées ne modifient pas la date de perte. Utiliser UO.Connected() pour l’état actuel, pas une date non nulle.

Source du projet: `src/ClassicUO.Client/Game/World.cs`; fonction `Clear`.

#### 4. Observe

Observe ne modifie la date que lors d’une transition connecté/hors ligne. Le constructeur initialise la date de perte et laisse vide celle d’entrée.

Un échec de connexion sans entrée dans le monde n’est pas une connexion réussie. Des vérifications hors ligne répétées ne modifient pas la date de perte. Utiliser UO.Connected() pour l’état actuel, pas une date non nulle.

Source du projet: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; fonction `Observe`.

#### 5. GetConnectionTimes

Le pont lit les deux dates dans le thread de session. Runtime remplace les anciennes données du script restauré par cet historique et convertit DateTime via ToOADate.

Aucun argument. Les scripts du même propriétaire de session partagent l’historique ; démarrage tardif, pause et fermeture de l’IDE ne le changent pas. Un nouveau processus repart de zéro ; ce n’est pas un journal exhaustif.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetConnectionTimes`.

#### 6. UpdateConnectionState

Le pont lit les deux dates dans le thread de session. Runtime remplace les anciennes données du script restauré par cet historique et convertit DateTime via ToOADate.

Decimal : jours depuis 1899-12-30 avec fraction de jour. Après une perte : instant où le client l’a constatée ; avant la première perte : création du propriétaire de session. Ni indicateur hors ligne ni millisecondes.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UpdateConnectionState`.

Horloge locale de l’ordinateur. Différence multipliée par 86400 = secondes calendaires ; changement d’horloge ou de fuseau peut la fausser. Utiliser Timer() monotone pour les délais. Des appels séparés ne constituent pas un instantané atomique ; la date n’est pas un identifiant unique.


## Exemples

### Estimer la durée d’une connexion terminée

```vb
# Estimer la durée d’une connexion terminée
#
# Renvoie la date de la dernière perte de connexion au jeu. Sert au diagnostic et à estimer la
# durée d’une connexion terminée, pas à compter les tentatives.
#
# Decimal : jours depuis 1899-12-30 avec fraction de jour. Après une perte : instant où le
# client l’a constatée ; avant la première perte : création du propriétaire de session. Ni
# indicateur hors ligne ni millisecondes.

SUB Main()
    # CompletedConnectionSeconds() renvoie des secondes ou -1 si aucune connexion terminée n’existe
    # ou si l’entrée a changé entre les lectures. 86400 = secondes par jour. Seule la dernière paire
    # entrée/perte est utilisée, sans cumul.
    # WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle
    # retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent
    # pas les scripts et n’activent pas la reconnexion.

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**Explication des paramètres et du déroulement:**

- CompletedConnectionSeconds() renvoie des secondes ou -1 si aucune connexion terminée n’existe ou si l’entrée a changé entre les lectures. 86400 = secondes par jour. Seule la dernière paire entrée/perte est utilisée, sans cumul.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

### Demander une connexion après une courte attente

```vb
# Demander une connexion après une courte attente
#
# Renvoie la date de la dernière perte de connexion au jeu. Sert au diagnostic et à estimer la
# durée d’une connexion terminée, pas à compter les tentatives.
#
# Decimal : jours depuis 1899-12-30 avec fraction de jour. Après une perte : instant où le
# client l’a constatée ; avant la première perte : création du propriétaire de session. Ni
# indicateur hors ligne ni millisecondes.

SUB Main()
    # Ce contrôleur quitte si la pause automatique est active ; la désactiver au préalable pour
    # travailler hors ligne. Après WAIT(1000), il revérifie l’absence de connexion et la même date
    # de perte. Connect ne garantit pas la réussite et ne remplace pas la reconnexion automatique.
    # WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle
    # retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent
    # pas les scripts et n’activent pas la reconnexion.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**Explication des paramètres et du déroulement:**

- Ce contrôleur quitte si la pause automatique est active ; la désactiver au préalable pour travailler hors ligne. Après WAIT(1000), il revérifie l’absence de connexion et la même date de perte. Connect ne garantit pas la réussite et ne remplace pas la reconnexion automatique.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

### Détecter une perte entre deux vérifications

```vb
# Détecter une perte entre deux vérifications
#
# Renvoie la date de la dernière perte de connexion au jeu. Sert au diagnostic et à estimer la
# durée d’une connexion terminée, pas à compter les tentatives.
#
# Decimal : jours depuis 1899-12-30 avec fraction de jour. Après une perte : instant où le
# client l’a constatée ; avant la première perte : création du propriétaire de session. Ni
# indicateur hors ligne ni millisecondes.

SUB Main()
    # previousLoss détecte une perte même après reconnexion. Le budget de 30 secondes suppose un
    # script qui peut s’exécuter ; WAIT(250) libère le thread. Plusieurs pertes peuvent produire une
    # seule notification.
    # WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle
    # retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent
    # pas les scripts et n’activent pas la reconnexion.

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Explication des paramètres et du déroulement:**

- previousLoss détecte une perte même après reconnexion. Le budget de 30 secondes suppose un script qui peut s’exécuter ; WAIT(250) libère le thread. Plusieurs pertes peuvent produire une seule notification.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
