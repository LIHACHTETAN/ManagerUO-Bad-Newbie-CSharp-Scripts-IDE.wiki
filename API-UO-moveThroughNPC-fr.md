# UO.moveThroughNPC

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Autoriser les tentatives de passage à travers les personnages.

## Syntaxe exacte

```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

## Paramètres

- `value` — Nouvelle valeur facultative. Entier >=0, négatif devient 0 ; le positif permet la tentative. Un avoidMobiles explicite spécifie la contrainte inverse pour un seul appel.

## Retour

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.

## Comportement

- Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.
- Le retour de la valeur d'origine est affiché pour une exécution normale. Après un crash, les lignes de récupération suivantes ne sont pas exécutées.
- La valeur par défaut est 1000. La valeur 0 enregistre les caractères chargés comme obstacles ; la valeur >0 permet de tenter de les traverser. Il ne s'agit pas d'un seuil d'endurance : les valeurs 1 et 1000 incluent le même mode. L'interdiction d'accès au serveur reste en vigueur.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Autoriser les tentatives de passage à travers les personnages.

Formulaires enregistrés :
```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.

Fragment testé C# :
```csharp
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Autoriser les tentatives de passage à travers les personnages.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # Il n’y a pas de disputes, l’État ne change pas.
    # value est la valeur numérique de ce paramètre.

    VAR value = UO.moveThroughNPC()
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
# Autoriser les tentatives de passage à travers les personnages.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # value=0. Entier >=0, négatif devient 0 ; le positif permet la tentative. Explicite
    # avoidMobiles spécifie la limite inverse pour un appel individuel.
    # applied affiche la valeur enregistrée, pas la réussite de l'objectif.

    VAR applied = UO.moveThroughNPC(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explication des paramètres et du déroulement:**

- value=0. Entier >=0, négatif devient 0 ; le positif permet la tentative. avoidMobiles explicite spécifie la contrainte inverse pour un seul appel.
- applied affiche la valeur enregistrée, pas la réussite de l'objectif.

### Appliquer à une section du script

```vb
# Appliquer à une section du script
#
# Autoriser les tentatives de passage à travers les personnages.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
    # La dernière commande rétablit le réglage après le retour normal du mouvement.

    VAR previous = UO.moveThroughNPC()
    UO.moveThroughNPC(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughNPC(previous)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
- La dernière commande rétablit le réglage après le retour normal du mouvement.

---

[ru](API-UO-moveThroughNPC) · [en](API-UO-moveThroughNPC-en) · [uk](API-UO-moveThroughNPC-uk) · [de](API-UO-moveThroughNPC-de) · [fr](API-UO-moveThroughNPC-fr) · [it](API-UO-moveThroughNPC-it) · [es](API-UO-moveThroughNPC-es) · [zh-tw](API-UO-moveThroughNPC-zh-tw) · [ja](API-UO-moveThroughNPC-ja) · [ko](API-UO-moveThroughNPC-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
