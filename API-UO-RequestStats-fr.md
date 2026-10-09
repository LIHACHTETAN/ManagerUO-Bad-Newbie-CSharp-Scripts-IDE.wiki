# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le caractère status par serial.

## Syntaxe exacte

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `serialOrName` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- RequestStats appelle RequestMobileStatus(_world, serial, true). L'appel ne renvoie pas un tableau de caractéristiques et n'attend pas de réponse ; GetHP/GetStr après cela, le modèle local est lu.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande le caractère status par serial.

RequestStats appelle RequestMobileStatus(_world, serial, true). L'appel ne renvoie pas un tableau de caractéristiques et n'attend pas de réponse ; GetHP/GetStr après cela, le modèle local est lu.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats appelle RequestMobileStatus(_world, serial, true). L'appel ne renvoie pas un tableau de caractéristiques et n'attend pas de réponse ; GetHP/GetStr après cela, le modèle local est lu.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequestStats`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande le caractère status par serial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande le caractère status par serial.

    # Demande le caractère status par serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande le caractère status par serial.

### Option explicite

```vb
# Option explicite
#
# Demande le caractère status par serial.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # RequestStats appelle RequestMobileStatus(_world, serial, true). L'appel ne renvoie pas de tableau
    # caractéristiques et n'attend pas de réponse ; GetHP/GetStr après cela, le modèle local est lu.

    # RequestStats appelle RequestMobileStatus(_world, serial, true). L'appel ne renvoie pas un tableau de caractéristiques et n'attend pas de réponse ; GetHP/GetStr après cela, le modèle local est lu.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- RequestStats appelle RequestMobileStatus(_world, serial, true). L'appel ne renvoie pas un tableau de caractéristiques et n'attend pas de réponse ; GetHP/GetStr après cela, le modèle local est lu.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande le caractère status par serial.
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
        UO.RequestStats(id)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
