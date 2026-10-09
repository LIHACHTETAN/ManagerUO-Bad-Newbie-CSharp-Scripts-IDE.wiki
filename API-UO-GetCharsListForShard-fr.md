# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie les noms de caractères du shard actuel connu du client.

## Syntaxe exacte

```text
UO.GetCharsListForShard() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Lignes Array. Il n'y a aucun nom connu et le caractère actuel est un tableau vide.

## Comportement

- La session du gestionnaire lit SessionControl.Characters. standalone utilise d'abord LastCharacterManager pour account/server ; si la liste est vide, lisez LoginScene.Characters sans noms vides ; alors le Player.Name actuel est utilisé comme seul élément.
- Ce sont des noms localement connus ; la commande ne demande pas une liste complète au serveur et ne garantit pas la fraîcheur du cache.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie les noms de caractères du shard actuel connu du client. A ce stade, les `GetCharactersForCurrentShard` sont appelés. La session du gestionnaire lit SessionControl.Characters. standalone utilise d'abord LastCharacterManager pour account/server ; si la liste est vide, lisez LoginScene.Characters sans noms vides ; alors le Player.Name actuel est utilisé comme seul élément. Ce sont des noms localement connus ; la commande ne demande pas une liste complète au serveur et ne garantit pas la fraîcheur du cache.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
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

#### 4. GetCharactersForCurrentShard

La méthode `GetCharactersForCurrentShard` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `ResolveProfileServerName` sont appelés.

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetCharactersForCurrentShard`.

Résultat de la commande externe : lignes Array. Il n'y a aucun nom connu et le caractère actuel est un tableau vide.


## Exemples

### Imprimer les noms

```vb
# Imprimer les noms
#
# Renvoie les noms de caractères du shard actuel connu du client.
#
# Lignes Array. Il n'y a aucun nom connu et le caractère actuel est un tableau vide.

SUB Main()
    # La boucle fonctionne sur un véritable tableau de noms connus.

    # La boucle fonctionne sur un véritable tableau de noms connus.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- La boucle fonctionne sur un véritable tableau de noms connus.

### Premier nom connu

```vb
# Premier nom connu
#
# Renvoie les noms de caractères du shard actuel connu du client.
#
# Lignes Array. Il n'y a aucun nom connu et le caractère actuel est un tableau vide.

SUB Main()
    # L'index 0 est utilisé uniquement pour un tableau non vide.

    # L'index 0 est utilisé uniquement pour un tableau non vide.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'index 0 est utilisé uniquement pour un tableau non vide.

### Nombre de noms

```vb
# Nombre de noms
#
# Renvoie les noms de caractères du shard actuel connu du client.
#
# Lignes Array. Il n'y a aucun nom connu et le caractère actuel est un tableau vide.

SUB Main()
    # La taille de la liste n'indique pas le nombre d'emplacements de compte sur le serveur.

    # La taille de la liste n'indique pas le nombre d'emplacements de compte sur le serveur.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**Explication des paramètres et du déroulement:**

- La taille de la liste n'indique pas le nombre d'emplacements de compte sur le serveur.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
