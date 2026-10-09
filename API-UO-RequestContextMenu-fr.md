# UO.RequestContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le menu contextuel de l'objet.

## Syntaxe exacte

```text
UO.RequestContextMenu(ObjID:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge appelle GameActions.OpenPopupMenu. La réponse est enregistrée séparément et lue GetContextMenu ; La commande ne sélectionne pas la barre de menus.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande le menu contextuel de l'objet.

Bridge appelle GameActions.OpenPopupMenu. La réponse est enregistrée séparément et lue GetContextMenu ; La commande ne sélectionne pas la barre de menus.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RequestContextMenu

Bridge appelle GameActions.OpenPopupMenu. La réponse est enregistrée séparément et lue GetContextMenu ; La commande ne sélectionne pas la barre de menus.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequestContextMenu`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande le menu contextuel de l'objet.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande le menu contextuel de l'objet.

    # Demande le menu contextuel de l'objet.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande le menu contextuel de l'objet.

### Option explicite

```vb
# Option explicite
#
# Demande le menu contextuel de l'objet.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge appelle GameActions.OpenPopupMenu. La réponse est enregistrée séparément et lue
    # GetContextMenu; La commande ne sélectionne pas la barre de menus.

    # Bridge appelle GameActions.OpenPopupMenu. La réponse est enregistrée séparément et lue GetContextMenu ; La commande ne sélectionne pas la barre de menus.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge appelle GameActions.OpenPopupMenu. La réponse est enregistrée séparément et lue GetContextMenu ; La commande ne sélectionne pas la barre de menus.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande le menu contextuel de l'objet.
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
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-RequestContextMenu) · [en](API-UO-RequestContextMenu-en) · [uk](API-UO-RequestContextMenu-uk) · [de](API-UO-RequestContextMenu-de) · [fr](API-UO-RequestContextMenu-fr) · [it](API-UO-RequestContextMenu-it) · [es](API-UO-RequestContextMenu-es) · [zh-tw](API-UO-RequestContextMenu-zh-tw) · [ja](API-UO-RequestContextMenu-ja) · [ko](API-UO-RequestContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
