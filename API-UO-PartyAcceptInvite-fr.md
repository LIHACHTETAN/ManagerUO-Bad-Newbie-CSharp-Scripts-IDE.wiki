# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Accepte l'invitation enregistrée au groupe.

## Syntaxe exacte

```text
UO.PartyAcceptInvite() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- PartyAcceptInvite si Party.Inviter est différent de zéro, envoie RequestPartyAccept, attribue localement Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Accepte l'invitation enregistrée au groupe.

PartyAcceptInvite si Party.Inviter est différent de zéro, envoie RequestPartyAccept, attribue localement Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite si Party.Inviter est différent de zéro, envoie RequestPartyAccept, attribue localement Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartyAcceptInvite`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Accepte l'invitation enregistrée au groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Accepte l'invitation enregistrée au groupe.

    # Accepte l'invitation enregistrée au groupe.
    UO.PartyAcceptInvite()
End Sub
```

**Explication des paramètres et du déroulement:**

- Accepte l'invitation enregistrée au groupe.

### Option explicite

```vb
# Option explicite
#
# Accepte l'invitation enregistrée au groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # PartyAcceptInvite si Party.Inviter est non nul envoie RequestPartyAccept, localement
    # attribue Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.

    # PartyAcceptInvite si Party.Inviter est différent de zéro, envoie RequestPartyAccept, attribue localement Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**Explication des paramètres et du déroulement:**

- PartyAcceptInvite si Party.Inviter est différent de zéro, envoie RequestPartyAccept, attribue localement Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Accepte l'invitation enregistrée au groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
