# UO.RemoveFromParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande la suppression d'un membre du groupe par serial.

## Syntaxe exacte

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- PartyRemove appelle RequestPartyRemoveMember. La résolution dépend du rôle du personnage et du serveur actuels ; la liste des participants n'est pas modifiée de manière synchrone par cette commande.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande la suppression d'un membre du groupe par serial.

PartyRemove appelle RequestPartyRemoveMember. La résolution dépend du rôle du personnage et du serveur actuels ; la liste des participants n'est pas modifiée de manière synchrone par cette commande.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PartyRemove

PartyRemove appelle RequestPartyRemoveMember. La résolution dépend du rôle du personnage et du serveur actuels ; la liste des participants n'est pas modifiée de manière synchrone par cette commande.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PartyRemove`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande la suppression d'un membre du groupe par serial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande la suppression d'un membre du groupe par serial.

    # Demande la suppression d'un membre du groupe par serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande la suppression d'un membre du groupe par serial.

### Option explicite

```vb
# Option explicite
#
# Demande la suppression d'un membre du groupe par serial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # PartyRemove appelle RequestPartyRemoveMember. La résolution dépend du rôle du personnage actuel et
    # serveurs; la liste des participants n'est pas modifiée de manière synchrone par cette commande.

    # PartyRemove appelle RequestPartyRemoveMember. La résolution dépend du rôle du personnage et du serveur actuels ; la liste des participants n'est pas modifiée de manière synchrone par cette commande.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- PartyRemove appelle RequestPartyRemoveMember. La résolution dépend du rôle du personnage et du serveur actuels ; la liste des participants n'est pas modifiée de manière synchrone par cette commande.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande la suppression d'un membre du groupe par serial.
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
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-RemoveFromParty) · [en](API-UO-RemoveFromParty-en) · [uk](API-UO-RemoveFromParty-uk) · [de](API-UO-RemoveFromParty-de) · [fr](API-UO-RemoveFromParty-fr) · [it](API-UO-RemoveFromParty-it) · [es](API-UO-RemoveFromParty-es) · [zh-tw](API-UO-RemoveFromParty-zh-tw) · [ja](API-UO-RemoveFromParty-ja) · [ko](API-UO-RemoveFromParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
