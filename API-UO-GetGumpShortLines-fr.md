# UO.GetGumpShortLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.

## Syntaxe exacte

```text
UO.GetGumpShortLines(GumpIndex:Any) -> Array
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.

## Retour

Array<String> - descriptions des éléments de texte et des boutons. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- La liste restreinte exclut les décorations sans texte et sans type Button ; comprend des boutons radio.
- Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie qu'un tableau.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie les descriptions des éléments de texte et des boutons du serveur Gump. A ce stade, les `GetGumpShortLines` sont appelés. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. La liste restreinte exclut les décorations sans texte et sans type Button ; comprend des boutons radio. Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie qu'un tableau.

```csharp
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

La méthode `GumpLinesResult` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `TextPrint`, `TextOpen` sont appelés. L'état de `SilentMode` est lu ou modifié.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GumpLinesResult`.

#### 3. GetGumpShortLines

La méthode `GetGumpShortLines` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetGumpShortLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(control => !string.IsNullOrWhiteSpace(GetControlText(control)) || IsButtonControl(control))
                .Select(DescribeControl).ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpShortLines`.

#### 4. TextPrint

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

#### 5. TextOpen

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

Résultat de la commande externe : Array<String> - descriptions des éléments de texte et des boutons. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.


## Exemples

### Lire la première ligne

```vb
# Lire la première ligne
#
# Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.
#
# Array<String> - descriptions des éléments de texte et des boutons. [] - index invalide ou
# aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

SUB Main()
    # 0 — index de fenêtre. GetArrayLength vérifie la présence de la chaîne avant d'appeler
    # lines[0].

    # 0 — index de fenêtre. GetArrayLength vérifie la présence de la chaîne avant d'appeler lines[0].
    VAR lines = UO.GetGumpShortLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 — index de fenêtre. GetArrayLength vérifie la présence de la chaîne avant d'appeler lines[0].

### Parcourir toutes les lignes sans fenêtre automatique

```vb
# Parcourir toutes les lignes sans fenêtre automatique
#
# Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.
#
# Array<String> - descriptions des éléments de texte et des boutons. [] - index invalide ou
# aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

SUB Main()
    # SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans
    # l'exemple génère toujours des chaînes.
    # i — index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description
    # correspondante.

    # SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple génère toujours des chaînes.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpShortLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple génère toujours des chaînes.
- i — index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description correspondante.

### Lire les mêmes données en un seul instantané

```vb
# Lire les mêmes données en un seul instantané
#
# Renvoie les descriptions des éléments de texte et des boutons du serveur Gump.
#
# Array<String> - descriptions des éléments de texte et des boutons. [] - index invalide ou
# aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

SUB Main()
    # GetGumpInfo renvoie le ID correspondant et trois tableaux. Le champ [4] contient des
    # descriptions complètes ; [2] - textes, [3] - boutons.

    # GetGumpInfo renvoie le ID correspondant et trois tableaux. Le champ [4] contient des descriptions complètes ; [2] - textes, [3] - boutons.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetGumpInfo renvoie le ID correspondant et trois tableaux. Le champ [4] contient des descriptions complètes ; [2] - textes, [3] - boutons.

---

[ru](API-UO-GetGumpShortLines) · [en](API-UO-GetGumpShortLines-en) · [uk](API-UO-GetGumpShortLines-uk) · [de](API-UO-GetGumpShortLines-de) · [fr](API-UO-GetGumpShortLines-fr) · [it](API-UO-GetGumpShortLines-it) · [es](API-UO-GetGumpShortLines-es) · [zh-tw](API-UO-GetGumpShortLines-zh-tw) · [ja](API-UO-GetGumpShortLines-ja) · [ko](API-UO-GetGumpShortLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
