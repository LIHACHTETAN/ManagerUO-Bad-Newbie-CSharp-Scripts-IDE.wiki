# UO.SetWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le mode combat ou pacifique du personnage.

## Syntaxe exacte

```text
UO.SetWarMode(Value:Any) -> Unit
```

## Paramètres

- `Value` — 0 - mode paisible ; tout entier non nul est le mode combat.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- WarMode passe le mode à GameActions.ToggleWarMode : 0 est désactivé, toute valeur non nulle est activée. Sans Player, il n’y a pas d’action.
- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande le mode combat ou pacifique du personnage.

WarMode passe le mode à GameActions.ToggleWarMode : 0 est désactivé, toute valeur non nulle est activée. Sans Player, il n’y a pas d’action.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. WarMode

WarMode passe le mode à GameActions.ToggleWarMode : 0 est désactivé, toute valeur non nulle est activée. Sans Player, il n’y a pas d’action.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WarMode`.

Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande le mode combat ou pacifique du personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande le mode combat ou pacifique du personnage.

    # Demande le mode combat ou pacifique du personnage.
    UO.SetWarMode(1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande le mode combat ou pacifique du personnage.

### Option explicite

```vb
# Option explicite
#
# Demande le mode combat ou pacifique du personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # WarMode transfère le mode vers GameActions.ToggleWarMode : 0 désactive toute valeur non nulle
    # comprend. Sans Player, il n’y a pas d’action.

    # WarMode passe le mode à GameActions.ToggleWarMode : 0 est désactivé, toute valeur non nulle est activée. Sans Player, il n’y a pas d’action.
    UO.SetWarMode(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- WarMode passe le mode à GameActions.ToggleWarMode : 0 est désactivé, toute valeur non nulle est activée. Sans Player, il n’y a pas d’action.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande le mode combat ou pacifique du personnage.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; attente intégrée
    # aucune confirmation.

    # Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode est passé comme argument distinct
    UO.SetWarMode(mode)
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge envoie une requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

---

[ru](API-UO-SetWarMode) · [en](API-UO-SetWarMode-en) · [uk](API-UO-SetWarMode-uk) · [de](API-UO-SetWarMode-de) · [fr](API-UO-SetWarMode-fr) · [it](API-UO-SetWarMode-it) · [es](API-UO-SetWarMode-es) · [zh-tw](API-UO-SetWarMode-zh-tw) · [ja](API-UO-SetWarMode-ja) · [ko](API-UO-SetWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
