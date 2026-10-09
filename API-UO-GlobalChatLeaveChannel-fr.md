# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande de quitter le canal de discussion mondial.

## Syntaxe exacte

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande de quitter le canal de discussion mondial.

GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GlobalChatLeave`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande de quitter le canal de discussion mondial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande de quitter le canal de discussion mondial.

    # Demande de quitter le canal de discussion mondial.
    UO.GlobalChatLeaveChannel()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande de quitter le canal de discussion mondial.

### Option explicite

```vb
# Option explicite
#
# Demande de quitter le canal de discussion mondial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera après
    # traiter les données de discussion.

    # GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**Explication des paramètres et du déroulement:**

- GlobalChatLeave envoie Send_ChatLeaveChannelCommand. Le nom de la chaîne locale changera une fois les données de discussion traitées.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande de quitter le canal de discussion mondial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
