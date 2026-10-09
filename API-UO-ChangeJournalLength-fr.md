# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie la limite de l'historique des journaux client conservée.

## Syntaxe exacte

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## Paramètres

- `newLength` — Nombre d'enregistrements à convertir en Integer. Limites Runtime du bas à 1 ; Limites JournalManager au-dessus de Constants.MAX_JOURNAL_HISTORY_COUNT.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Enregistre state.JournalLength, puis appelle SetJournalLength. JournalManager réduit l'historique existant en supprimant les entrées les plus anciennes jusqu'à la nouvelle limite. Les entrées filtrées et l'affichage du journal sont des mécanismes distincts.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Modifie la limite de l'historique des journaux client conservée. A ce stade, les `SetJournalLength` sont appelés. L'état de `JournalLength` est lu ou modifié. Enregistre state.JournalLength, puis appelle SetJournalLength. JournalManager réduit l'historique existant en supprimant les entrées les plus anciennes jusqu'à la nouvelle limite. Les entrées filtrées et l'affichage du journal sont des mécanismes distincts.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

La méthode `SetJournalLength` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `SetJournalLength` sont appelés.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetJournalLength`.

#### 3. SetYokoHistoryLimit

La méthode `SetYokoHistoryLimit` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; fonction `SetYokoHistoryLimit`.

#### 4. SetJournalLength

La méthode `SetJournalLength` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `SetJournalLength`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Historique sur les enregistrements 100

```vb
# Historique sur les enregistrements 100
#
# Modifie la limite de l'historique des journaux client conservée.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La nouvelle limite limite le nombre d'enregistrements enregistrés.

    # La nouvelle limite limite le nombre d'enregistrements enregistrés.
    UO.ChangeJournalLength(100)
END SUB
```

**Explication des paramètres et du déroulement:**

- La nouvelle limite limite le nombre d'enregistrements enregistrés.

### Histoire minimale

```vb
# Histoire minimale
#
# Modifie la limite de l'historique des journaux client conservée.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Lorsque la limite est réduite, les anciennes entrées sont supprimées.

    # Lorsque la limite est réduite, les anciennes entrées sont supprimées.
    UO.ChangeJournalLength(1)
END SUB
```

**Explication des paramètres et du déroulement:**

- Lorsque la limite est réduite, les anciennes entrées sont supprimées.

### Entrée zéro

```vb
# Entrée zéro
#
# Modifie la limite de l'historique des journaux client conservée.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le zéro est normalisé à 1 plutôt que d'effacer le journal.

    # Le zéro est normalisé à 1 plutôt que d'effacer le journal.
    UO.ChangeJournalLength(0)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le zéro est normalisé à 1 plutôt que d'effacer le journal.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
