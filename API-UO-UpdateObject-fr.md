# UO.UpdateObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande une mise à jour d'un objet déjà chargé.

## Syntaxe exacte

```text
UO.UpdateObject(id:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial ne figure pas dans les deux tables locales, aucune action n'est effectuée. Il ne s’agit pas de télécharger un objet inconnu ou de confirmer une mise à jour.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. UpdateObject

Demande une mise à jour d'un objet déjà chargé.

Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial ne figure pas dans les deux tables locales, aucune action n'est effectuée. Il ne s’agit pas de télécharger un objet inconnu ou de confirmer une mise à jour.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UpdateObject`.

#### 2. UpdateObject

Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial ne figure pas dans les deux tables locales, aucune action n'est effectuée. Il ne s’agit pas de télécharger un objet inconnu ou de confirmer une mise à jour.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UpdateObject`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande une mise à jour d'un objet déjà chargé.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande une mise à jour d'un objet déjà chargé.

    # Demande une mise à jour d'un objet déjà chargé.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande une mise à jour d'un objet déjà chargé.

### Option explicite

```vb
# Option explicite
#
# Demande une mise à jour d'un objet déjà chargé.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial
    # n'est pas présent dans les deux tables locales, il n'y a aucune action. Il ne s'agit pas de charger un objet inconnu et
    # aucune confirmation de mise à jour.

    # Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial ne figure pas dans les deux tables locales, aucune action n'est effectuée. Il ne s’agit pas de télécharger un objet inconnu ou de confirmer une mise à jour.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Pour Mobile, RequestMobileStatus(..., true) est appelé, pour Item - SingleClick. Si serial ne figure pas dans les deux tables locales, aucune action n'est effectuée. Il ne s’agit pas de télécharger un objet inconnu ou de confirmer une mise à jour.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande une mise à jour d'un objet déjà chargé.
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
        UO.UpdateObject(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-UpdateObject) · [en](API-UO-UpdateObject-en) · [uk](API-UO-UpdateObject-uk) · [de](API-UO-UpdateObject-de) · [fr](API-UO-UpdateObject-fr) · [it](API-UO-UpdateObject-it) · [es](API-UO-UpdateObject-es) · [zh-tw](API-UO-UpdateObject-zh-tw) · [ja](API-UO-UpdateObject-ja) · [ko](API-UO-UpdateObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
