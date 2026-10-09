# UO.moveCheckStamina

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Endurance minimale pour les commandes de mouvement.

## Syntaxe exacte

```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

## Paramètres

- `value` — Nouvelle valeur facultative. Entier >=0 ; le négatif devient 0. Zéro désactive la vérification du seuil.

## Retour

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.

## Comportement

- Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.
- Le retour de la valeur d'origine est affiché pour une exécution normale. Après un crash, les lignes de récupération suivantes ne sont pas exécutées.
- La valeur par défaut est 1. La valeur 0 désactive cette vérification locale ; positif définit l'endurance minimale. En dessous du seuil, le lancement est rejeté ou le mouvement est arrêté plutôt que d'attendre que l'endurance soit restaurée.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Endurance minimale pour les commandes de mouvement.

Formulaires enregistrés :
```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

Le paramètre est stocké dans l'état runtime et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.

Fragment testé C# :
```csharp
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Endurance minimale pour les commandes de mouvement.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # Il n’y a pas de disputes, l’État ne change pas.
    # value est la valeur numérique de ce paramètre.

    VAR value = UO.moveCheckStamina()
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
# Endurance minimale pour les commandes de mouvement.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # value=15. Entier >=0 ; le négatif devient 0. Zéro désactive la vérification du seuil.
    # applied affiche la valeur enregistrée, pas la réussite de l'objectif.

    VAR applied = UO.moveCheckStamina(15)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explication des paramètres et du déroulement:**

- value=15. Entier >=0 ; le négatif devient 0. Zéro désactive la vérification du seuil.
- applied affiche la valeur enregistrée, pas la réussite de l'objectif.

### Appliquer à une section du script

```vb
# Appliquer à une section du script
#
# Endurance minimale pour les commandes de mouvement.
#
# Integer est la valeur actuellement enregistrée. Sans argument, il lit seulement ; avec l'argument renvoie
# la valeur après application des règles est plus élevée. Il s’agit d’un paramètre et non du résultat d’un mouvement.

SUB Main()
    # previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
    # La dernière commande rétablit le réglage après le retour normal du mouvement.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- previous stocke le paramètre d'origine ; NewMoveXY est limité à 3000 ms.
- La dernière commande rétablit le réglage après le retour normal du mouvement.

---

[ru](API-UO-moveCheckStamina) · [en](API-UO-moveCheckStamina-en) · [uk](API-UO-moveCheckStamina-uk) · [de](API-UO-moveCheckStamina-de) · [fr](API-UO-moveCheckStamina-fr) · [it](API-UO-moveCheckStamina-it) · [es](API-UO-moveCheckStamina-es) · [zh-tw](API-UO-moveCheckStamina-zh-tw) · [ja](API-UO-moveCheckStamina-ja) · [ko](API-UO-moveCheckStamina-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
