# UO.moveOpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Tentatives d'ouvrir les portes dans le sens de la marche.

## Syntaxe exacte

```text
UO.moveOpenDoor() -> Any
UO.moveOpenDoor(value:Any) -> Any
```

## Paramètres

- `value` — Nouvelle valeur facultative. 0 s'éteint, non nul devient 1. Un openDoors explicite dans NewMoveXY/MoveXYZ remplace cet indicateur pour la durée de l'appel.

## Retour

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.

## Comportement

- Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.
- Le retour de la valeur d'origine est affiché pour une exécution normale. Après un crash, les lignes de récupération suivantes ne sont pas exécutées.
- 0 par défaut. À 1, les cellules de porte sont considérées comme praticables pendant A* ; une tentative d'ouverture d'une porte adjacente spécifique est effectuée avant l'étape. S'il n'y a aucun objet porte connu, la requête OpenDoor est utilisée.
- Ce drapeau ne ferme pas la porte lui-même. Fermer une porte ouverte par un personnage est un paramètre client distinct ; une porte verrouillée ou une interdiction de serveur peut perturber l'itinéraire.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Tentatives d'ouvrir les portes dans le sens de la marche.

Formulaires enregistrés :
```text
UO.moveOpenDoor() -> Any
UO.moveOpenDoor(value:Any) -> Any
```

Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.

Fragment testé C# :
```csharp
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Tentatives d'ouvrir les portes dans le sens de la marche.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # Il n’y a pas de disputes, l’État ne change pas.
    # value est la valeur numérique de ce paramètre.

    VAR value = UO.moveOpenDoor()
    UO.Print(STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas de disputes, l’État ne change pas.
- value est la valeur numérique de ce paramètre.

### Définir une valeur explicite

```vb
# Définir une valeur explicite
#
# Tentatives d'ouvrir les portes dans le sens de la marche.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # value=1. 0 s'éteint, non nul devient 1. openDoors explicite dans NewMoveXY/MoveXYZ remplace
    # ce drapeau est pour la durée de l'appel.
    # applied affiche la valeur enregistrée, pas la réussite de l'objectif.

    VAR applied = UO.moveOpenDoor(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explication des paramètres et du déroulement:**

- value=1. 0 s'éteint, non nul devient 1. Un openDoors explicite dans NewMoveXY/MoveXYZ remplace cet indicateur pour la durée de l'appel.
- applied affiche la valeur enregistrée, pas la réussite de l'objectif.

### Appliquer à une section du script

```vb
# Appliquer à une section du script
#
# Tentatives d'ouvrir les portes dans le sens de la marche.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
    # La dernière commande rétablit le réglage après le retour normal du mouvement.

    VAR previous = UO.moveOpenDoor()
    UO.moveOpenDoor(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveOpenDoor(previous)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
- La dernière commande rétablit le réglage après le retour normal du mouvement.

---

[ru](API-UO-moveOpenDoor) · [en](API-UO-moveOpenDoor-en) · [uk](API-UO-moveOpenDoor-uk) · [de](API-UO-moveOpenDoor-de) · [fr](API-UO-moveOpenDoor-fr) · [it](API-UO-moveOpenDoor-it) · [es](API-UO-moveOpenDoor-es) · [zh-tw](API-UO-moveOpenDoor-zh-tw) · [ja](API-UO-moveOpenDoor-ja) · [ko](API-UO-moveOpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
