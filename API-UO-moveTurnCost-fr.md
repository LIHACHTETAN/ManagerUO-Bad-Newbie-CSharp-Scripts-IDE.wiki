# UO.moveTurnCost

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Coût supplémentaire du changement de direction lors de la recherche d'un chemin.

## Syntaxe exacte

```text
UO.moveTurnCost() -> Any
UO.moveTurnCost(value:Any) -> Any
```

## Paramètres

- `value` — Nouvelle valeur facultative. Entier >=0, négatif devient 0. C'est le poids du parcours, pas des millisecondes : un pas droit coûte 10, un pas diagonal coûte 14, et c'est un ajout par tour.

## Retour

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.

## Comportement

- Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.
- Le retour de la valeur d'origine est affiché pour une exécution normale. Après un crash, les lignes de récupération suivantes ne sont pas exécutées.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Coût supplémentaire du changement de direction lors de la recherche d'un chemin.

Formulaires enregistrés :
```text
UO.moveTurnCost() -> Any
UO.moveTurnCost(value:Any) -> Any
```

Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.

Fragment testé C# :
```csharp
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Coût supplémentaire du changement de direction lors de la recherche d'un chemin.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # Il n’y a pas de disputes, l’État ne change pas.
    # value est la valeur numérique de ce paramètre.

    VAR value = UO.moveTurnCost()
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
# Coût supplémentaire du changement de direction lors de la recherche d'un chemin.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # value=14. Entier >=0, négatif devient 0. C'est le poids du parcours, pas les millisecondes : pas droit
    # coûte 10, diagonale 14, et c'est un ajout par tour.
    # applied affiche la valeur enregistrée, pas la réussite de l'objectif.

    VAR applied = UO.moveTurnCost(14)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explication des paramètres et du déroulement:**

- value=14. Entier >=0, négatif devient 0. C'est le poids du parcours, pas des millisecondes : un pas droit coûte 10, un pas diagonal coûte 14, et c'est un ajout par tour.
- applied affiche la valeur enregistrée, pas la réussite de l'objectif.

### Appliquer à une section du script

```vb
# Appliquer à une section du script
#
# Coût supplémentaire du changement de direction lors de la recherche d'un chemin.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
    # La dernière commande rétablit le réglage après le retour normal du mouvement.

    VAR previous = UO.moveTurnCost()
    UO.moveTurnCost(14)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveTurnCost(previous)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
- La dernière commande rétablit le réglage après le retour normal du mouvement.

---

[ru](API-UO-moveTurnCost) · [en](API-UO-moveTurnCost-en) · [uk](API-UO-moveTurnCost-uk) · [de](API-UO-moveTurnCost-de) · [fr](API-UO-moveTurnCost-fr) · [it](API-UO-moveTurnCost-it) · [es](API-UO-moveTurnCost-es) · [zh-tw](API-UO-moveTurnCost-zh-tw) · [ja](API-UO-moveTurnCost-ja) · [ko](API-UO-moveTurnCost-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
