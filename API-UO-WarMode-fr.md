# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou interroge le mode de combat du personnage.

## Syntaxe exacte

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## Paramètres

- `mode` — Integer en option : 0 est désactivé, toute valeur non nulle est activée. Le formulaire sans arguments lit uniquement.

## Retour

Sans arguments Integer Boolean : 1 - Player actuel en mode combat, 0 - mode paisible / pas de Player. De mode à Unit, il n’y a aucun résultat.

## Comportement

- WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec le mode sélectionné ; sans Player, la requête n'est pas exécutée.
- N'attribuez pas le résultat d'un formulaire avec un argument à une variable. Une relecture immédiate ne constitue pas une confirmation en ligne.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WarMode

Lit ou interroge le mode de combat du personnage.

WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec le mode sélectionné ; sans Player, la requête n'est pas exécutée.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WarMode`.

#### 2. WarMode

WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec le mode sélectionné ; sans Player, la requête n'est pas exécutée.

Sans arguments Integer Boolean : 1 - Player actuel en mode combat, 0 - mode paisible / pas de Player. De mode à Unit, il n’y a aucun résultat.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WarMode`.

N'attribuez pas le résultat d'un formulaire avec un argument à une variable. Une relecture immédiate ne constitue pas une confirmation en ligne.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit ou interroge le mode de combat du personnage.
#
# Sans arguments Integer Boolean : 1 - Player actuel en mode combat, 0 - mode paisible/non
# Player. De mode à Unit, il n’y a aucun résultat.

Sub Main()
    # Lit ou interroge le mode de combat du personnage.

    # Lit ou interroge le mode de combat du personnage.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit ou interroge le mode de combat du personnage.

### Option explicite

```vb
# Option explicite
#
# Lit ou interroge le mode de combat du personnage.
#
# Sans arguments Integer Boolean : 1 - Player actuel en mode combat, 0 - mode paisible/non
# Player. De mode à Unit, il n’y a aucun résultat.

Sub Main()
    # WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec
    # mode sélectionné ; sans Player, la requête n'est pas exécutée.

    # WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec le mode sélectionné ; sans Player, la requête n'est pas exécutée.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**Explication des paramètres et du déroulement:**

- WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec le mode sélectionné ; sans Player, la requête n'est pas exécutée.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit ou interroge le mode de combat du personnage.
#
# Sans arguments Integer Boolean : 1 - Player actuel en mode combat, 0 - mode paisible/non
# Player. De mode à Unit, il n’y a aucun résultat.

Sub Main()
    # N'attribuez pas le résultat d'un formulaire avec un argument à une variable. Une relecture immédiate n'est pas
    # est une confirmation du réseau.

    # N'attribuez pas le résultat d'un formulaire avec un argument à une variable. Une relecture immédiate ne constitue pas une confirmation en ligne.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**Explication des paramètres et du déroulement:**

- N'attribuez pas le résultat d'un formulaire avec un argument à une variable. Une relecture immédiate ne constitue pas une confirmation en ligne.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
