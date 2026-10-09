# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie quatre champs de la configuration actuelle de la connexion client.

## Syntaxe exacte

```text
UO.ExtendedInfo() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## Comportement

- L'ordre des champs est fixe. ClientPath et CurrentProfilePath sont des chemins client. GameServerAddress et GameServerPort lisent Settings.GlobalSettings.IP/Port global : il s'agit d'une adresse configurée, ne vérifiant pas la session réelle du gestionnaire peer. La liste ne contient pas de mot de passe et ne demande aucune information au serveur. Des valeurs vides sont possibles avant de sélectionner un profil/une connexion.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie quatre champs de la configuration actuelle de la connexion client. L'ordre des champs est fixe. ClientPath et CurrentProfilePath sont des chemins client. GameServerAddress et GameServerPort lisent Settings.GlobalSettings.IP/Port global : il s'agit d'une adresse configurée, ne vérifiant pas la session réelle du gestionnaire peer. La liste ne contient pas de mot de passe et ne demande aucune information au serveur. Des valeurs vides sont possibles avant de sélectionner un profil/une connexion.

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].


## Exemples

### Champs de sortie

```vb
# Champs de sortie
#
# Renvoie quatre champs de la configuration actuelle de la connexion client.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Le tableau contient des types mixtes, donc CStr est utilisé.

    # Le tableau contient des types mixtes, donc CStr est utilisé.
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- Le tableau contient des types mixtes, donc CStr est utilisé.

### Imprimer l'adresse et le port

```vb
# Imprimer l'adresse et le port
#
# Renvoie quatre champs de la configuration actuelle de la connexion client.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Index 2 et 3 - adresse et port.

    # Index 2 et 3 - adresse et port.
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**Explication des paramètres et du déroulement:**

- Index 2 et 3 - adresse et port.

### Lire le chemin du profil

```vb
# Lire le chemin du profil
#
# Renvoie quatre champs de la configuration actuelle de la connexion client.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # L'indice 1 est CurrentProfilePath et non ClientPath.

    # L'indice 1 est CurrentProfilePath et non ClientPath.
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**Explication des paramètres et du déroulement:**

- L'indice 1 est CurrentProfilePath et non ClientPath.

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
