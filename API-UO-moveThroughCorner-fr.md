# UO.moveThroughCorner

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.

## Syntaxe exacte

```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

## Paramètres

- `value` — Nouvelle valeur facultative. 0 interdit, non nul devient 1. Si les deux cases latérales sont bloquées, moveBetweenTwoCorners est appliqué.

## Retour

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.

## Comportement

- Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.
- Le retour de la valeur d'origine est affiché pour une exécution normale. Après un crash, les lignes de récupération suivantes ne sont pas exécutées.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.

Formulaires enregistrés :
```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.

Fragment testé C# :
```csharp
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # Il n’y a pas de disputes, l’État ne change pas.
    # value est la valeur numérique de ce paramètre.

    VAR value = UO.moveThroughCorner()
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
# Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # value=0. 0 interdit, non nul devient 1. Si les deux cellules latérales sont bloquées,
    # moveBetweenTwoCorners s'applique.
    # applied affiche la valeur enregistrée, pas la réussite de l'objectif.

    VAR applied = UO.moveThroughCorner(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explication des paramètres et du déroulement:**

- value=0. 0 interdit, non nul devient 1. Si les deux cases latérales sont bloquées, moveBetweenTwoCorners est appliqué.
- applied affiche la valeur enregistrée, pas la réussite de l'objectif.

### Appliquer à une section du script

```vb
# Appliquer à une section du script
#
# Résolution de la diagonale entre les cellules avec une cellule latérale bloquée.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
    # La dernière commande rétablit le réglage après le retour normal du mouvement.

    VAR previous = UO.moveThroughCorner()
    UO.moveThroughCorner(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughCorner(previous)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
- La dernière commande rétablit le réglage après le retour normal du mouvement.

---

[ru](API-UO-moveThroughCorner) · [en](API-UO-moveThroughCorner-en) · [uk](API-UO-moveThroughCorner-uk) · [de](API-UO-moveThroughCorner-de) · [fr](API-UO-moveThroughCorner-fr) · [it](API-UO-moveThroughCorner-it) · [es](API-UO-moveThroughCorner-es) · [zh-tw](API-UO-moveThroughCorner-zh-tw) · [ja](API-UO-moveThroughCorner-ja) · [ko](API-UO-moveThroughCorner-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
