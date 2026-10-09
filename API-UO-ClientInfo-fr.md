# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit de brèves informations sur le client en cours d’exécution.

## Syntaxe exacte

```text
UO.ClientInfo() -> Array
```

## Paramètres

Aucun paramètre.

## Retour

Array sur trois String : [0] - nom du produit, [1] - version du client en cours d'exécution, [2] - répertoire client. Les indices commencent par 0. Il ne s'agit pas de la chaîne JSON ni d'un dictionnaire.

## Comportement

- Les données sont lues à partir de RuntimeProductName, RuntimeProductVersion et ClientPath. La commande ne change rien et n'envoie rien au serveur.
- Utilisez GetArrayLength avant l’indexation dans une fonction d’assistance générale. Ne confondez pas les informations du client avec les statistiques du personnage ou la version du serveur.
- Lit les informations sur le client actuel ClassicUO.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit trois propriétés de bridge dans l'ordre indiqué.

Crée un nouveau tableau de trois chaînes InjectionValue.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

La fonction ne répertorie pas les plugins installés, le matériel informatique ou les scripts disponibles.


## Exemples

### Lisez les trois champs

```vb
# Lisez les trois champs
#
# Lit de brèves informations sur le client en cours d’exécution.
#
# Array sur trois String : [0] - nom du produit, [1] - version du client en cours d'exécution,
# [2] - répertoire client. Les indices commencent par 0. Il ne s'agit pas de la chaîne JSON ni
# d'un dictionnaire.

SUB Main()
    # 0 - produit, 1 - version, 2 - catalogue. La valeur de la version est prise au démarrage ; dans
    # l'exemple, il n'est pas corrigé.

    # 0 - produit, 1 - version, 2 - catalogue. La valeur de la version est prise au démarrage ; dans l'exemple, il n'est pas corrigé.
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 - produit, 1 - version, 2 - catalogue. La valeur de la version est prise au démarrage ; dans l'exemple, il n'est pas corrigé.

### Boucle à travers le tableau

```vb
# Boucle à travers le tableau
#
# Lit de brèves informations sur le client en cours d’exécution.
#
# Array sur trois String : [0] - nom du produit, [1] - version du client en cours d'exécution,
# [2] - répertoire client. Les indices commencent par 0. Il ne s'agit pas de la chaîne JSON ni
# d'un dictionnaire.

SUB Main()
    # GetArrayLength renvoie le nombre de champs. Le dernier index valide est égal à la longueur
    # moins 1.

    # GetArrayLength renvoie le nombre de champs. Le dernier index valide est égal à la longueur moins 1.
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- GetArrayLength renvoie le nombre de champs. Le dernier index valide est égal à la longueur moins 1.

### Fonction complète d'obtention de la signature du client

```vb
# Fonction complète d'obtention de la signature du client
#
# Lit de brèves informations sur le client en cours d’exécution.
#
# Array sur trois String : [0] - nom du produit, [1] - version du client en cours d'exécution,
# [2] - répertoire client. Les indices commencent par 0. Il ne s'agit pas de la chaîne JSON ni
# d'un dictionnaire.

SUB Main()
    # ClientCaption renvoie une chaîne de titre et de version. Le tableau d'origine n'est pas
    # modifié.

    # ClientCaption renvoie une chaîne de titre et de version. Le tableau d'origine n'est pas modifié.
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- ClientCaption renvoie une chaîne de titre et de version. Le tableau d'origine n'est pas modifié.

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
