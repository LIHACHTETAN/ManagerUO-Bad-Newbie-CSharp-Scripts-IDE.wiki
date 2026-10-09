# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager.

## Syntaxe exacte

```text
UO.ClearChatUserIgnore() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- La suppression des filtres ne supprime pas les entrées de l'historique ni n'annule les filtres de texte AddJournalIgnore.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager. A ce stade, les `ClearChatUserIgnore` sont appelés. La suppression des filtres ne supprime pas les entrées de l'historique ni n'annule les filtres de texte AddJournalIgnore.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

La méthode `ClearChatUserIgnore` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

La méthode `ClearYokoIgnoredUsers` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; fonction `ClearYokoIgnoredUsers`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### État clair

```vb
# État clair
#
# Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager.

    # Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager.
    UO.ClearChatUserIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager.

### Effacer après la configuration

```vb
# Effacer après la configuration
#
# Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Autoriser l'affichage à nouveau des messages au nom de Vendor.

    # Autoriser l'affichage à nouveau des messages au nom de Vendor.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Autoriser l'affichage à nouveau des messages au nom de Vendor.

### Re-nettoyage

```vb
# Re-nettoyage
#
# Supprime tous les filtres de nom d’expéditeur insensibles à la casse JournalManager.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
