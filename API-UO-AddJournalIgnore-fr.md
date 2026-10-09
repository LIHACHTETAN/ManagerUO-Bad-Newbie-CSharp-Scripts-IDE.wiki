# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.

## Syntaxe exacte

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## Paramètres

- `Str` — un fragment de texte non vide à rechercher dans le texte de l'entrée du journal.

## Retour

`Unit`. La commande ne renvoie pas le nombre de correspondances.

## Comportement

- Le texte est coupé sur les bords ; aucune ligne vide n'est ajoutée. Lors de la vérification d'un enregistrement, la recherche d'une sous-chaîne est effectuée sans tenir compte de la casse. L'entrée correspondante est masquée localement dans le journal client ; le serveur ne reçoit pas le filtre. `UO.ClearJournalIgnore()` efface tous les filtres de texte ajoutés. Les entrées déjà affichées ne sont pas restaurées une fois effacées.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO. A ce stade, les `AddJournalIgnore` sont appelés. Le texte est coupé sur les bords ; aucune ligne vide n'est ajoutée. Lors de la vérification d'un enregistrement, la recherche d'une sous-chaîne est effectuée sans tenir compte de la casse. L'entrée correspondante est masquée localement dans le journal client ; le serveur ne reçoit pas le filtre. `UO.ClearJournalIgnore()` efface tous les filtres de texte ajoutés. Les entrées déjà affichées ne sont pas restaurées une fois effacées.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

La méthode `AddJournalIgnore` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

La méthode `AddYokoIgnoredText` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; fonction `AddYokoIgnoredText`.

#### 4. ShouldDisplay

La méthode `ShouldDisplay` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; fonction `ShouldDisplay`.

Résultat de la commande externe : `Unit`. La commande ne renvoie pas le nombre de correspondances.


## Exemples

### Masquer les nouveaux messages contenant cette phrase.

```vb
# Masquer les nouveaux messages contenant cette phrase.
#
# Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.
#
# `Unit`. La commande ne renvoie pas le nombre de correspondances.

SUB Main()
    # Masquer les nouveaux messages contenant cette phrase.

    # Masquer les nouveaux messages contenant cette phrase.
    UO.AddJournalIgnore('You see')
END SUB
```

**Explication des paramètres et du déroulement:**

- Masquer les nouveaux messages contenant cette phrase.

### Le filtre recherche une sous-chaîne qui ne respecte pas la casse.

```vb
# Le filtre recherche une sous-chaîne qui ne respecte pas la casse.
#
# Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.
#
# `Unit`. La commande ne renvoie pas le nombre de correspondances.

SUB Main()
    # Le filtre recherche une sous-chaîne qui ne respecte pas la casse.

    # Le filtre recherche une sous-chaîne qui ne respecte pas la casse.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le filtre recherche une sous-chaîne qui ne respecte pas la casse.

### Plusieurs appels ajoutent des filtres de texte indépendants.

```vb
# Plusieurs appels ajoutent des filtres de texte indépendants.
#
# Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.
#
# `Unit`. La commande ne renvoie pas le nombre de correspondances.

SUB Main()
    # Plusieurs appels ajoutent des filtres de texte indépendants.

    # Plusieurs appels ajoutent des filtres de texte indépendants.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**Explication des paramètres et du déroulement:**

- Plusieurs appels ajoutent des filtres de texte indépendants.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
