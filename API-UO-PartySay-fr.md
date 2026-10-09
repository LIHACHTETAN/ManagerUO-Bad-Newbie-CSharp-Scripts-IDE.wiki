# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Envoie un message à l'ensemble du groupe.

## Syntaxe exacte

```text
UO.PartySay(Msg:Any) -> Unit
```

## Paramètres

- `Msg` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Appelle GameActions.SayParty(text, 0). Zéro serial signifie message de groupe ; la composition et la livraison du groupe sont déterminées par le serveur.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Envoie un message à l'ensemble du groupe.

Appelle GameActions.SayParty(text, 0). Zéro serial signifie message de groupe ; la composition et la livraison du groupe sont déterminées par le serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartySay

Appelle GameActions.SayParty(text, 0). Zéro serial signifie message de groupe ; la composition et la livraison du groupe sont déterminées par le serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartySay`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Envoie un message à l'ensemble du groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Envoie un message à l'ensemble du groupe.

    # Envoie un message à l'ensemble du groupe.
    UO.PartySay("Ready")
End Sub
```

**Explication des paramètres et du déroulement:**

- Envoie un message à l'ensemble du groupe.

### Option explicite

```vb
# Option explicite
#
# Envoie un message à l'ensemble du groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Appelle GameActions.SayParty(text, 0). Zéro serial signifie message de groupe ; composition
    # les groupes et la livraison sont déterminés par le serveur.

    # Appelle GameActions.SayParty(text, 0). Zéro serial signifie message de groupe ; la composition et la livraison du groupe sont déterminées par le serveur.
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Appelle GameActions.SayParty(text, 0). Zéro serial signifie message de groupe ; la composition et la livraison du groupe sont déterminées par le serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Envoie un message à l'ensemble du groupe.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    SendText("Ready")
End Sub

Sub SendText(message)
    # L'exemple ignore la ligne vide ici, pas API
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
