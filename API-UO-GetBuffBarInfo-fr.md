# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie un instantané buff icons du caractère actuel.

## Syntaxe exacte

```text
UO.GetBuffBarInfo() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Lignes Array au format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 pour Timer=uint.MaxValue ; sinon max(0,Timer-Time.Ticks). Aucun caractère/icône – tableau vide.

## Comportement

- Les données sont extraites de Player.BuffIcons.Values, sans requête au serveur. La valeur remainingMilliseconds fait référence au temporisateur client et peut être obsolète ; -1 indique une minuterie indéfinie, pas une erreur. Text peut contenir | caractères, il ne devrait donc pas contenir exactement quatre mots premiers.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie un instantané buff icons du caractère actuel. A ce stade, les `GetBuffBarInfo` sont appelés. Les données sont extraites de Player.BuffIcons.Values, sans requête au serveur. La valeur remainingMilliseconds fait référence au temporisateur client et peut être obsolète ; -1 indique une minuterie indéfinie, pas une erreur. Text peut contenir | caractères, il ne devrait donc pas contenir exactement quatre mots premiers.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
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

#### 4. GetBuffBarInfo

La méthode `GetBuffBarInfo` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetBuffBarInfo`.

Résultat de la commande externe : Lignes Array au format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 pour Timer=uint.MaxValue ; sinon max(0,Timer-Time.Ticks). Aucun caractère/icône – tableau vide.


## Exemples

### Afficher l'instantané buff bar

```vb
# Afficher l'instantané buff bar
#
# Renvoie un instantané buff icons du caractère actuel.
#
# Lignes Array au format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 pour
# Timer=uint.MaxValue ; sinon max(0,Timer-Time.Ticks). Aucun caractère/icône – tableau vide.

SUB Main()
    # Chaque ligne contient type, graphic, le reste du minuteur et du texte.

    # Chaque ligne contient type, graphic, le reste du minuteur et du texte.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- Chaque ligne contient type, graphic, le reste du minuteur et du texte.

### Nombre de buffs connus

```vb
# Nombre de buffs connus
#
# Renvoie un instantané buff icons du caractère actuel.
#
# Lignes Array au format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 pour
# Timer=uint.MaxValue ; sinon max(0,Timer-Time.Ticks). Aucun caractère/icône – tableau vide.

SUB Main()
    # La taille reflète les icônes client actuelles.

    # La taille reflète les icônes client actuelles.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**Explication des paramètres et du déroulement:**

- La taille reflète les icônes client actuelles.

### Nouveau cliché après une pause

```vb
# Nouveau cliché après une pause
#
# Renvoie un instantané buff icons du caractère actuel.
#
# Lignes Array au format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 pour
# Timer=uint.MaxValue ; sinon max(0,Timer-Time.Ticks). Aucun caractère/icône – tableau vide.

SUB Main()
    # Le nouvel appel relit l'ensemble en cours ; l'ancien tableau reste un instantané.

    # Le nouvel appel relit l'ensemble en cours ; l'ancien tableau reste un instantané.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nouvel appel relit l'ensemble en cours ; l'ancien tableau reste un instantané.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
