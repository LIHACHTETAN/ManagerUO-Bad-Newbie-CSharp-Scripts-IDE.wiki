# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; L'article n'est pas recherché pour type.

## Syntaxe exacte

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- GetObject résout l'alias ; un nom inconnu donne -1. Après avoir appelé runtime, il met à jour TicksUse avec la valeur de UO.Timer ; C'est le moment de la demande, pas de la confirmation du serveur.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. UseObject

Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; L'article n'est pas recherché pour type.

GetObject résout l'alias ; un nom inconnu donne -1. Après avoir appelé runtime, il met à jour TicksUse avec la valeur de UO.Timer ; C'est le moment de la demande, pas de la confirmation du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UseObject`.

#### 2. UseObject

GetObject résout l'alias ; un nom inconnu donne -1. Après avoir appelé runtime, il met à jour TicksUse avec la valeur de UO.Timer ; C'est le moment de la demande, pas de la confirmation du serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; sujet
# non recherché type.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; sujet
    # non recherché type.

    # Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; L'article n'est pas recherché pour type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; L'article n'est pas recherché pour type.

### Option explicite

```vb
# Option explicite
#
# Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; sujet
# non recherché type.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # GetObject résout l'alias ; un nom inconnu donne -1. Après avoir appelé les mises à jour runtime TicksUse
    # valeur UO.Timer ; C'est le moment de la demande, pas de la confirmation du serveur.

    # GetObject résout l'alias ; un nom inconnu donne -1. Après avoir appelé runtime, il met à jour TicksUse avec la valeur de UO.Timer ; C'est le moment de la demande, pas de la confirmation du serveur.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- GetObject résout l'alias ; un nom inconnu donne -1. Après avoir appelé runtime, il met à jour TicksUse avec la valeur de UO.Timer ; C'est le moment de la demande, pas de la confirmation du serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande l'utilisation de l'objet par serial. Bridge appelle GameActions.DoubleClick ; sujet
# non recherché type.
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
        UO.UseObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
