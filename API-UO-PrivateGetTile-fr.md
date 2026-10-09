# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche le premier graphic dans la plage donnée dans la cellule locale.

## Syntaxe exacte

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## Paramètres

- `x` — Coordonnées mondiales Integer de la carte actuelle.
- `y` — Coordonnées mondiales Integer de la carte actuelle.
- `unknown` — Le paramètre Legacy de Integer est conservé dans la syntaxe, mais bridge ne l'utilise pas.
- `minTile` — Integer limites inclusives de graphic. L'ordre ne change pas automatiquement ; minTile>maxTile ne donne pas de correspondance.
- `maxTile` — Integer limites inclusives de graphic. L'ordre ne change pas automatiquement ; minTile>maxTile ne donne pas de correspondance.

## Retour

String "0xXXXX" du premier graphic approprié ; "0x0000" - aucune correspondance ou carte non chargée. Le vrai graphic=0 a aussi cette idée.

## Comportement

- PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Ne filtre pas uniquement Static et ne prend pas en compte hue/hauteur.
- Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Guard de la carte manquante renvoie l'ancien no-match sentinel.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. PrivateGetTile

Recherche le premier graphic dans la plage donnée dans la cellule locale.

PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Ne filtre pas uniquement Static et ne prend pas en compte hue/hauteur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Ne filtre pas uniquement Static et ne prend pas en compte hue/hauteur.

String "0xXXXX" du premier graphic approprié ; "0x0000" - aucune correspondance ou carte non chargée. Le vrai graphic=0 a aussi cette idée.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PrivateGetTile`.

Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Guard de la carte manquante renvoie l'ancien no-match sentinel.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Recherche le premier graphic dans la plage donnée dans la cellule locale.
#
# String "0xXXXX" du premier graphic approprié ; "0x0000" - aucune correspondance ou carte non chargée.
# Le vrai graphic=0 a aussi cette idée.

Sub Main()
    # Recherche le premier graphic dans la plage donnée dans la cellule locale.

    # Recherche le premier graphic dans la plage donnée dans la cellule locale.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**Explication des paramètres et du déroulement:**

- Recherche le premier graphic dans la plage donnée dans la cellule locale.

### Option explicite

```vb
# Option explicite
#
# Recherche le premier graphic dans la plage donnée dans la cellule locale.
#
# String "0xXXXX" du premier graphic approprié ; "0x0000" - aucune correspondance ou carte non chargée.
# Le vrai graphic=0 a aussi cette idée.

Sub Main()
    # PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre cartographique et compare
    # graphic>=minTile && graphic<=maxTile. Ne filtre pas uniquement Static et ne prend pas en compte hue/hauteur.

    # PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Ne filtre pas uniquement Static et ne prend pas en compte hue/hauteur.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**Explication des paramètres et du déroulement:**

- PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Ne filtre pas uniquement Static et ne prend pas en compte hue/hauteur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Recherche le premier graphic dans la plage donnée dans la cellule locale.
#
# String "0xXXXX" du premier graphic approprié ; "0x0000" - aucune correspondance ou carte non chargée.
# Le vrai graphic=0 a aussi cette idée.

Sub Main()
    # Aucune demande Pathfinder/serveur. Pour une utilisation à géométrie structurée précise
    # GetWorldCell/ReadStaticsXY. Guard de la carte manquante renvoie l'ancien no-match sentinel.

    # Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Guard de la carte manquante renvoie l'ancien no-match sentinel.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Guard de la carte manquante renvoie l'ancien no-match sentinel.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
