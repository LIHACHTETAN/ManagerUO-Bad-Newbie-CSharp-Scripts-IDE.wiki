# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les chaînes d'éléments du modèle de menu contextuel actuel.

## Syntaxe exacte

```text
UO.GetContextMenu() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Lignes Array de ServerMenus.Context.GetYokoItems(); s'il n'y a pas de modèle, un tableau vide.

## Comportement

- N'envoie pas RequestContextMenu et n'attend pas de réponse du serveur. Pour obtenir un nouveau menu, demandez-le d'abord séparément et attendez que le modèle apparaisse. ClearContextMenu supprime le modèle après lecture.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit les chaînes d'éléments du modèle de menu contextuel actuel. A ce stade, les `GetContextMenu` sont appelés. N'envoie pas RequestContextMenu et n'attend pas de réponse du serveur. Pour obtenir un nouveau menu, demandez-le d'abord séparément et attendez que le modèle apparaisse. ClearContextMenu supprime le modèle après lecture.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. StringArray

La méthode `StringArray` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `StringArray`.

#### 3. StringArray

La méthode `StringArray` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `StringArray`.

#### 4. GetContextMenu

La méthode `GetContextMenu` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetContextMenu`.

#### 5. GetYokoItems

La méthode `GetYokoItems` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; fonction `GetYokoItems`.

#### 6. GetYokoItems

La méthode `GetYokoItems` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; fonction `GetYokoItems`.

Résultat de la commande externe : Lignes Array de ServerMenus.Context.GetYokoItems(); s'il n'y a pas de modèle, un tableau vide.


## Exemples

### Lire le menu actuel

```vb
# Lire le menu actuel
#
# Lit les chaînes d'éléments du modèle de menu contextuel actuel.
#
# Lignes Array de ServerMenus.Context.GetYokoItems(); s'il n'y a pas de modèle, un tableau vide.

SUB Main()
    # Le modèle existant est lu.

    # Le modèle existant est lu.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- Le modèle existant est lu.

### Demander et lire plus tard

```vb
# Demander et lire plus tard
#
# Lit les chaînes d'éléments du modèle de menu contextuel actuel.
#
# Lignes Array de ServerMenus.Context.GetYokoItems(); s'il n'y a pas de modèle, un tableau vide.

SUB Main()
    # 500 ms - exemple de pause, pas une garantie de réponse du serveur ; un tableau vide est
    # acceptable.

    # 500 ms - exemple de pause, pas une garantie de réponse du serveur ; un tableau vide est acceptable.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Explication des paramètres et du déroulement:**

- 500 ms - exemple de pause, pas une garantie de réponse du serveur ; un tableau vide est acceptable.

### Photo avant nettoyage

```vb
# Photo avant nettoyage
#
# Lit les chaînes d'éléments du modèle de menu contextuel actuel.
#
# Lignes Array de ServerMenus.Context.GetYokoItems(); s'il n'y a pas de modèle, un tableau vide.

SUB Main()
    # Le tableau enregistré ne disparaît pas après avoir effacé le modèle de menu.

    # Le tableau enregistré ne disparaît pas après avoir effacé le modèle de menu.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le tableau enregistré ne disparaît pas après avoir effacé le modèle de menu.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
