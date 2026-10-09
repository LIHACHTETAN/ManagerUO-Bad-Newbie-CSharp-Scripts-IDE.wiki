# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Refuse une invitation de groupe enregistrée.

## Syntaxe exacte

```text
UO.PartyDeclineInvite() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter. Sans invitation, il n’y a pas d’action.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Refuse une invitation de groupe enregistrée.

PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter. Sans invitation, il n’y a pas d’action.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter. Sans invitation, il n’y a pas d’action.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartyDeclineInvite`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Refuse une invitation de groupe enregistrée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Refuse une invitation de groupe enregistrée.

    # Refuse une invitation de groupe enregistrée.
    UO.PartyDeclineInvite()
End Sub
```

**Explication des paramètres et du déroulement:**

- Refuse une invitation de groupe enregistrée.

### Option explicite

```vb
# Option explicite
#
# Refuse une invitation de groupe enregistrée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter.
    # Sans invitation, il n’y a pas d’action.

    # PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter. Sans invitation, il n’y a pas d’action.
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**Explication des paramètres et du déroulement:**

- PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter. Sans invitation, il n’y a pas d’action.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Refuse une invitation de groupe enregistrée.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
