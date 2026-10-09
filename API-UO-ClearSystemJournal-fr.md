# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime les lignes portant le nom d'auteur System.

## Syntaxe exacte

```text
UO.ClearSystemJournal() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur d'accès et la sélection de script actuelle sont réinitialisés.

## Comportement

- Le buffer partagé est disponible pour tous les scripts : les lignes supprimées ne sont plus présentes. Les instantanés précédemment enregistrés par d'autres scripts peuvent rester, mais leur index deviendra -1.
- System est reconnu par le nom de l'auteur, sans tenir compte de la casse ; il s'agit du filtre de journalisation général ClassicUO.
- Répertoire principal : 

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime les lignes portant le nom d'auteur System. A ce stade, les `DeleteSystemJournal` sont appelés. Le buffer partagé est disponible pour tous les scripts : les lignes supprimées ne sont plus présentes. Les instantanés précédemment enregistrés par d'autres scripts peuvent rester, mais leur index deviendra -1. System est reconnu par le nom de l'auteur, sans tenir compte de la casse ; Il s'agit du filtre de journalisation général ClassicUO. Répertoire principal : 

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

La méthode `SelectJournalEntry` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SelectJournalEntry`.

#### 3. DeleteSystemJournal

La méthode `DeleteSystemJournal` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `DeleteSystemJournal`.

Résultat de la commande externe : Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur d'accès et la sélection de script actuelle sont réinitialisés.


## Exemples

### Effacer la zone de journal sélectionnée

```vb
# Effacer la zone de journal sélectionnée
#
# Supprime les lignes portant le nom d'auteur System.
#
# Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur
# d'accès et la sélection de script actuelle sont réinitialisés.

SUB Main()
    # Il n'y a pas d'arguments. Seules les lignes System sont supprimées.
    # Le dernier compteur de recherche devient 0 ; Print peut ajouter une nouvelle ligne après
    # l'effacement.

    # Il n'y a pas d'arguments. Seules les lignes System sont supprimées.
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments. Seules les lignes System sont supprimées.
- Le dernier compteur de recherche devient 0 ; Print peut ajouter une nouvelle ligne après l'effacement.

### Effacer avant d'attendre

```vb
# Effacer avant d'attendre
#
# Supprime les lignes portant le nom d'auteur System.
#
# Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur
# d'accès et la sélection de script actuelle sont réinitialisés.

SUB Main()
    # La suppression a lieu avant que l'horodatage ne soit enregistré. 1000 - attente limitée en
    # millisecondes.
    # Un horodatage suffit généralement pour exclure les anciens messages ; Le nettoyage affecte
    # également d'autres scripts.

    # La suppression a lieu avant que l'horodatage ne soit enregistré. 1000 - attente limitée en millisecondes.
    UO.ClearSystemJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**Explication des paramètres et du déroulement:**

- La suppression a lieu avant que l'horodatage ne soit enregistré. 1000 - attente limitée en millisecondes.
- Un horodatage suffit généralement pour exclure les anciens messages ; Le nettoyage affecte également d'autres scripts.

### Cocher Réinitialiser l'entrée sélectionnée

```vb
# Cocher Réinitialiser l'entrée sélectionnée
#
# Supprime les lignes portant le nom d'auteur System.
#
# Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur
# d'accès et la sélection de script actuelle sont réinitialisés.

SUB Main()
    # Après avoir effacé le script actuel index=-1, même si seule une partie du tampon a été
    # supprimée.
    # La variable text stocke la copie précédemment lue et GetFoundedText est déjà effacée.

    # Après avoir effacé le script actuel index=-1, même si seule une partie du tampon a été supprimée.
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Explication des paramètres et du déroulement:**

- Après avoir effacé le script actuel index=-1, même si seule une partie du tampon a été supprimée.
- La variable text stocke la copie précédemment lue et GetFoundedText est déjà effacée.

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
