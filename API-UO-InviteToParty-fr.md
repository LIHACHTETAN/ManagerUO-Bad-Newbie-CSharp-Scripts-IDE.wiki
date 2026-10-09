# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande une invitation pour qu'un personnage rejoigne le groupe.

## Syntaxe exacte

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- PartyInvite fait passer serial via _manager.QueueTarget, puis appelle RequestPartyInviteByTarget. Tout d'abord, la file d'attente de la cible est préparée, puis la demande d'invitation est envoyée.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande une invitation pour qu'un personnage rejoigne le groupe.

PartyInvite fait passer serial via _manager.QueueTarget, puis appelle RequestPartyInviteByTarget. Tout d'abord, la file d'attente de la cible est préparée, puis la demande d'invitation est envoyée.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite fait passer serial via _manager.QueueTarget, puis appelle RequestPartyInviteByTarget. Tout d'abord, la file d'attente de la cible est préparée, puis la demande d'invitation est envoyée.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartyInvite`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande une invitation pour qu'un personnage rejoigne le groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande une invitation pour qu'un personnage rejoigne le groupe.

    # Demande une invitation pour qu'un personnage rejoigne le groupe.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande une invitation pour qu'un personnage rejoigne le groupe.

### Option explicite

```vb
# Option explicite
#
# Demande une invitation pour qu'un personnage rejoigne le groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # PartyInvite fait passer serial via _manager.QueueTarget, puis appelle
    # RequestPartyInviteByTarget. La file d'attente de la cible est d'abord préparée, puis la requête est envoyée
    # invitations.

    # PartyInvite fait passer serial via _manager.QueueTarget, puis appelle RequestPartyInviteByTarget. Tout d'abord, la file d'attente de la cible est préparée, puis la demande d'invitation est envoyée.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- PartyInvite fait passer serial via _manager.QueueTarget, puis appelle RequestPartyInviteByTarget. Tout d'abord, la file d'attente de la cible est préparée, puis la demande d'invitation est envoyée.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande une invitation pour qu'un personnage rejoigne le groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists vérifie uniquement le chargement des objets locaux
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
