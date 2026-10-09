# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.

## Syntaxe exacte

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## Paramètres

- `container` — serial/alias en option. La valeur par défaut est bridge.LastTarget. La commande ne vérifie pas IsContainer ou l'affiliation.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). Il s'agit d'une requête double-click standard, et non d'un algorithme client distinct pour la compétence Snooping.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.

ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). Il s'agit d'une requête double-click standard, et non d'un algorithme client distinct pour la compétence Snooping.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). Il s'agit d'une requête double-click standard, et non d'un algorithme client distinct pour la compétence Snooping.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.

    # Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.
    UO.Snoop()
End Sub
```

**Explication des paramètres et du déroulement:**

- Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.

### Option explicite

```vb
# Option explicite
#
# Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). C'est normal
    # double-click est une requête et non un algorithme client distinct pour la compétence Snooping.

    # ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). Il s'agit d'une requête double-click standard, et non d'un algorithme client distinct pour la compétence Snooping.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle bridge.UseObject(Arg(0,bridge.LastTarget)). Il s'agit d'une requête double-click standard, et non d'un algorithme client distinct pour la compétence Snooping.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Utilise un conteneur/objet, demandant généralement qu'il soit ouvert.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
