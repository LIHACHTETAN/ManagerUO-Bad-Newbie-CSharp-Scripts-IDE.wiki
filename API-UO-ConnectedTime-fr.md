# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie la date de la dernière entrée réussie dans le monde. Permet de repérer un changement de connexion après une attente ou une pause avant de poursuivre une tâche.

## Syntaxe exacte

```text
UO.ConnectedTime() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Decimal : jours depuis 1899-12-30, fraction = heure du jour (OLE Automation date). 0 signifie que ce processus de session n’est jamais entré dans le monde. La dernière date reste après déconnexion. Ni Boolean ni durée en secondes.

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

Decimal : jours depuis 1899-12-30, fraction = heure du jour (OLE Automation date). 0 signifie que ce processus de session n’est jamais entré dans le monde. La dernière date reste après déconnexion. Ni Boolean ni durée en secondes.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UpdateConnectionState`.

Horloge locale de l’ordinateur. Différence multipliée par 86400 = secondes calendaires ; changement d’horloge ou de fuseau peut la fausser. Utiliser Timer() monotone pour les délais. Des appels séparés ne constituent pas un instantané atomique ; la date n’est pas un identifiant unique.


## Exemples

### Demander la toute première connexion

```vb
# Demander la toute première connexion
#
# Renvoie la date de la dernière entrée réussie dans le monde. Permet de repérer un changement
# de connexion après une attente ou une pause avant de poursuivre une tâche.
#
# Decimal : jours depuis 1899-12-30, fraction = heure du jour (OLE Automation date). 0 signifie
# que ce processus de session n’est jamais entré dans le monde. La dernière date reste après
# déconnexion. Ni Boolean ni durée en secondes.

SUB Main()
    # 0 vérifie l’absence d’entrée dans ce processus. Connect demande seulement une connexion avec
    # le profil enregistré. Cet exemple ne rétablit volontairement pas une connexion déjà terminée.
    # WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle
    # retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent
    # pas les scripts et n’activent pas la reconnexion.

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 vérifie l’absence d’entrée dans ce processus. Connect demande seulement une connexion avec le profil enregistré. Cet exemple ne rétablit volontairement pas une connexion déjà terminée.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

### Annuler une cible différée après une nouvelle entrée

```vb
# Annuler une cible différée après une nouvelle entrée
#
# Renvoie la date de la dernière entrée réussie dans le monde. Permet de repérer un changement
# de connexion après une attente ou une pause avant de poursuivre une tâche.
#
# Decimal : jours depuis 1899-12-30, fraction = heure du jour (OLE Automation date). 0 signifie
# que ce processus de session n’est jamais entré dans le monde. La dernière date reste après
# déconnexion. Ni Boolean ni durée en secondes.

SUB Main()
    # 30.0 est le budget Timer en secondes ; 250 est l’intervalle WAIT en ms. Une nouvelle date
    # d’entrée déclenche CancelWaitTarget pour effacer l’ancienne cible différée. Sans nouvelle
    # entrée, aucune annulation.
    # WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle
    # retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent
    # pas les scripts et n’activent pas la reconnexion.

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**Explication des paramètres et du déroulement:**

- 30.0 est le budget Timer en secondes ; 250 est l’intervalle WAIT en ms. Une nouvelle date d’entrée déclenche CancelWaitTarget pour effacer l’ancienne cible différée. Sans nouvelle entrée, aucune annulation.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

### Vérifier la connexion avant de continuer

```vb
# Vérifier la connexion avant de continuer
#
# Renvoie la date de la dernière entrée réussie dans le monde. Permet de repérer un changement
# de connexion après une attente ou une pause avant de poursuivre une tâche.
#
# Decimal : jours depuis 1899-12-30, fraction = heure du jour (OLE Automation date). 0 signifie
# que ce processus de session n’est jamais entré dans le monde. La dernière date reste après
# déconnexion. Ni Boolean ni durée en secondes.

SUB Main()
    # SameConnection(login) renvoie Boolean. Enregistrer la date, attendre 500 ms, puis refuser de
    # continuer hors ligne ou après une nouvelle entrée. Cette revérification ne garantit pas la
    # disponibilité future.
    # WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle
    # retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent
    # pas les scripts et n’activent pas la reconnexion.

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**Explication des paramètres et du déroulement:**

- SameConnection(login) renvoie Boolean. Enregistrer la date, attendre 500 ms, puis refuser de continuer hors ligne ou après une nouvelle entrée. Cette revérification ne garantit pas la disponibilité future.
- WAIT reçoit des millisecondes. La pause automatique sur déconnexion et la pause manuelle retardent les exemples ; les délais sont revérifiés à la reprise. Ces lectures ne reprennent pas les scripts et n’activent pas la reconnexion.

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
