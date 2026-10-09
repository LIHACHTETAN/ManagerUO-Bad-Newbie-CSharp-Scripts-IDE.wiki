# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie un message privé à un membre du groupe.

## Syntaxe exacte

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## Paramètres

- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `Msg` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- PartySay reçoit Text(1) et Arg(0) ; GameActions.SayParty(text, serial) adresse le message au serial transmis. La commande est d'abord ObjID, puis Msg.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Envoie un message privé à un membre du groupe.

PartySay reçoit Text(1) et Arg(0) ; GameActions.SayParty(text, serial) adresse le message au serial transmis. La commande est d'abord ObjID, puis Msg.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay reçoit Text(1) et Arg(0) ; GameActions.SayParty(text, serial) adresse le message au serial transmis. La commande est d'abord ObjID, puis Msg.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartySay`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Envoie un message privé à un membre du groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Envoie un message privé à un membre du groupe.

    # Envoie un message privé à un membre du groupe.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**Explication des paramètres et du déroulement:**

- Envoie un message privé à un membre du groupe.

### Option explicite

```vb
# Option explicite
#
# Envoie un message privé à un membre du groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # PartySay reçoit Text(1) et Arg(0) ; GameActions.SayParty(text, serial) répond au message
    # transmis par serial. La commande est d'abord ObjID, puis Msg.

    # PartySay reçoit Text(1) et Arg(0) ; GameActions.SayParty(text, serial) adresse le message au serial transmis. La commande est d'abord ObjID, puis Msg.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- PartySay reçoit Text(1) et Arg(0) ; GameActions.SayParty(text, serial) adresse le message au serial transmis. La commande est d'abord ObjID, puis Msg.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Envoie un message privé à un membre du groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID doit faire référence au bon membre du groupe
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
