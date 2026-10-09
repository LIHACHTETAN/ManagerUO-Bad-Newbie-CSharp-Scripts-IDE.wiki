# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.

## Syntaxe exacte

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## Paramètres

- `ClilocID` — Obligatoire, Integer est le ID du message localisé, pas le serial de l'objet, ni le graphic. Par exemple, le numéro de row[0] résulte GetTooltipRec.
- `Params` — Substitutions obligatoires Array<String> dans l'ordre ~1_...~, ~2_...~. Une valeur scalaire est autorisée : elle devient un tableau d'une chaîne. Pour un modèle sans paramètres, vous pouvez passer une chaîne vide. L'élément #number fait référence à un autre cliloc. Les éléments sont convertis en chaînes ; Il est préférable de passer des chaînes explicitement.

## Retour

String - modèle traduit avec substitutions de Params. S'il n'y a pas de chargeur cliloc, une chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de diagnostic MegaCliloc : missing avec ce numéro et les paramètres substitués. Ne renvoie pas cliloc ID ni un signe de réussite.

## Comportement

- Lit les fichiers du jeu et n'envoie pas de requête réseau. Les Params sont connectés par des onglets et transmis à ClilocLoader. La fonction externe DWScript a une forme supplémentaire sans Params ; dans cet enregistrement BASIC, les deux arguments sont requis.
- Pour les propriétés de l'objet, commencez par GetTooltipRec(ObjID) : le numéro de message et l'objet sont différents ID. Pour le texte final de toutes les propriétés, utilisez GetTooltip(ObjID).
- Répertoire principal : 

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis. A ce stade, les `GetClilocById` sont appelés. Lit les fichiers du jeu et n'envoie pas de requête réseau. Les Params sont connectés par des onglets et transmis à ClilocLoader. La fonction externe DWScript a une forme supplémentaire sans Params ; dans cet enregistrement BASIC, les deux arguments sont requis. Pour les propriétés de l'objet, commencez par GetTooltipRec(ObjID) : le numéro de message et l'objet sont différents ID. Pour le texte final de toutes les propriétés, utilisez GetTooltip(ObjID). Référence principale : 

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

La méthode `GetClilocById` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetClilocById`.

Résultat de la commande externe : String - modèle traduit avec substitutions de Params. S'il n'y a pas de chargeur cliloc, une chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de diagnostic MegaCliloc : missing avec ce numéro et les paramètres substitués. Ne renvoie pas cliloc ID ni un signe de réussite.


## Exemples

### Modèle sans caractères génériques

```vb
# Modèle sans caractères génériques
#
# Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.
#
# String - modèle traduit avec substitutions de Params. S'il n'y a pas de chargeur cliloc, une
# chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de
# diagnostic MegaCliloc : missing avec ce numéro et les paramètres substitués. Ne renvoie pas
# cliloc ID ni un signe de réussite.

SUB Main()
    # ClilocID=1042971 - numéro d'exemple ; remplacez par ce dont vous avez besoin. Params est la
    # chaîne vide transmise comme seule valeur vide.
    # Pour un modèle sans marqueurs génériques, un paramètre vide ne modifie pas le texte. Si le
    # modèle attend des données, transmettez un tableau comme dans l'exemple suivant.

    # ClilocID=1042971 - numéro d'exemple ; remplacez par ce dont vous avez besoin. Params est la chaîne vide transmise comme seule valeur vide.
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**Explication des paramètres et du déroulement:**

- ClilocID=1042971 - numéro d'exemple ; remplacez par ce dont vous avez besoin. Params est la chaîne vide transmise comme seule valeur vide.
- Pour un modèle sans marqueurs génériques, un paramètre vide ne modifie pas le texte. Si le modèle attend des données, transmettez un tableau comme dans l'exemple suivant.

### Passer deux valeurs

```vb
# Passer deux valeurs
#
# Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.
#
# String - modèle traduit avec substitutions de Params. S'il n'y a pas de chargeur cliloc, une
# chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de
# diagnostic MegaCliloc : missing avec ce numéro et les paramètres substitués. Ne renvoie pas
# cliloc ID ni un signe de réussite.

SUB Main()
    # ClilocID=1042971 est un exemple de modèle. args[0] et args[1] occupent les positions des
    # premier et deuxième paramètres.
    # L'index DIM[1] crée deux éléments : 0 à 1. Utilisez un modèle ID qui attend les paramètres
    # appropriés.

    # ClilocID=1042971 est un exemple de modèle. args[0] et args[1] occupent les positions des premier et deuxième paramètres.
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**Explication des paramètres et du déroulement:**

- ClilocID=1042971 est un exemple de modèle. args[0] et args[1] occupent les positions des premier et deuxième paramètres.
- L'index DIM[1] crée deux éléments : 0 à 1. Utilisez un modèle ID qui attend les paramètres appropriés.

### Traduire le premier bien immobilier

```vb
# Traduire le premier bien immobilier
#
# Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.
#
# String - modèle traduit avec substitutions de Params. S'il n'y a pas de chargeur cliloc, une
# chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de
# diagnostic MegaCliloc : missing avec ce numéro et les paramètres substitués. Ne renvoie pas
# cliloc ID ni un signe de réussite.

SUB Main()
    # Le premier argument est la propriété clilocID ; le second est son tableau fini Params.
    # La présence d'au moins un enregistrement est vérifiée. Tous les paramètres sont reçus du
    # serveur et sont transmis avec leur ID.

    # Le premier argument est la propriété clilocID ; le second est son tableau fini Params.
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le premier argument est la propriété clilocID ; le second est son tableau fini Params.
- La présence d'au moins un enregistrement est vérifiée. Tous les paramètres sont reçus du serveur et sont transmis avec leur ID.

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
