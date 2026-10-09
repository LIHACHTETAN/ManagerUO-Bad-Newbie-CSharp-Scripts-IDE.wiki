# UO.OpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande que la porte soit ouverte pour le personnage.

## Syntaxe exacte

```text
UO.OpenDoor() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- OpenDoor appelle GameActions.OpenDoor via Invoke. Les portes Serial ne sont pas acceptées ; les règles de recherche et d'ouverture appartiennent à GameActions/server.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande que la porte soit ouverte pour le personnage.

OpenDoor appelle GameActions.OpenDoor via Invoke. Les portes Serial ne sont pas acceptées ; les règles de recherche et d'ouverture appartiennent à GameActions/server.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. OpenDoor

OpenDoor appelle GameActions.OpenDoor via Invoke. Les portes Serial ne sont pas acceptées ; les règles de recherche et d'ouverture appartiennent à GameActions/server.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `OpenDoor`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande que la porte soit ouverte pour le personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande que la porte soit ouverte pour le personnage.

    # Demande que la porte soit ouverte pour le personnage.
    UO.OpenDoor()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande que la porte soit ouverte pour le personnage.

### Option explicite

```vb
# Option explicite
#
# Demande que la porte soit ouverte pour le personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # OpenDoor appelle GameActions.OpenDoor via Invoke. Les portes Serial ne sont pas acceptées ; rechercher et
    # les règles d'ouverture appartiennent à GameActions/server.

    # OpenDoor appelle GameActions.OpenDoor via Invoke. Les portes Serial ne sont pas acceptées ; les règles de recherche et d'ouverture appartiennent à GameActions/server.
    If UO.IsOnline() Then
        UO.OpenDoor()
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- OpenDoor appelle GameActions.OpenDoor via Invoke. Les portes Serial ne sont pas acceptées ; les règles de recherche et d'ouverture appartiennent à GameActions/server.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande que la porte soit ouverte pour le personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.OpenDoor()
    UO.Wait(250)
    UO.Print("Door request sent")
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-OpenDoor) · [en](API-UO-OpenDoor-en) · [uk](API-UO-OpenDoor-uk) · [de](API-UO-OpenDoor-de) · [fr](API-UO-OpenDoor-fr) · [it](API-UO-OpenDoor-it) · [es](API-UO-OpenDoor-es) · [zh-tw](API-UO-OpenDoor-zh-tw) · [ja](API-UO-OpenDoor-ja) · [ko](API-UO-OpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
