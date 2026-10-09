# UO.GetMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les éléments de l'ancien menu du serveur déjà ouvert.

## Syntaxe exacte

```text
UO.GetMenuItems(Caption:Any) -> Any
```

## Paramètres

- `Caption` — Sous-chaîne de l'ancien titre du menu du serveur ; recherchez OrdinalIgnoreCase. Une ligne vide correspond à n'importe quel en-tête.

## Retour

Lignes Array. Lignes de nom/description de l'article GetYokoItems. L'absence d'un menu approprié entraîne un tableau vide.

## Comportement

- Le dernier menu non-Disposed avec une sous-chaîne de titre correspondante est sélectionné. La commande n'ouvre pas le menu, ne met pas hook et ne sélectionne pas l'élément. Ce n'est pas un menu contextuel ni un serveur gump classique.
- L'ordre correspond aux points du modèle. La liste est un instantané ; les modifications de menu ultérieures ne mettent pas à jour la matrice enregistrée.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit les éléments de l'ancien menu du serveur déjà ouvert. A ce stade, les `GetMenuItems` sont appelés. Le dernier menu non-Disposed avec une sous-chaîne de titre correspondante est sélectionné. La commande n'ouvre pas le menu, ne met pas hook et ne sélectionne pas l'élément. Ce n'est pas un menu contextuel ni un serveur gump classique. L'ordre correspond aux points du modèle. La liste est un instantané ; les modifications de menu ultérieures ne mettent pas à jour la matrice enregistrée.

```csharp
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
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

#### 4. GetMenuItems

La méthode `GetMenuItems` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMenuItems`.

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

Résultat de la commande externe : lignes Array. Lignes de nom/description de l'article GetYokoItems. L'absence d'un menu approprié entraîne un tableau vide.


## Exemples

### Afficher tous les éléments

```vb
# Afficher tous les éléments
#
# Lit les éléments de l'ancien menu du serveur déjà ouvert.
#
# Lignes Array. Lignes de nom/description de l'article GetYokoItems. L'absence d'un menu
# approprié entraîne un tableau vide.

SUB Main()
    # Un tableau vide est protégé contre les boucles.

    # Un tableau vide est protégé contre les boucles.
    VAR items = UO.GetMenuItems('')
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- Un tableau vide est protégé contre les boucles.

### Premier point

```vb
# Premier point
#
# Lit les éléments de l'ancien menu du serveur déjà ouvert.
#
# Lignes Array. Lignes de nom/description de l'article GetYokoItems. L'absence d'un menu
# approprié entraîne un tableau vide.

SUB Main()
    # L'index 0 est lu uniquement après vérification de la taille.

    # L'index 0 est lu uniquement après vérification de la taille.
    VAR items = UO.GetMenuItems('')
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'index 0 est lu uniquement après vérification de la taille.

### Enregistrer l'instantané avant de fermer

```vb
# Enregistrer l'instantané avant de fermer
#
# Lit les éléments de l'ancien menu du serveur déjà ouvert.
#
# Lignes Array. Lignes de nom/description de l'article GetYokoItems. L'absence d'un menu
# approprié entraîne un tableau vide.

SUB Main()
    # La baie reste disponible après l'annulation du menu du serveur.

    # La baie reste disponible après l'annulation du menu du serveur.
    VAR items = UO.GetMenuItems('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- La baie reste disponible après l'annulation du menu du serveur.

---

[ru](API-UO-GetMenuItems) · [en](API-UO-GetMenuItems-en) · [uk](API-UO-GetMenuItems-uk) · [de](API-UO-GetMenuItems-de) · [fr](API-UO-GetMenuItems-fr) · [it](API-UO-GetMenuItems-it) · [es](API-UO-GetMenuItems-es) · [zh-tw](API-UO-GetMenuItems-zh-tw) · [ja](API-UO-GetMenuItems-ja) · [ko](API-UO-GetMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
