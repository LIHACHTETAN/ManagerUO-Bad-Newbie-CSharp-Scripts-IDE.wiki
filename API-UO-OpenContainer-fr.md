# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demandes d'ouverture d'un conteneur.

## Syntaxe exacte

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `timeout` — Integer en option, millisecondes ; par défaut 0. Une valeur négative n’ajoute pas d’anticipation.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.OpenContainer appelle UseObject(id), puis Wait(timeout) uniquement si timeout>0. La pause est fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.
- Sans timeout, il n'y a pas de pause. La fin de la pause ne doit pas être considérée comme une preuve que le contenu est ouvert ou complètement chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. OpenContainer

Demandes d'ouverture d'un conteneur.

Bridge.OpenContainer appelle UseObject(id), puis Wait(timeout) uniquement si timeout>0. La pause est fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer appelle UseObject(id), puis Wait(timeout) uniquement si timeout>0. La pause est fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `OpenContainer`.

Sans timeout, il n'y a pas de pause. La fin de la pause ne doit pas être considérée comme une preuve que le contenu est ouvert ou complètement chargé.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demandes d'ouverture d'un conteneur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demandes d'ouverture d'un conteneur.

    # Demandes d'ouverture d'un conteneur.
    UO.OpenContainer("lasttarget")
End Sub
```

**Explication des paramètres et du déroulement:**

- Demandes d'ouverture d'un conteneur.

### Option explicite

```vb
# Option explicite
#
# Demandes d'ouverture d'un conteneur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.OpenContainer appelle UseObject(id), puis Wait(timeout) uniquement si timeout>0. Pause
    # fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.

    # Bridge.OpenContainer appelle UseObject(id), puis Wait(timeout) uniquement si timeout>0. La pause est fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.OpenContainer appelle UseObject(id), puis Wait(timeout) uniquement si timeout>0. La pause est fixe ; la présence/le contenu du conteneur ne sont pas vérifiés.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demandes d'ouverture d'un conteneur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Sans timeout, il n'y a pas de pause. La fin d'une pause ne doit pas être considérée comme une preuve d'une ouverture ou d'une
    # télécharger du contenu.

    # Sans timeout, il n'y a pas de pause. La fin de la pause ne doit pas être considérée comme une preuve que le contenu est ouvert ou complètement chargé.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Sans timeout, il n'y a pas de pause. La fin de la pause ne doit pas être considérée comme une preuve que le contenu est ouvert ou complètement chargé.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
