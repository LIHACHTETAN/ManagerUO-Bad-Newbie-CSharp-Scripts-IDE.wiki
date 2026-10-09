# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie un message au chat global.

## Syntaxe exacte

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## Paramètres

- `MsgText` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Envoie Send_ChatMessageCommand avec le texte transmis. Le canal utilise l'état de discussion client/serveur ; l'équipe ne choisit pas elle-même la chaîne.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Envoie un message au chat global.

Envoie Send_ChatMessageCommand avec le texte transmis. Le canal utilise l'état de discussion client/serveur ; l'équipe ne choisit pas elle-même la chaîne.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

Envoie Send_ChatMessageCommand avec le texte transmis. Le canal utilise l'état de discussion client/serveur ; l'équipe ne choisit pas elle-même la chaîne.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GlobalChatSend`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Envoie un message au chat global.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Envoie un message au chat global.

    # Envoie un message au chat global.
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**Explication des paramètres et du déroulement:**

- Envoie un message au chat global.

### Option explicite

```vb
# Option explicite
#
# Envoie un message au chat global.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Envoie Send_ChatMessageCommand avec le texte transmis. La chaîne utilise l'état de chat
    # client/serveur ; l'équipe ne choisit pas elle-même la chaîne.

    # Envoie Send_ChatMessageCommand avec le texte transmis. Le canal utilise l'état de discussion client/serveur ; l'équipe ne choisit pas elle-même la chaîne.
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Envoie Send_ChatMessageCommand avec le texte transmis. Le canal utilise l'état de discussion client/serveur ; l'équipe ne choisit pas elle-même la chaîne.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Envoie un message au chat global.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    SendText("Hello")
End Sub

Sub SendText(message)
    # L'exemple ignore la ligne vide ici, pas API
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
