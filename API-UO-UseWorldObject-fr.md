# UO.UseWorldObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Résout serialOrName via GetObject et appelle UseObject. Le nom de chaîne est un alias d'objet, pas le nom graphic/type.

## Syntaxe exacte

```text
UO.UseWorldObject(serialOrName:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Dans metadata enregistré directement sur UserObject. Il s'agit d'une utilisation normale de serial, sans recherche dans l'ensemble du monde des serveurs.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. UserObject

Résout serialOrName via GetObject et appelle UseObject. Le nom de chaîne est un alias d'objet, pas le nom graphic/type.

Dans metadata enregistré directement sur UserObject. Il s'agit d'une utilisation normale de serial, sans recherche dans l'ensemble du monde des serveurs.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UserObject`.

#### 2. UseObject

Dans metadata enregistré directement sur UserObject. Il s'agit d'une utilisation normale de serial, sans recherche dans l'ensemble du monde des serveurs.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Résout serialOrName via GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas
# nom graphic/type.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Résout serialOrName via GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas
    # nom graphic/type.

    # Résout serialOrName via GetObject et appelle UseObject. Le nom de chaîne est un alias d'objet, pas le nom graphic/type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Résout serialOrName via GetObject et appelle UseObject. Le nom de chaîne est un alias d'objet, pas le nom graphic/type.

### Option explicite

```vb
# Option explicite
#
# Résout serialOrName via GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas
# nom graphic/type.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans metadata enregistré directement sur UserObject. Il s'agit d'une utilisation normale de serial, pas d'une recherche
    # dans tout le monde des serveurs.

    # Dans metadata enregistré directement sur UserObject. Il s'agit d'une utilisation normale de serial, sans recherche dans l'ensemble du monde des serveurs.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans metadata enregistré directement sur UserObject. Il s'agit d'une utilisation normale de serial, sans recherche dans l'ensemble du monde des serveurs.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Résout serialOrName via GetObject et appelle UseObject. Le nom de la chaîne est un alias d'objet, pas
# nom graphic/type.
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
        UO.UseWorldObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-UseWorldObject) · [en](API-UO-UseWorldObject-en) · [uk](API-UO-UseWorldObject-uk) · [de](API-UO-UseWorldObject-de) · [fr](API-UO-UseWorldObject-fr) · [it](API-UO-UseWorldObject-it) · [es](API-UO-UseWorldObject-es) · [zh-tw](API-UO-UseWorldObject-zh-tw) · [ja](API-UO-UseWorldObject-ja) · [ko](API-UO-UseWorldObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
