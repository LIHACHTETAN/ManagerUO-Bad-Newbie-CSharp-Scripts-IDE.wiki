# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit un instantané cohérent d’un gump serveur et de ses éléments.

## Syntaxe exacte

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## Paramètres

- `GumpIndex` — Integer obligatoire : index à partir de 0 jusqu’à GetGumpsCount()-1, et non serial ou GumpID. Un index négatif ou hors liste est invalide. Ouvrir, fermer ou réordonner les fenêtres peut modifier l’index.

## Retour

Array de cinq champs : [0] Integer serial ; [1] Integer GumpID ; [2] Array<String> des textes non vides ; [3] Array<String> des descriptions de boutons ordinaires ; [4] Array<String> de tous les éléments actifs, y compris imbriqués. Un gump invalide, fermé ou ignoré renvoie []. Les ID avec bit de poids fort sont des Integer négatifs ; Hex affiche leurs bits.

## Comportement

- L’ensemble est copié en une requête sur le thread du jeu. Les modifications et fermetures ultérieures ne changent pas les tableaux enregistrés. Seuls les gumps serveur actifs figurent dans la liste ; les fenêtres locales de sac, carte et réglages sont exclues.
- Ce tableau BASIC n’est ni l’enregistrement Pascal TGumpInfo ni le paquet de mise en page original. Les descriptions donnent type, page, ID, X/Y et dimensions ; les boutons ajoutent ButtonID, action, toPage et graphismes ; les sélecteurs ajoutent checked et inactive/active. Le texte peut contenir espaces et =. Les boutons radio sont dans [4], pas [3].
- AddGumpIgnoreByID/BySerial masquent ce résultat pour le script actuel ; ClearGumpsIgnore retire le filtre. GetGumpsCount reste inchangé. Un gump existant peut avoir des tableaux de texte vides. Utiliser GetArrayLength, et non Len, pour leur longueur.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie un instantané cohérent des identifiants et des éléments d'un seul serveur Gump. A ce stade, `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines` sont appelés. L'état de `IgnoredGumpIds`, `IgnoredGumpSerials` est lu ou modifié. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. L'intégralité de l'instantané est copiée dans une seule demande de fil de jeu. Changer/fermer la fenêtre après le retour ne modifie pas le tableau enregistré. Il s'agit du format de projet BASIC API, et non de Pascal TGumpInfo : les champs nommés Pascal ne sont pas pris en charge. Les éléments sont représentés par des chaînes décrivant les contrôles actuels, et non par le package de balisage d'origine. La description du contrôle indique le type, la page, les ID, X/Y, les dimensions. Les boutons contiennent en outre ButtonID, action, toPage et graphic ; commutateurs - ID, checked, inactive/active. Les textes peuvent contenir des espaces et =; La chaîne ne peut pas être analysée de manière inconditionnelle par des espaces. AddGumpIgnoreByID/AddGumpIgnoreBySerial masque uniquement le résultat de cette lecture dans le script actuel ; Le ClearGumpsIgnore supprime ces filtres. GetGumpsCount ne diminue pas.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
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

#### 4. GetGumpId

La méthode `GetGumpId` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpId`.

#### 5. GetGumpSerial

La méthode `GetGumpSerial` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpSerial`.

#### 6. GetGumpTextLines

La méthode `GetGumpTextLines` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

La méthode `GetGumpButtonsDescription` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

La méthode `GetGumpFullLines` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpFullLines`.

Résultat de la commande externe : Array - exactement cinq éléments : [0] Integer serial ; [1] Integer GumpID ; [2] Array<String> textes non vides ; [3] Array<String> descriptions des boutons normaux ; [4] Array<String> descriptions de tous les éléments vivants, y compris ceux imbriqués. Un Gump invalide/fermé ou ignoré par ce script produit un tableau vide []. ID avec le bit le plus significatif est représenté par Integer négatif. Un tableau de texte vide ne signifie pas en soi qu’il n’y a pas de fenêtre.


## Exemples

### Lire les deux ID

```vb
# Lire les deux ID
#
# Lit un instantané cohérent d’un gump serveur et de ses éléments.
#
# Array de cinq champs : [0] Integer serial ; [1] Integer GumpID ; [2] Array<String> des textes
# non vides ; [3] Array<String> des descriptions de boutons ordinaires ; [4] Array<String> de
# tous les éléments actifs, y compris imbriqués. Un gump invalide, fermé ou ignoré renvoie [].
# Les ID avec bit de poids fort sont des Integer négatifs ; Hex affiche leurs bits.

SUB Main()
    # 0 sélectionne le premier gump serveur. Vérifier GetArrayLength(info)=5 avant tout accès.
    # info[0] est le serial, info[1] le GumpID du même instantané.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 sélectionne le premier gump serveur. Vérifier GetArrayLength(info)=5 avant tout accès. info[0] est le serial, info[1] le GumpID du même instantané.

### Lister les véritables ButtonID

```vb
# Lister les véritables ButtonID
#
# Lit un instantané cohérent d’un gump serveur et de ses éléments.
#
# Array de cinq champs : [0] Integer serial ; [1] Integer GumpID ; [2] Array<String> des textes
# non vides ; [3] Array<String> des descriptions de boutons ordinaires ; [4] Array<String> de
# tous les éléments actifs, y compris imbriqués. Un gump invalide, fermé ou ignoré renvoie [].
# Les ID avec bit de poids fort sont des Integer négatifs ; Hex affiche leurs bits.

SUB Main()
    # info[3] contient les descriptions des boutons. i est un index de ligne ; le champ ButtonID de
    # la description donne l’ID de réponse. Les boutons radio figurent dans la liste complète.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- info[3] contient les descriptions des boutons. i est un index de ligne ; le champ ButtonID de la description donne l’ID de réponse. Les boutons radio figurent dans la liste complète.

### Conserver le texte avant fermeture

```vb
# Conserver le texte avant fermeture
#
# Lit un instantané cohérent d’un gump serveur et de ses éléments.
#
# Array de cinq champs : [0] Integer serial ; [1] Integer GumpID ; [2] Array<String> des textes
# non vides ; [3] Array<String> des descriptions de boutons ordinaires ; [4] Array<String> de
# tous les éléments actifs, y compris imbriqués. Un gump invalide, fermé ou ignoré renvoie [].
# Les ID avec bit de poids fort sont des Integer négatifs ; Hex affiche leurs bits.

SUB Main()
    # info[2] est une copie du texte. CloseSimpleGump(0) ferme localement si NoClose est absent,
    # sans valeur de retour. Les textes mémorisés restent disponibles ; vérifier leur longueur avant
    # texts[0].

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- info[2] est une copie du texte. CloseSimpleGump(0) ferme localement si NoClose est absent, sans valeur de retour. Les textes mémorisés restent disponibles ; vérifier leur longueur avant texts[0].

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
