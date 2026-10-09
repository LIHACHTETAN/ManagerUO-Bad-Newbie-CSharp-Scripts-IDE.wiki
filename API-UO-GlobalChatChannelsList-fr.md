# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).

## Syntaxe exacte

```text
UO.GlobalChatChannelsList() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Lignes Array de noms de canaux, triés par nom. Une table locale vide produit un tableau vide.

## Comportement

- Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name). La liste est connue du client et peut ne pas être complète tant que le serveur n'est pas mis à jour.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).

Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name). La liste est connue du client et peut ne pas être complète tant que le serveur n'est pas mis à jour.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name). La liste est connue du client et peut ne pas être complète tant que le serveur n'est pas mis à jour.

Lignes Array de noms de canaux, triés par nom. Une table locale vide produit un tableau vide.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GlobalChatChannels`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).
#
# Lignes Array de noms de canaux, triés par nom. Une table locale vide produit une table vide
# tableau.

Sub Main()
    # Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).

    # Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).

### Option explicite

```vb
# Option explicite
#
# Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).
#
# Lignes Array de noms de canaux, triés par nom. Une table locale vide produit une table vide
# tableau.

Sub Main()
    # Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name). La liste est connue du client et
    # peut ne pas être terminé avant la mise à jour du serveur.

    # Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name). La liste est connue du client et peut ne pas être complète tant que le serveur n'est pas mis à jour.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name). La liste est connue du client et peut ne pas être complète tant que le serveur n'est pas mis à jour.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Bridge renvoie ChatManager.Channels.Keys.OrderBy(name => name).
#
# Lignes Array de noms de canaux, triés par nom. Une table locale vide produit une table vide
# tableau.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
