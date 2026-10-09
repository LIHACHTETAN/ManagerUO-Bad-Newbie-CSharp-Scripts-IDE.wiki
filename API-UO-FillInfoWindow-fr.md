# UO.FillInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute une ligne à une fenêtre de texte et l'affiche.

## Syntaxe exacte

```text
UO.FillInfoWindow(S:Any) -> Unit
```

## Paramètres

- `S` — Texte de chaîne ; la valeur est convertie en String.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Les lignes précédemment accumulées sont conservées jusqu'à la limite de MaxTextWindowLines.
- TextPrint ajoute une ligne et affiche YokoTextWindowGump lui-même ; TextOpen sécurise l'état ouvert. Lorsque le tampon déborde, les lignes les plus anciennes sont supprimées. Il s'agit d'une fenêtre de texte distincte, pas du serveur gump ni du UO.GetInfo.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ajoute une ligne à une fenêtre de texte et l'affiche. A ce stade, `TextPrint`, `TextOpen` sont appelés. Les lignes précédemment accumulées sont conservées jusqu'à la limite de MaxTextWindowLines. TextPrint ajoute une ligne et affiche YokoTextWindowGump lui-même ; TextOpen sécurise l'état ouvert. Lorsque le tampon déborde, les lignes les plus anciennes sont supprimées. Il s'agit d'une fenêtre de texte distincte, pas du serveur gump ni du UO.GetInfo.

```csharp
case "fillinfowindow":
                    bridge.TextPrint(Text(0));
                    bridge.TextOpen();
                    return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. TextPrint

La méthode `TextPrint` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TextPrint`.

#### 3. TextOpen

La méthode `TextOpen` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TextOpen`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Afficher la ligne

```vb
# Afficher la ligne
#
# Ajoute une ligne à une fenêtre de texte et l'affiche.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le texte est envoyé à la fenêtre de texte du client.

    # Le texte est envoyé à la fenêtre de texte du client.
    UO.FillInfoWindow('Status ready')
END SUB
```

**Explication des paramètres et du déroulement:**

- Le texte est envoyé à la fenêtre de texte du client.

### Texte de la variable

```vb
# Texte de la variable
#
# Ajoute une ligne à une fenêtre de texte et l'affiche.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La ligne est formée à partir du courant local HP.

    # La ligne est formée à partir du courant local HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillInfoWindow(status)
END SUB
```

**Explication des paramètres et du déroulement:**

- La ligne est formée à partir du courant local HP.

### Deux lignes consécutives

```vb
# Deux lignes consécutives
#
# Ajoute une ligne à une fenêtre de texte et l'affiche.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La deuxième commande ajoute second après first.

    # La deuxième commande ajoute second après first.
    UO.FillInfoWindow('first')
    UO.FillInfoWindow('second')
END SUB
```

**Explication des paramètres et du déroulement:**

- La deuxième commande ajoute second après first.

---

[ru](API-UO-FillInfoWindow) · [en](API-UO-FillInfoWindow-en) · [uk](API-UO-FillInfoWindow-uk) · [de](API-UO-FillInfoWindow-de) · [fr](API-UO-FillInfoWindow-fr) · [it](API-UO-FillInfoWindow-it) · [es](API-UO-FillInfoWindow-es) · [zh-tw](API-UO-FillInfoWindow-zh-tw) · [ja](API-UO-FillInfoWindow-ja) · [ko](API-UO-FillInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
