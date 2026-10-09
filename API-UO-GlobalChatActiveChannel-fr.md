# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ChatManager.CurrentChannelName.

## Syntaxe exacte

```text
UO.GlobalChatActiveChannel() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String - CurrentChannelName ou une ligne vide si le canal n'est pas sélectionné.

## Comportement

- Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; le canal lui-même n'est pas entré.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit ChatManager.CurrentChannelName.

Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; le canal lui-même n'est pas entré.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; le canal lui-même n'est pas entré.

String - CurrentChannelName ou une ligne vide si le canal n'est pas sélectionné.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GlobalChatActiveChannel`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit ChatManager.CurrentChannelName.
#
# String - CurrentChannelName ou une ligne vide si le canal n'est pas sélectionné.

Sub Main()
    # Lit ChatManager.CurrentChannelName.

    # Lit ChatManager.CurrentChannelName.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit ChatManager.CurrentChannelName.

### Option explicite

```vb
# Option explicite
#
# Lit ChatManager.CurrentChannelName.
#
# String - CurrentChannelName ou une ligne vide si le canal n'est pas sélectionné.

Sub Main()
    # Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; entrée à
    # le canal lui-même n'est pas exécuté.

    # Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; le canal lui-même n'est pas entré.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit ChatManager.CurrentChannelName. Ligne vide - pas de nom, pas de code d'erreur ; le canal lui-même n'est pas entré.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit ChatManager.CurrentChannelName.
#
# String - CurrentChannelName ou une ligne vide si le canal n'est pas sélectionné.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
