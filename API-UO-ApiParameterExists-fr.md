# UO.ApiParameterExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie une valeur intrinsèque ou un sélecteur d’objet.

## Syntaxe exacte

```text
UO.ApiParameterExists(name:String) -> Integer
```

## Paramètres

- `name` — String obligatoire: nom enregistré exact, pas une expression d’appel. Casse et espaces extérieurs ignorés; aucun ajout de UO. Nom vide/inconnu: 0. Procédures utilisateur exclues.

## Retour

Integer 1 si enregistré, sinon 0; comparaisons avec TRUE/FALSE ou 1/0 possibles. Aucune confirmation d’objet, d’action ou d’autorisation serveur.

## Comportement

- La casse est ignorée. InjectionApi enregistre Basic sans préfixe, InjectionApiUO le jeu avec UO. Un ancien appel abrégé produit SC005 avec suggestion UO.; aucune exécution implicite. Les valeurs de caractéristiques exigent aussi UO. ApiNameExists, ApiSignatureExists et ApiParameterExists retirent les espaces extérieurs puis vérifient le nom exact sans ajouter de préfixe. Ils lisent les métadonnées, pas le serveur. GetType(TypeName), opérateur de réflexion VB.NET, est absent.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ApiParameterExists

Vérifie si la valeur runtime ou un objet nommé est enregistré. La casse des noms n'est pas importante. InjectionApi enregistre la bibliothèque Basic sans préfixe, InjectionApiUO enregistre les appels de jeu avec UO. Avec l'ancien appel court, l'analyseur génère SC005 et suggère le remplacement enregistré UO. il n'y a pas d'exécution cachée de l'ancien appel. Les valeurs des statistiques des personnages nécessitent également UO. ApiNameExists, ApiSignatureExists et ApiParameterExists suppriment les espaces sur les bords et vérifient le nom exact enregistré sans ajouter de préfixe. Il s'agit d'une vérification des métadonnées et non de l'état du serveur. L'opérateur de réflexion VB.NET GetType(TypeName) n'est pas implémenté dans le moteur.

```csharp
public int ApiParameterExists(string name)
        {
            string value = (name ?? string.Empty).Trim();
            if (value.Length == 0)
                return 0;

            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))
                return 1;

            return metadata.IntrinsicVariableExists(value) ? 1 : 0;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ApiParameterExists`.

Résultat de la commande externe : Integer 1 si inscription existe, sinon 0. Les comparaisons avec TRUE/FALSE ou 1/0 sont acceptables. Le résultat ne confirme ni l'existence de l'objet du jeu, ni le succès de l'action, ni la résolution du serveur.


## Exemples

### UO.ApiParameterExists — 1

```vb
# UO.ApiParameterExists — 1
#
# Vérifie une valeur intrinsèque ou un sélecteur d’objet.
#
# Integer 1 si enregistré, sinon 0; comparaisons avec TRUE/FALSE ou 1/0 possibles. Aucune
# confirmation d’objet, d’action ou d’autorisation serveur.

SUB Main()
    # Le premier exemple vérifie un nom de jeu UO. explicite et renvoie 1. Nom exact et nombre
    # d’arguments éventuel figurent dans l’appel.

    RETURN UO.ApiParameterExists('UO.GetHP')
END SUB
```

**Explication des paramètres et du déroulement:**

- Le premier exemple vérifie un nom de jeu UO. explicite et renvoie 1. Nom exact et nombre d’arguments éventuel figurent dans l’appel.

### UO.ApiParameterExists — 2

```vb
# UO.ApiParameterExists — 2
#
# Vérifie une valeur intrinsèque ou un sélecteur d’objet.
#
# Integer 1 si enregistré, sinon 0; comparaisons avec TRUE/FALSE ou 1/0 possibles. Aucune
# confirmation d’objet, d’action ou d’autorisation serveur.

SUB Main()
    # Le deuxième vérifie Basic ou un sélecteur: Int(value) existe, Int() non; backpack est un
    # sélecteur. Résultat 1 ou "1:0" selon les appels.

    VAR name = 'backpack'
    RETURN UO.ApiParameterExists(name)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le deuxième vérifie Basic ou un sélecteur: Int(value) existe, Int() non; backpack est un sélecteur. Résultat 1 ou "1:0" selon les appels.

### UO.ApiParameterExists — 3

```vb
# UO.ApiParameterExists — 3
#
# Vérifie une valeur intrinsèque ou un sélecteur d’objet.
#
# Integer 1 si enregistré, sinon 0; comparaisons avec TRUE/FALSE ou 1/0 possibles. Aucune
# confirmation d’objet, d’action ou d’autorisation serveur.

SUB Main()
    # Le troisième définit tout le helper et compare une forme courte supprimée ou une arité absente
    # à une forme valide. name, first, second, count transmettent noms/nombre sans modification.
    # Résultat 0 pour les appels, "0:1" pour les valeurs.

    RETURN CompareNames('GetHP','UO.GetHP')
END SUB

FUNCTION CompareNames(first,second)
    RETURN CStr(UO.ApiParameterExists(first)) + ":" + CStr(UO.ApiParameterExists(second))
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- Le troisième définit tout le helper et compare une forme courte supprimée ou une arité absente à une forme valide. name, first, second, count transmettent noms/nombre sans modification. Résultat 0 pour les appels, "0:1" pour les valeurs.

---

[ru](API-UO-ApiParameterExists) · [en](API-UO-ApiParameterExists-en) · [uk](API-UO-ApiParameterExists-uk) · [de](API-UO-ApiParameterExists-de) · [fr](API-UO-ApiParameterExists-fr) · [it](API-UO-ApiParameterExists-it) · [es](API-UO-ApiParameterExists-es) · [zh-tw](API-UO-ApiParameterExists-zh-tw) · [ja](API-UO-ApiParameterExists-ja) · [ko](API-UO-ApiParameterExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
