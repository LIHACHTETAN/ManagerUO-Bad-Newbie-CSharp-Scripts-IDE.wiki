# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de fenêtre.

## Syntaxe exacte

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## Paramètres

- `gumpId` — Premier Integer facultatif sous les formes (gumpId,identifier) et (gumpId,identifier,key). Integer ou chaîne numérique : recherche d'abord une correspondance exacte de GumpID/serial, puis l'index avec 0. -1 est le gump sélectionné par ce script, et s'il n'y est pas, c'est le dernier de la liste actuelle. Les autres Integer négatifs conservent le bit 32 ID. Il s'agit d'un sélecteur, par opposition au strict GumpIndex de NumGump*.
- `identifier` — String n'est pas sensible à la casse. Toutes les valeurs et types de résultats pris en charge sont répertoriés dans la section Retours. Le nom inconnu renvoie une chaîne vide.
- `key` — Integer en option, -1 par défaut. Index avec 0 pour button/text/object/command ; Ce n'est pas un contrôle ID. Un index négatif et une sortie hors limites donnent 0 pour button ou une chaîne vide pour les champs de texte. Le reste des identifier n'utilise pas le key.

## Retour

Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ; button - ButtonID selon l'indice key ; textlen — nombre d'éléments de texte disponibles ; injid - index de la fenêtre actuelle ; replyed - 0 (l'historique des réponses n'est pas stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de contrôles actifs, y compris ceux imbriqués. String : serial et gumpid - Chaînes hex 0xXXXXXXX ; text — texte d'élément à l'index key ; object — nom du type de contrôle ; command - description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge). S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0 est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas Array ni Pascal TGumpInfo.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- SelectGump/InfoGump spécifie la fenêtre sélectionnée uniquement dans le runtime actuel. Si la fenêtre sélectionnée est fermée, le dernier élément de la liste actuelle est utilisé, qui n'est pas nécessairement l'élément le plus récent dans le temps.
- textlen/text font référence aux contrôles de texte disponibles, et non au pool de chaînes d'origine du package serveur. object/command font référence à l’arborescence complète des contrôles en direct. Les index de différentes listes ne peuvent pas être mélangés.
- Chaque appel lit l'état actuel séparément. Pour les serial, GumpID et les listes correspondants, utilisez GetGumpInfo.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetGump

Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de fenêtre. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. SelectGump/InfoGump spécifie la fenêtre sélectionnée uniquement dans le runtime actuel. Si la fenêtre sélectionnée est fermée, le dernier élément de la liste actuelle est utilisé, qui n'est pas nécessairement l'élément le plus récent dans le temps. textlen/text font référence aux contrôles de texte disponibles, et non au pool de chaînes d'origine du package serveur. object/command font référence à l’arborescence complète des contrôles en direct. Les index de différentes listes ne peuvent pas être mélangés. Chaque appel lit l'état actuel séparément. Pour les serial, GumpID et les listes correspondants, utilisez GetGumpInfo.

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGump`.

#### 2. GetGump

La méthode `GetGump` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGump`.

#### 3. GetGump

La méthode `GetGump` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGump`.

#### 4. GetGump

La méthode `GetGump` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetGumpValue` sont appelés.

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGump`.

#### 5. GetGumpValue

La méthode `GetGumpValue` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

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

Résultat de la commande externe : Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ; button - ButtonID selon l'indice key ; textlen — nombre d'éléments de texte disponibles ; injid - index de la fenêtre actuelle ; replyed - 0 (l'historique des réponses n'est pas stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de contrôles actifs, y compris ceux imbriqués. String : serial et gumpid - Chaînes hex 0xXXXXXXX ; text — texte d'élément à l'index key ; object — nom du type de contrôle ; command - description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge). S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0 est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas Array ni Pascal TGumpInfo.


## Exemples

### Lire ID de la fenêtre sélectionnée

```vb
# Lire ID de la fenêtre sélectionnée
#
# Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de
# fenêtre.
#
# Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ;
# button - ButtonID selon l'indice key ; textlen — nombre d'éléments de texte disponibles ;
# injid - index de la fenêtre actuelle ; replyed - 0 (l'historique des réponses n'est pas
# stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de
# contrôles actifs, y compris ceux imbriqués. String : serial et gumpid - Chaînes hex
# 0xXXXXXXX ; text — texte d'élément à l'index key ; object — nom du type de contrôle ; command
# - description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge).
# S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0
# est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce
# n'est pas Array ni Pascal TGumpInfo.

SUB Main()
    # gumpid et serial renvoient des lignes déjà formatées dans hex ; un Hex supplémentaire n’est
    # pas nécessaire. Les lignes vides signifient qu'il n'y a pas de fenêtre lors de la lecture.

    # gumpid et serial renvoient des lignes déjà formatées dans hex ; un Hex supplémentaire n’est pas nécessaire. Les lignes vides signifient qu'il n'y a pas de fenêtre lors de la lecture.
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Explication des paramètres et du déroulement:**

- gumpid et serial renvoient des lignes déjà formatées dans hex ; un Hex supplémentaire n’est pas nécessaire. Les lignes vides signifient qu'il n'y a pas de fenêtre lors de la lecture.

### Liste ButtonID

```vb
# Liste ButtonID
#
# Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de
# fenêtre.
#
# Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ;
# button - ButtonID selon l'indice key ; textlen — nombre d'éléments de texte disponibles ;
# injid - index de la fenêtre actuelle ; replyed - 0 (l'historique des réponses n'est pas
# stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de
# contrôles actifs, y compris ceux imbriqués. String : serial et gumpid - Chaînes hex
# 0xXXXXXXX ; text — texte d'élément à l'index key ; object — nom du type de contrôle ; command
# - description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge).
# S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0
# est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce
# n'est pas Array ni Pascal TGumpInfo.

SUB Main()
    # buttonlen — nombre de boutons ; i est l'index de la ligne de 0 à count-1. button - ID pour la
    # réponse, pas de graphiques ou d'index. Lorsque vous changez de fenêtre, relisez la liste.

    # buttonlen — nombre de boutons ; i est l'index de la ligne de 0 à count-1. button - ID pour la réponse, pas de graphiques ou d'index. Lorsque vous changez de fenêtre, relisez la liste.
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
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
# Lit un champ du serveur Gump sélectionné. Vous permet de définir explicitement le sélecteur de
# fenêtre.
#
# Le type de résultat dépend de identifier. Integer : buttonlen — nombre de boutons normaux ;
# button - ButtonID selon l'indice key ; textlen — nombre d'éléments de texte disponibles ;
# injid - index de la fenêtre actuelle ; replyed - 0 (l'historique des réponses n'est pas
# stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de
# contrôles actifs, y compris ceux imbriqués. String : serial et gumpid - Chaînes hex
# 0xXXXXXXX ; text — texte d'élément à l'index key ; object — nom du type de contrôle ; command
# - description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge).
# S'il n'y a pas de fenêtre, le numérique identifier donne 0, string - une chaîne vide. injid=0
# est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce
# n'est pas Array ni Pascal TGumpInfo.

SUB Main()
    # 0x12345678 - exemple GumpID/serial, remplacez ID par la forme souhaitée. text avec key=0 lit
    # le premier contrôle de texte disponible ; c'est une liste différente de button.
    # SelectGump signale l'absence de la fenêtre spécifiée, mais ne bloque pas la lecture ultérieure
    # : si nécessaire, vérifiez séparément le gumpid renvoyé.

    # 0x12345678 - exemple GumpID/serial, remplacez ID par la forme souhaitée. text avec key=0 lit le premier contrôle de texte disponible ; c'est une liste différente de button.
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x12345678 - exemple GumpID/serial, remplacez ID par la forme souhaitée. text avec key=0 lit le premier contrôle de texte disponible ; c'est une liste différente de button.
- SelectGump signale l'absence de la fenêtre spécifiée, mais ne bloque pas la lecture ultérieure : si nécessaire, vérifiez séparément le gumpid renvoyé.

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
