# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ouvre un inspecteur de texte détaillé du serveur Gump.

## Syntaxe exacte

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

## Paramètres

- `gump` — Sélecteur de fenêtre en option. Integer ou chaîne numérique : recherche d'abord une correspondance exacte de GumpID/serial, puis l'index avec 0. -1 est le gump sélectionné par ce script, et s'il n'est pas là, c'est le dernier de la liste actuelle. Les autres Integer négatifs conservent le bit 32 ID. Il s'agit d'un sélecteur, par opposition au strict GumpIndex de NumGump*.

## Retour

Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du serveur ou de Boolean.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- L'inspecteur affiche serial/GumpID, la position, les dimensions, les pages, les boutons et leurs ButtonID, les commutateurs, les champs de saisie et l'arborescence de contrôle. Le texte peut être sélectionné et copié.
- InfoGump sans arguments utilise la fenêtre sélectionnée/dernière. InfoGumps sans arguments affiche la table d'index et ID de toutes les fenêtres. L'argument des deux commandes ouvre un inspecteur détaillé d'une fenêtre.
- L'ouverture de l'inspecteur détaillé permet de sélectionner la gomme en cours d'examen pour SendGumpSelect(buttonId). S'il n'y a pas de fenêtre, un message s'affiche ; cela ne renvoie pas Boolean.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. InfoGump

Ouvre un inspecteur de texte détaillé du serveur Gump.

Formulaires enregistrés :
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InfoGump`.

#### 2. InfoGump

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'inspecteur affiche serial/GumpID, la position, les dimensions, les pages, les boutons et leurs ButtonID, les commutateurs, les champs de saisie et l'arborescence de contrôle. Le texte peut être sélectionné et copié.

Fragment testé C# :
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InfoGump`.

#### 3. ShowGumpInspector

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

InfoGump sans arguments utilise la fenêtre sélectionnée/dernière. InfoGumps sans arguments affiche la table d'index et ID de toutes les fenêtres. L'argument des deux commandes ouvre un inspecteur détaillé d'une fenêtre.

Fragment testé C# :
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ShowGumpInspector`.

Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du serveur ou de Boolean.


## Exemples

### Ouvrir l'inspecteur

```vb
# Ouvrir l'inspecteur
#
# Ouvre un inspecteur de texte détaillé du serveur Gump.
#
# Unit - ne renvoie rien. Le résultat ne peut être interprété comme une confirmation du serveur ou
# Boolean.

SUB Main()
    # Aucun argument : InfoGump affiche la dernière fenêtre sélectionnée, InfoGumps affiche la liste des fenêtres.

    UO.InfoGump()
END SUB
```

**Explication des paramètres et du déroulement:**

- Aucun argument : InfoGump affiche la dernière fenêtre sélectionnée, InfoGumps affiche la liste des fenêtres.

### Recherche spécifique ID

```vb
# Recherche spécifique ID
#
# Ouvre un inspecteur de texte détaillé du serveur Gump.
#
# Unit - ne renvoie rien. Le résultat ne peut être interprété comme une confirmation du serveur ou
# Boolean.

SUB Main()
    # 0x87654321 est un exemple de ID avec le bit le plus significatif. Il est comparé exactement et non remplacé par le dernier
    # fenêtre.

    UO.InfoGump(0x87654321)
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x87654321 est un exemple de ID avec le bit le plus significatif. Elle est comparée exactement et n'est pas remplacée par la dernière fenêtre.

### Afficher la liste, puis la fenêtre spécifique

```vb
# Afficher la liste, puis la fenêtre spécifique
#
# Ouvre un inspecteur de texte détaillé du serveur Gump.
#
# Unit - ne renvoie rien. Le résultat ne peut être interprété comme une confirmation du serveur ou
# Boolean.

SUB Main()
    # Le premier appel affiche la liste. Ensuite, GumpID de la première fenêtre est lu et un aperçu détaillé
    # inspecteur; si ID est identique, la première correspondance sera sélectionnée.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le premier appel affiche la liste. Ensuite, GumpID de la première fenêtre est lu et l'inspecteur détaillé s'ouvre ; si ID est identique, la première correspondance sera sélectionnée.

---

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
