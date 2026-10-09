# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le nom de l'objet single-click avec une requête.

## Syntaxe exacte

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `timeout` — Integer en option, millisecondes ; par défaut 0. Une valeur négative n’ajoute pas d’anticipation.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.ReceiveObjectName appelle Click(id), puis attend que max(0,timeout) jusqu'à ce que GetName(id) soit vide ; ne fait pas plus de pause que 25 ms. Un nom déjà connu met immédiatement fin à l'attente.
- Sans timeout, seul Click est exécuté. Il n'y a pas de nom de retour : lisez GetName séparément ; la fin de l'attente peut indiquer timeout.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ReceiveObjectName

Demande le nom de l'objet single-click avec une requête.

Bridge.ReceiveObjectName appelle Click(id), puis attend que max(0,timeout) jusqu'à ce que GetName(id) soit vide ; ne fait pas plus de pause que 25 ms. Un nom déjà connu met immédiatement fin à l'attente.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName appelle Click(id), puis attend que max(0,timeout) jusqu'à ce que GetName(id) soit vide ; ne fait pas plus de pause que 25 ms. Un nom déjà connu met immédiatement fin à l'attente.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ReceiveObjectName`.

Sans timeout, seul Click est exécuté. Il n'y a pas de nom de retour : lisez GetName séparément ; la fin de l'attente peut indiquer timeout.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande le nom de l'objet single-click avec une requête.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande le nom de l'objet single-click avec une requête.

    # Demande le nom de l'objet single-click avec une requête.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande le nom de l'objet single-click avec une requête.

### Option explicite

```vb
# Option explicite
#
# Demande le nom de l'objet single-click avec une requête.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.ReceiveObjectName appelle Click(id), puis attend jusqu'à max(0,timeout) jusqu'à ce que GetName(id)
    # vide; ne fait pas de pause plus que 25 ms. Un nom déjà connu met immédiatement fin à l'attente.

    # Bridge.ReceiveObjectName appelle Click(id), puis attend que max(0,timeout) jusqu'à ce que GetName(id) soit vide ; ne fait pas plus de pause que 25 ms. Un nom déjà connu met immédiatement fin à l'attente.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.ReceiveObjectName appelle Click(id), puis attend que max(0,timeout) jusqu'à ce que GetName(id) soit vide ; ne fait pas plus de pause que 25 ms. Un nom déjà connu met immédiatement fin à l'attente.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande le nom de l'objet single-click avec une requête.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Sans timeout, seul Click est exécuté. Il n'y a pas de nom de retour : lisez GetName séparément ;
    # la fin de l'attente peut indiquer timeout.

    # Sans timeout, seul Click est exécuté. Il n'y a pas de nom de retour : lisez GetName séparément ; la fin de l'attente peut indiquer timeout.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Sans timeout, seul Click est exécuté. Il n'y a pas de nom de retour : lisez GetName séparément ; la fin de l'attente peut indiquer timeout.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
