# UO.ClientPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le répertoire d'installation/exécutable du client.

## Syntaxe exacte

```text
UO.ClientPath() -> String
```

## Paramètres

Aucun paramètre.

## Retour

String — chemin d'accès au répertoire. Ce n'est pas Boolean, ni un tableau, ni ID. Un chemin vide signifie que la valeur n'est pas disponible ; ne l'utilisez pas comme dossier de travail actuel par défaut.

## Comportement

- Lit CUOEnviroment.ExecutablePath. Il ne s'agit pas d'un itinéraire routier, d'une liste de waypoints, d'un dossier de script ou d'un chemin d'accès aux données de jeu.
- La commande lit uniquement le chemin, n'ouvre, ne crée ni n'enregistre rien. Le délimiteur de fin ne doit pas être supposé ; l'exemple helper l'ajoute si nécessaire.
- Le nom est jeu/client API et s'écrit UO. ClientPath renvoie le répertoire client, ClientProfilePath renvoie le répertoire du profil actif.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Sélectionne la branche ClientPath et lit bridge.ClientPath.

Enveloppe le chemin dans InjectionValue avec la valeur String ; il n'y a pas de demande de réseau.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Lit CUOEnviroment.ExecutablePath. Il ne s'agit pas d'un itinéraire routier, d'une liste de waypoints, d'un dossier de script ou d'un chemin d'accès aux données de jeu.


## Exemples

### Lire le chemin

```vb
# Lire le chemin
#
# Renvoie le répertoire d'installation/exécutable du client.
#
# String — chemin d'accès au répertoire. Ce n'est pas Boolean, ni un tableau, ni ID. Un chemin
# vide signifie que la valeur n'est pas disponible ; ne l'utilisez pas comme dossier de travail
# actuel par défaut.

SUB Main()
    # Il n'y a pas d'arguments. folder - chaîne ; une valeur vide est traitée séparément.

    # Il n'y a pas d'arguments. folder - chaîne ; une valeur vide est traitée séparément.
    VAR folder = UO.ClientPath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments. folder - chaîne ; une valeur vide est traitée séparément.

### Comparez le dossier client avec le dossier de profil

```vb
# Comparez le dossier client avec le dossier de profil
#
# Renvoie le répertoire d'installation/exécutable du client.
#
# String — chemin d'accès au répertoire. Ce n'est pas Boolean, ni un tableau, ni ID. Un chemin
# vide signifie que la valeur n'est pas disponible ; ne l'utilisez pas comme dossier de travail
# actuel par défaut.

SUB Main()
    # Ces dossiers ont des objectifs différents. Le script affiche les deux lignes sans modifier la
    # configuration ou le profil.

    # Ces dossiers ont des objectifs différents. Le script affiche les deux lignes sans modifier la configuration ou le profil.
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Ces dossiers ont des objectifs différents. Le script affiche les deux lignes sans modifier la configuration ou le profil.

### Fonction complète de construction du chemin d'accès à votre fichier

```vb
# Fonction complète de construction du chemin d'accès à votre fichier
#
# Renvoie le répertoire d'installation/exécutable du client.
#
# String — chemin d'accès au répertoire. Ce n'est pas Boolean, ni un tableau, ni ID. Un chemin
# vide signifie que la valeur n'est pas disponible ; ne l'utilisez pas comme dossier de travail
# actuel par défaut.

SUB Main()
    # ChildPath est affiché dans son intégralité : folder est le répertoire résultant, leaf est le
    # nom du fichier. Il s'agit d'une concaténation de chaînes pour un nom donné, et non d'un
    # normalisateur de chemin universel.
    # Le fichier n'est ni créé ni lu ; Vous pouvez d’abord vérifier la chaîne résultante.

    VAR folder = UO.ClientPath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # Uniquement le nom de votre propre fichier, par exemple sample.json.
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- ChildPath est affiché dans son intégralité : folder est le répertoire résultant, leaf est le nom du fichier. Il s'agit d'une concaténation de chaînes pour un nom donné, et non d'un normalisateur de chemin universel.
- Le fichier n'est ni créé ni lu ; Vous pouvez d’abord vérifier la chaîne résultante.

---

[ru](API-UO-ClientPath) · [en](API-UO-ClientPath-en) · [uk](API-UO-ClientPath-uk) · [de](API-UO-ClientPath-de) · [fr](API-UO-ClientPath-fr) · [it](API-UO-ClientPath-it) · [es](API-UO-ClientPath-es) · [zh-tw](API-UO-ClientPath-zh-tw) · [ja](API-UO-ClientPath-ja) · [ko](API-UO-ClientPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
