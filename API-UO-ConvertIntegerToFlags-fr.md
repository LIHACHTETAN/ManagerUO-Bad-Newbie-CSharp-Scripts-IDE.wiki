# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Analyse le masque numérique tile flags dans un tableau de noms d'énumération TileFlag.

## Syntaxe exacte

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## Paramètres

- `Group` — Integer : Seuls 1 ou 2 permettent la conversion ; toute autre valeur donne un tableau vide.
- `Value` — Un masque que Arg convertit en Integer-bit 32 signé, puis bridge mène à ulong. Pour les indicateurs de bits 64 élevés, cette forme ne conserve pas le masque complet.

## Retour

Chaînes Array avec des noms TileFlag non nuls, dont les bits sont entièrement présents dans le masque. Le masque 0 donne un tableau vide.

## Comportement

- Group 1 et 2 utilisent le même Enum.GetValues<TileFlag>, et non des répertoires différents. Il s'agit d'une transformation de masque locale ; Les données tiledata ne sont pas demandées.
- L'enregistrement API utilise Any, mais le répartiteur Arg(1) transmet int. int sign-extends négatif lorsqu'il est réduit à ulong. GetTileFlags renvoie également uniquement les bits faibles de 32 sous la forme signed Integer : cette paire compatible ne fournit pas le contrat de bits 64 complet de tiledata.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Analyse le masque numérique tile flags dans un tableau de noms d'énumération TileFlag. A ce stade, les `ConvertTileFlags` sont appelés. Group 1 et 2 utilisent le même Enum.GetValues<TileFlag>, et non des répertoires différents. Il s'agit d'une transformation de masque locale ; Les données tiledata ne sont pas demandées. L'enregistrement API utilise Any, mais le répartiteur Arg(1) transmet int. int sign-extends négatif lorsqu'il est réduit à ulong. GetTileFlags renvoie également uniquement les bits faibles de 32 sous la forme signed Integer : cette paire compatible ne fournit pas le contrat de bits 64 complet de tiledata.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

La méthode `ConvertTileFlags` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ConvertTileFlags`.

Résultat de la commande externe : lignes Array avec des noms de TileFlag non nuls, dont les bits sont entièrement présents dans le masque. Le masque 0 donne un tableau vide.


## Exemples

### Masque nul

```vb
# Masque nul
#
# Analyse le masque numérique tile flags dans un tableau de noms d'énumération TileFlag.
#
# Chaînes Array avec des noms TileFlag non nuls, dont les bits sont entièrement présents dans le
# masque. Le masque 0 donne un tableau vide.

SUB Main()
    # Aucun flag non nul n'est présent dans le masque 0.

    # Aucun flag non nul n'est présent dans le masque 0.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Aucun flag non nul n'est présent dans le masque 0.

### Masque de bit faible

```vb
# Masque de bit faible
#
# Analyse le masque numérique tile flags dans un tableau de noms d'énumération TileFlag.
#
# Chaînes Array avec des noms TileFlag non nuls, dont les bits sont entièrement présents dans le
# masque. Le masque 0 donne un tableau vide.

SUB Main()
    # Le tableau contient les vrais noms TileFlag du masque sélectionné.

    # Le tableau contient les vrais noms TileFlag du masque sélectionné.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- Le tableau contient les vrais noms TileFlag du masque sélectionné.

### Mauvais groupe

```vb
# Mauvais groupe
#
# Analyse le masque numérique tile flags dans un tableau de noms d'énumération TileFlag.
#
# Chaînes Array avec des noms TileFlag non nuls, dont les bits sont entièrement présents dans le
# masque. Le masque 0 donne un tableau vide.

SUB Main()
    # Le groupe 0 n'est pas accepté par cette commande et renvoie un tableau vide.

    # Le groupe 0 n'est pas accepté par cette commande et renvoie un tableau vide.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le groupe 0 n'est pas accepté par cette commande et renvoie un tableau vide.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
