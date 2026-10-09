# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime tous les filtres de texte JournalManager.

## Syntaxe exacte

```text
UO.ClearJournalIgnore() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- La suppression des filtres ne supprime pas l'historique ni n'annule les filtres de nom AddChatUserIgnore.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime tous les filtres de texte JournalManager. A ce stade, les `ClearJournalIgnore` sont appelés. La suppression des filtres ne supprime pas l'historique ni n'annule les filtres de nom AddChatUserIgnore.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

La méthode `ClearJournalIgnore` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

La méthode `ClearYokoIgnoredText` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; fonction `ClearYokoIgnoredText`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### État clair

```vb
# État clair
#
# Supprime tous les filtres de texte JournalManager.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Supprime tous les filtres de texte JournalManager.

    # Supprime tous les filtres de texte JournalManager.
    UO.ClearJournalIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprime tous les filtres de texte JournalManager.

### Effacer après la configuration

```vb
# Effacer après la configuration
#
# Supprime tous les filtres de texte JournalManager.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Autorisez le texte You see à s'afficher à nouveau.

    # Autorisez le texte You see à s'afficher à nouveau.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Autorisez le texte You see à s'afficher à nouveau.

### Re-nettoyage

```vb
# Re-nettoyage
#
# Supprime tous les filtres de texte JournalManager.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
