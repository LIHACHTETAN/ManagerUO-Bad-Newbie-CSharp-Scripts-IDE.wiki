# UO.GetGumpFullLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur imbriqués.

## Syntaxe exacte

```text
UO.GetGumpFullLines(GumpIndex:Any) -> Array
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.

## Retour

Array<String> - descriptions de tous les éléments vivants, y compris ceux imbriqués. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Descriptions de l'arborescence de contrôle actuelle : type, page, ID, X/Y, tailles et champs pris en charge. Il ne s'agit pas d'un package de balisage de serveur brut.
- Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie qu'un tableau.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur imbriqués. A ce stade, les `GetGumpFullLines` sont appelés. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. Descriptions de l'arborescence de contrôle actuelle : type, page, ID, X/Y, tailles et champs pris en charge. Il ne s'agit pas d'un package de balisage de serveur brut. Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie qu'un tableau.

```csharp
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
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

#### 3. GetGumpFullLines

La méthode `GetGumpFullLines` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpFullLines`.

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

Résultat de la commande externe : Array<String> - descriptions de tous les éléments vivants, y compris ceux imbriqués. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.


## Exemples

### Lire la première ligne

```vb
# Lire la première ligne
#
# Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur
# imbriqués.
#
# Array<String> - descriptions de tous les éléments vivants, y compris ceux imbriqués. [] -
# index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas
# un contrôle ID.

SUB Main()
    # 0 — index de fenêtre. GetArrayLength vérifie la présence de la chaîne avant d'appeler
    # lines[0].

    # 0 — index de fenêtre. GetArrayLength vérifie la présence de la chaîne avant d'appeler lines[0].
    VAR lines = UO.GetGumpFullLines(0)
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
# Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur
# imbriqués.
#
# Array<String> - descriptions de tous les éléments vivants, y compris ceux imbriqués. [] -
# index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas
# un contrôle ID.

SUB Main()
    # SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans
    # l'exemple génère toujours des chaînes.
    # i — index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description
    # correspondante.

    # SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple génère toujours des chaînes.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpFullLines(0)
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
# Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur
# imbriqués.
#
# Array<String> - descriptions de tous les éléments vivants, y compris ceux imbriqués. [] -
# index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas
# un contrôle ID.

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

[ru](API-UO-GetGumpFullLines) · [en](API-UO-GetGumpFullLines-en) · [uk](API-UO-GetGumpFullLines-uk) · [de](API-UO-GetGumpFullLines-de) · [fr](API-UO-GetGumpFullLines-fr) · [it](API-UO-GetGumpFullLines-it) · [es](API-UO-GetGumpFullLines-es) · [zh-tw](API-UO-GetGumpFullLines-zh-tw) · [ja](API-UO-GetGumpFullLines-ja) · [ko](API-UO-GetGumpFullLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
