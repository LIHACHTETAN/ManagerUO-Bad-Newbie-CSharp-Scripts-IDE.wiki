# UO.LastGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou le dernier élément de la liste courante.

## Syntaxe exacte

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

## Paramètres

- `identifier` — String n'est pas sensible à la casse. Toutes les valeurs et types de résultats pris en charge sont répertoriés dans la section Retours. Le nom inconnu renvoie une chaîne vide.
- `key` — Integer en option, -1 par défaut. Index avec 0 pour button/text/object/command ; Ce n'est pas un contrôle ID. Un index négatif et une sortie hors limites donnent 0 pour button ou une chaîne vide pour les champs de texte. Le reste des identifier n'utilise pas le key.

## Retour

Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ; button - ButtonID selon l'indice key ; textlen — nombre d'éléments de texte disponibles ; injid - index de la fenêtre actuelle ; replyed - 0 (l'historique des réponses n'est pas stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de contrôles actifs, y compris ceux imbriqués. String : serial et gumpid - Chaînes hex 0xXXXXXXX ; text — texte d'élément à l'index key ; object — nom du type de contrôle ; command - description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge). S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0 est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas Array ni Pascal TGumpInfo.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- SelectGump/InfoGump spécifie la fenêtre sélectionnée uniquement dans le runtime actuel. Si la fenêtre sélectionnée est fermée, le dernier élément de la liste actuelle est utilisé, qui n'est pas nécessairement l'élément le plus récent dans le temps.
- textlen/text font référence aux contrôles de texte disponibles, et non au pool de chaînes d'origine du package serveur. object/command font référence à l’arborescence complète des contrôles en direct. Les index de différentes listes ne peuvent pas être mélangés.
- Chaque appel lit l'état actuel séparément. Pour les serial, GumpID et les listes correspondants, utilisez GetGumpInfo.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. LastGump

Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou le dernier élément de la liste courante.

Formulaires enregistrés :
```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `LastGump`.

#### 2. LastGump

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

SelectGump/InfoGump définit la fenêtre sélectionnée uniquement dans le runtime actuel. Si la fenêtre sélectionnée est fermée, le dernier élément de la liste actuelle est utilisé, qui n'est pas nécessairement l'élément le plus récent dans le temps.

Fragment testé C# :
```csharp
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `LastGump`.

#### 3. GetGumpValue

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

textlen/text font référence aux contrôles de texte disponibles, et non au pool de chaînes d'origine du package serveur. object/command font référence à l’arborescence complète des contrôles en direct. Les index de différentes listes ne peuvent pas être mélangés.

Fragment testé C# :
```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpValue`.

Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ; button - ButtonID selon l'indice key ; textlen — nombre d'éléments de texte disponibles ; injid - index de la fenêtre actuelle ; replyed - 0 (l'historique des réponses n'est pas stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de contrôles actifs, y compris ceux imbriqués. String : serial et gumpid - Chaînes hex 0xXXXXXXX ; text — texte d'élément à l'index key ; object — nom du type de contrôle ; command - description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge). S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0 est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas Array ni Pascal TGumpInfo.


## Exemples

### Lire ID de la fenêtre sélectionnée

```vb
# Lire ID de la fenêtre sélectionnée
#
# Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou
# le dernier élément de la liste actuelle.
#
# Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ; button —
# ButtonID par index key ; textlen — nombre d'éléments de texte disponibles ; injid - indice actuel
# fenêtres; replyed - 0 (l'historique des réponses n'est pas stocké) ; inclient - 1 pour la fenêtre active trouvée, 0
# en l'absence; objectcount — nombre de contrôles actifs, y compris ceux imbriqués. String : serial et
# gumpid - Chaînes hex 0xXXXXXXXXX ; text — texte d'élément à l'index key ; object - tapez le nom
# contrôle; command - description du contrôle (type, page, ID, coordonnées, dimensions et pris en charge
# champs). S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0
# est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas
# Array et non Pascal TGumpInfo.

SUB Main()
    # gumpid et serial renvoient des lignes déjà formatées dans hex ; un Hex supplémentaire n’est pas nécessaire. Vide
    # les lignes signifient qu'il n'y a pas de fenêtre lors de la lecture.

    VAR id = UO.LastGump('gumpid')
    VAR serial = UO.LastGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Explication des paramètres et du déroulement:**

- gumpid et serial renvoient des lignes déjà formatées dans hex ; un Hex supplémentaire n’est pas nécessaire. Les lignes vides signifient qu'il n'y a pas de fenêtre lors de la lecture.

### Liste ButtonID

```vb
# Liste ButtonID
#
# Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou
# le dernier élément de la liste actuelle.
#
# Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ; button —
# ButtonID par index key ; textlen — nombre d'éléments de texte disponibles ; injid - indice actuel
# fenêtres; replyed - 0 (l'historique des réponses n'est pas stocké) ; inclient - 1 pour la fenêtre active trouvée, 0
# en l'absence; objectcount — nombre de contrôles actifs, y compris ceux imbriqués. String : serial et
# gumpid - Chaînes hex 0xXXXXXXXXX ; text — texte d'élément à l'index key ; object - tapez le nom
# contrôle; command - description du contrôle (type, page, ID, coordonnées, dimensions et pris en charge
# champs). S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0
# est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas
# Array et non Pascal TGumpInfo.

SUB Main()
    # buttonlen — nombre de boutons ; i est l'index de la ligne de 0 à count-1. button - ID pour la réponse, pas
    # des graphiques et non un index. Lorsque vous changez de fenêtre, relisez la liste.

    VAR count = UO.LastGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.LastGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- buttonlen — nombre de boutons ; i est l'index de la ligne de 0 à count-1. button - ID pour la réponse, pas de graphiques ou d'index. Lorsque vous changez de fenêtre, relisez la liste.

### Lire le texte après sélection

```vb
# Lire le texte après sélection
#
# Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou
# le dernier élément de la liste actuelle.
#
# Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ; button —
# ButtonID par index key ; textlen — nombre d'éléments de texte disponibles ; injid - indice actuel
# fenêtres; replyed - 0 (l'historique des réponses n'est pas stocké) ; inclient - 1 pour la fenêtre active trouvée, 0
# en l'absence; objectcount — nombre de contrôles actifs, y compris ceux imbriqués. String : serial et
# gumpid - Chaînes hex 0xXXXXXXXXX ; text — texte d'élément à l'index key ; object - tapez le nom
# contrôle; command - description du contrôle (type, page, ID, coordonnées, dimensions et pris en charge
# champs). S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0
# est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas
# Array et non Pascal TGumpInfo.

SUB Main()
    # 0x12345678 - exemple GumpID/serial, remplacez ID par la forme souhaitée. text avec key=0 lit en premier
    # contrôle de texte accessible ; il s'agit d'une liste différente de button.
    # SelectGump signale l'absence de la fenêtre spécifiée, mais ne bloque pas la lecture ultérieure : lorsque
    # Si nécessaire, vérifiez séparément le gumpid retourné.

    UO.SelectGump(0x12345678)
    IF UO.LastGump('inclient') THEN
        VAR count = UO.LastGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.LastGump('text',0))
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x12345678 - exemple GumpID/serial, remplacez ID par la forme souhaitée. text avec key=0 lit le premier contrôle de texte disponible ; c'est une liste différente de button.
- SelectGump signale l'absence de la fenêtre spécifiée, mais ne bloque pas la lecture ultérieure : si nécessaire, vérifiez séparément le gumpid renvoyé.

---

[ru](API-UO-LastGump) · [en](API-UO-LastGump-en) · [uk](API-UO-LastGump-uk) · [de](API-UO-LastGump-de) · [fr](API-UO-LastGump-fr) · [it](API-UO-LastGump-it) · [es](API-UO-LastGump-es) · [zh-tw](API-UO-LastGump-zh-tw) · [ja](API-UO-LastGump-ja) · [ko](API-UO-LastGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
