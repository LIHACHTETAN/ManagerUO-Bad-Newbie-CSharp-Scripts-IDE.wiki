# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande l’entrée dans le canal de discussion mondial.

## Syntaxe exacte

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## Paramètres

- `ChName` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Envoie Send_ChatJoinCommand avec le nom du canal transmis. La présence d'un canal et l'autorisation d'accès sont déterminées par le serveur. Le nom du canal actif local est lu séparément.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande l’entrée dans le canal de discussion mondial.

Envoie Send_ChatJoinCommand avec le nom du canal transmis. La présence d'un canal et l'autorisation d'accès sont déterminées par le serveur. Le nom du canal actif local est lu séparément.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

Envoie Send_ChatJoinCommand avec le nom du canal transmis. La présence d'un canal et l'autorisation d'accès sont déterminées par le serveur. Le nom du canal actif local est lu séparément.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GlobalChatJoin`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande l’entrée dans le canal de discussion mondial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande l’entrée dans le canal de discussion mondial.

    # Demande l’entrée dans le canal de discussion mondial.
    UO.GlobalChatJoinChannel("General")
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande l’entrée dans le canal de discussion mondial.

### Option explicite

```vb
# Option explicite
#
# Demande l’entrée dans le canal de discussion mondial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Envoie Send_ChatJoinCommand avec le nom de la chaîne transmis. Disponibilité de la chaîne et autorisation d'entrée
    # définit le serveur. Le nom du canal actif local est lu séparément.

    # Envoie Send_ChatJoinCommand avec le nom du canal transmis. La présence d'un canal et l'autorisation d'accès sont déterminées par le serveur. Le nom du canal actif local est lu séparément.
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Envoie Send_ChatJoinCommand avec le nom du canal transmis. La présence d'un canal et l'autorisation d'accès sont déterminées par le serveur. Le nom du canal actif local est lu séparément.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande l’entrée dans le canal de discussion mondial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    SendText("General")
End Sub

Sub SendText(message)
    # L'exemple ignore la ligne vide ici, pas API
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
