# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre fonctionne sur ce client et n'envoie pas de requête au serveur.

## Syntaxe exacte

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## Paramètres

- `UserName` — le nom de l'expéditeur du journal. Une valeur vide ou contenant des espaces est ignorée ; les espaces de bord sont supprimés.

## Retour

`Unit`. La commande ne renvoie pas d'ajout réussi.

## Comportement

- La comparaison du nom de l'expéditeur n'est pas sensible à la casse. Les messages provenant d'un nom correspondant sont masqués par un filtre de journal local ; Cela ne bloque pas un joueur sur le serveur. `UO.ClearChatUserIgnore()` efface toute la liste locale de noms. La suppression du filtre ne restaure pas les enregistrements qui ont déjà été exclus de l'affichage.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre fonctionne sur ce client et n'envoie pas de requête au serveur. A ce stade, les `AddChatUserIgnore` sont appelés. La comparaison du nom de l'expéditeur n'est pas sensible à la casse. Les messages provenant d'un nom correspondant sont masqués par un filtre de journal local ; Cela ne bloque pas un joueur sur le serveur. `UO.ClearChatUserIgnore()` efface toute la liste locale des noms. La suppression du filtre ne restaure pas les enregistrements qui ont déjà été exclus de l'affichage.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

La méthode `AddChatUserIgnore` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

La méthode `AddYokoIgnoredUser` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; fonction `AddYokoIgnoredUser`.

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

Résultat de la commande externe : `Unit`. La commande ne renvoie pas d'ajout réussi.


## Exemples

### Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel.

```vb
# Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel.
#
# Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre
# fonctionne sur ce client et n'envoie pas de requête au serveur.
#
# `Unit`. La commande ne renvoie pas d'ajout réussi.

SUB Main()
    # Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel.

    # Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**Explication des paramètres et du déroulement:**

- Masquez les nouvelles entrées de journal sous ce nom dans le locataire actuel.

### Passez le nom via une variable chaîne.

```vb
# Passez le nom via une variable chaîne.
#
# Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre
# fonctionne sur ce client et n'envoie pas de requête au serveur.
#
# `Unit`. La commande ne renvoie pas d'ajout réussi.

SUB Main()
    # Passez le nom via une variable chaîne.

    # Passez le nom via une variable chaîne.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**Explication des paramètres et du déroulement:**

- Passez le nom via une variable chaîne.

### Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur.

```vb
# Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur.
#
# Ajoute le nom de l'expéditeur à la liste de filtrage des messages du journal local. Le filtre
# fonctionne sur ce client et n'envoie pas de requête au serveur.
#
# `Unit`. La commande ne renvoie pas d'ajout réussi.

SUB Main()
    # Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur.

    # Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**Explication des paramètres et du déroulement:**

- Ajoutez deux noms au filtre local ; l'appel ne les bloque pas sur le serveur.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
