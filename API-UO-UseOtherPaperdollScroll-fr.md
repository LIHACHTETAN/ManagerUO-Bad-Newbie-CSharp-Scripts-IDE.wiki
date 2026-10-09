# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.

## Syntaxe exacte

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ObjID fait référence au caractère et non au bouton de défilement ID. L'appel ne lit pas la structure paperdoll et n'attend pas son ouverture.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.

ObjID fait référence au caractère et non au bouton de défilement ID. L'appel ne lit pas la structure paperdoll et n'attend pas son ouverture.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID fait référence au caractère et non au bouton de défilement ID. L'appel ne lit pas la structure paperdoll et n'attend pas son ouverture.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.

    # Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.

### Option explicite

```vb
# Option explicite
#
# Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ObjID fait référence au caractère et non au bouton de défilement ID. L'appel ne lit pas la structure paperdoll et
    # n'attend pas qu'il s'ouvre.

    # ObjID fait référence au caractère et non au bouton de défilement ID. L'appel ne lit pas la structure paperdoll et n'attend pas son ouverture.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ObjID fait référence au caractère et non au bouton de défilement ID. L'appel ne lit pas la structure paperdoll et n'attend pas son ouverture.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Utilise le serial spécifié jusqu'à bridge.UseObject, déverrouillant généralement un personnage paperdoll.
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
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
