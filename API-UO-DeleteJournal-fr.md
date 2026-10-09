# UO.DeleteJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime les lignes du journal local partagé.

## Syntaxe exacte

```text
UO.DeleteJournal() -> Unit
UO.DeleteJournal(text:Any) -> Unit
```

## Paramètres

- `text` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide. Facultatif uniquement pour DeleteJournal : lors du transfert, les chaînes correspondantes sont supprimées sans tenir compte de la casse ; sans argument, la totalité du tampon est supprimée.

## Retour

Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur d'accès et la sélection de script actuelle sont réinitialisés.

## Comportement

- Le buffer partagé est disponible pour tous les scripts : les lignes supprimées ne sont plus présentes. Les instantanés précédemment enregistrés par d'autres scripts peuvent rester, mais leur index deviendra -1.
- Sans filtre de texte, l'intégralité du tampon Classic UO est effacée, y compris System. Le fichier journal local et les messages du serveur ne sont pas supprimés.
- Répertoire principal : 

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. DeleteJournal

Supprime les lignes du journal local partagé. A ce stade, les `DeleteJournal` sont appelés. Le buffer partagé est disponible pour tous les scripts : les lignes supprimées ne sont plus présentes. Les instantanés précédemment enregistrés par d'autres scripts peuvent rester, mais leur index deviendra -1. Sans filtre de texte, l'intégralité du tampon Classic UO est effacée, y compris System. Le fichier journal local et les messages du serveur ne sont pas supprimés. Répertoire principal : 

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `DeleteJournal`.

#### 2. DeleteJournal

La méthode `DeleteJournal` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `DeleteJournal`.

#### 3. DeleteJournal

La méthode `DeleteJournal` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `DeleteJournal` sont appelés.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `DeleteJournal`.

#### 4. DeleteJournal

La méthode `DeleteJournal` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `DeleteJournal`.

#### 5. DeleteJournal

La méthode `DeleteJournal` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `DeleteJournal`.

Résultat de la commande externe : Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur d'accès et la sélection de script actuelle sont réinitialisés.


## Exemples

### Effacer la zone de journal sélectionnée

```vb
# Effacer la zone de journal sélectionnée
#
# Supprime les lignes du journal local partagé.
#
# Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur
# d'accès et la sélection de script actuelle sont réinitialisés.

SUB Main()
    # Il n'y a pas d'arguments. Toutes les lignes du buffer partagé sont supprimées.
    # Le dernier compteur de recherche devient 0 ; Print peut ajouter une nouvelle ligne après
    # l'effacement.

    # Il n'y a pas d'arguments. Toutes les lignes du buffer partagé sont supprimées.
    UO.DeleteJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments. Toutes les lignes du buffer partagé sont supprimées.
- Le dernier compteur de recherche devient 0 ; Print peut ajouter une nouvelle ligne après l'effacement.

### Effacer avant d'attendre

```vb
# Effacer avant d'attendre
#
# Supprime les lignes du journal local partagé.
#
# Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur
# d'accès et la sélection de script actuelle sont réinitialisés.

SUB Main()
    # La suppression a lieu avant que l'horodatage ne soit enregistré. 1000 - attente limitée en
    # millisecondes.
    # Un horodatage suffit généralement pour exclure les anciens messages ; Le nettoyage affecte
    # également d'autres scripts.

    # La suppression a lieu avant que l'horodatage ne soit enregistré. 1000 - attente limitée en millisecondes.
    UO.DeleteJournal()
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
# Supprime les lignes du journal local partagé.
#
# Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur
# d'accès et la sélection de script actuelle sont réinitialisés.

SUB Main()
    # Après avoir effacé le script actuel index=-1, même si seule une partie du tampon a été
    # supprimée.
    # La variable text stocke la copie précédemment lue et GetFoundedText est déjà effacée.

    # Après avoir effacé le script actuel index=-1, même si seule une partie du tampon a été supprimée.
    VAR text = UO.Journal(0)
    UO.DeleteJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**Explication des paramètres et du déroulement:**

- Après avoir effacé le script actuel index=-1, même si seule une partie du tampon a été supprimée.
- La variable text stocke la copie précédemment lue et GetFoundedText est déjà effacée.

### Supprimer uniquement le texte correspondant

```vb
# Supprimer uniquement le texte correspondant
#
# Supprime les lignes du journal local partagé.
#
# Unit - aucune valeur de retour. Ne renvoie pas le nombre de lignes supprimées. Le compteur
# d'accès et la sélection de script actuelle sont réinitialisés.

SUB Main()
    # text contient deux sous-chaînes. Les lignes de l'un d'entre eux sont supprimées sans tenir
    # compte de la casse ; les messages restants restent.
    # found=0 s'il n'y a pas de nouveaux messages appropriés après la suppression. Le modèle vide
    # dans cette implémentation correspond à toutes les chaînes.

    # text contient deux sous-chaînes. Les lignes de l'un d'entre eux sont supprimées sans tenir compte de la casse ; les messages restants restent.
    UO.DeleteJournal('notice|warning')
    VAR found = UO.InJournal('notice|warning', -1)
    UO.Print(STR(found))
END SUB
```

**Explication des paramètres et du déroulement:**

- text contient deux sous-chaînes. Les lignes de l'un d'entre eux sont supprimées sans tenir compte de la casse ; les messages restants restent.
- found=0 s'il n'y a pas de nouveaux messages appropriés après la suppression. Le modèle vide dans cette implémentation correspond à toutes les chaînes.

---

[ru](API-UO-DeleteJournal) · [en](API-UO-DeleteJournal-en) · [uk](API-UO-DeleteJournal-uk) · [de](API-UO-DeleteJournal-de) · [fr](API-UO-DeleteJournal-fr) · [it](API-UO-DeleteJournal-it) · [es](API-UO-DeleteJournal-es) · [zh-tw](API-UO-DeleteJournal-zh-tw) · [ja](API-UO-DeleteJournal-ja) · [ko](API-UO-DeleteJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
