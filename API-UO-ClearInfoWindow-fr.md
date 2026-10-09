# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface les lignes de la fenêtre de texte du client.

## Syntaxe exacte

```text
UO.ClearInfoWindow() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- TextClear efface le tampon ; si la fenêtre était ouverte, la met à jour avec un contenu vide. La fenêtre ne se ferme pas nécessairement.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Efface les lignes de la fenêtre de texte du client. A ce stade, les `TextClear` sont appelés. TextClear efface le tampon ; si la fenêtre était ouverte, la met à jour avec un contenu vide. La fenêtre ne se ferme pas nécessairement.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. TextClear

La méthode `TextClear` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TextClear`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### État clair

```vb
# État clair
#
# Efface les lignes de la fenêtre de texte du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Efface les lignes de la fenêtre de texte du client.

    # Efface les lignes de la fenêtre de texte du client.
    UO.ClearInfoWindow()
END SUB
```

**Explication des paramètres et du déroulement:**

- Efface les lignes de la fenêtre de texte du client.

### Effacer après la configuration

```vb
# Effacer après la configuration
#
# Efface les lignes de la fenêtre de texte du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacez une ligne de fenêtre de texte précédemment ajoutée.

    # Effacez une ligne de fenêtre de texte précédemment ajoutée.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacez une ligne de fenêtre de texte précédemment ajoutée.

### Re-nettoyage

```vb
# Re-nettoyage
#
# Efface les lignes de la fenêtre de texte du client.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

    # Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**Explication des paramètres et du déroulement:**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
