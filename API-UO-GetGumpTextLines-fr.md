# UO.GetGumpTextLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des commutateurs Gump du serveur.

## Syntaxe exacte

```text
UO.GetGumpTextLines(GumpIndex:Any) -> Array
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.

## Retour

Array<String> - textes non vides des étiquettes, HTML, champs de saisie et étiquettes des boutons radio. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Texte uniquement ; ButtonID, les dimensions et la structure ne sont pas incluses. N'imprime rien de plus.
- GetGumpTextLines n'ouvre pas de fenêtre de texte.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des commutateurs Gump du serveur. A ce stade, les `GetGumpTextLines` sont appelés. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. Texte uniquement ; ButtonID, les dimensions et la structure ne sont pas incluses. N'imprime rien de plus. GetGumpTextLines n'ouvre pas de fenêtre de texte.

```csharp
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. StringArray

La méthode `StringArray` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `StringArray`.

#### 3. StringArray

La méthode `StringArray` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `StringArray`.

#### 4. GetGumpTextLines

La méthode `GetGumpTextLines` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpTextLines`.

Résultat de la commande externe : Array<String> - textes non vides des étiquettes, HTML, champs de saisie et étiquettes de commutateur. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.


## Exemples

### Lire la première ligne

```vb
# Lire la première ligne
#
# Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des
# commutateurs Gump du serveur.
#
# Array<String> - textes non vides des étiquettes, HTML, champs de saisie et étiquettes des
# boutons radio. [] - index invalide ou aucun élément correspondant. L'index de ligne commence
# par 0 ; ce n'est pas un contrôle ID.

SUB Main()
    # 0 — index de fenêtre. GetArrayLength vérifie la présence de la chaîne avant d'appeler
    # lines[0].

    # 0 — index de fenêtre. GetArrayLength vérifie la présence de la chaîne avant d'appeler lines[0].
    VAR lines = UO.GetGumpTextLines(0)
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
# Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des
# commutateurs Gump du serveur.
#
# Array<String> - textes non vides des étiquettes, HTML, champs de saisie et étiquettes des
# boutons radio. [] - index invalide ou aucun élément correspondant. L'index de ligne commence
# par 0 ; ce n'est pas un contrôle ID.

SUB Main()
    # SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans
    # l'exemple génère toujours des chaînes.
    # i — index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description
    # correspondante.

    # SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple génère toujours des chaînes.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpTextLines(0)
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
# Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des
# commutateurs Gump du serveur.
#
# Array<String> - textes non vides des étiquettes, HTML, champs de saisie et étiquettes des
# boutons radio. [] - index invalide ou aucun élément correspondant. L'index de ligne commence
# par 0 ; ce n'est pas un contrôle ID.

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

[ru](API-UO-GetGumpTextLines) · [en](API-UO-GetGumpTextLines-en) · [uk](API-UO-GetGumpTextLines-uk) · [de](API-UO-GetGumpTextLines-de) · [fr](API-UO-GetGumpTextLines-fr) · [it](API-UO-GetGumpTextLines-it) · [es](API-UO-GetGumpTextLines-es) · [zh-tw](API-UO-GetGumpTextLines-zh-tw) · [ja](API-UO-GetGumpTextLines-ja) · [ko](API-UO-GetGumpTextLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
