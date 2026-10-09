# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande au personnage actuel de quitter le groupe.

## Syntaxe exacte

```text
UO.PartyLeave() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- PartyLeave en présence de Player provoque GameActions.RequestPartyQuit(_world.Player) ; sans Player ça n'envoie rien.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande au personnage actuel de quitter le groupe.

PartyLeave en présence de Player provoque GameActions.RequestPartyQuit(_world.Player) ; sans Player ça n'envoie rien.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave en présence de Player provoque GameActions.RequestPartyQuit(_world.Player) ; sans Player ça n'envoie rien.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartyLeave`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande au personnage actuel de quitter le groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande au personnage actuel de quitter le groupe.

    # Demande au personnage actuel de quitter le groupe.
    UO.PartyLeave()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande au personnage actuel de quitter le groupe.

### Option explicite

```vb
# Option explicite
#
# Demande au personnage actuel de quitter le groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # PartyLeave en présence de Player provoque GameActions.RequestPartyQuit(_world.Player) ; sans Player
    # n'envoie rien.

    # PartyLeave en présence de Player provoque GameActions.RequestPartyQuit(_world.Player) ; sans Player ça n'envoie rien.
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- PartyLeave en présence de Player provoque GameActions.RequestPartyQuit(_world.Player) ; sans Player ça n'envoie rien.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande au personnage actuel de quitter le groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
