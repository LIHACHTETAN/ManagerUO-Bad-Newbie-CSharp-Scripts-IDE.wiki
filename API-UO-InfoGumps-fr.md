# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Sans argument, ouvre une liste de Gumps de serveur actifs ; avec un argument - un inspecteur détaillé du gump sélectionné.

## Syntaxe exacte

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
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

#### 1. InfoGumps

Sans argument, ouvre une liste de Gumps de serveur actifs ; avec un argument - un inspecteur détaillé du gump sélectionné.

Formulaires enregistrés :
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InfoGumps`.

#### 2. InfoGumps

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'inspecteur affiche serial/GumpID, la position, les dimensions, les pages, les boutons et leurs ButtonID, les commutateurs, les champs de saisie et l'arborescence de contrôle. Le texte peut être sélectionné et copié.

Fragment testé C# :
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `InfoGumps`.

#### 3. ShowGumpListInspector

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

InfoGump sans arguments utilise la fenêtre sélectionnée/dernière. InfoGumps sans arguments affiche la table d'index et ID de toutes les fenêtres. L'argument des deux commandes ouvre un inspecteur détaillé d'une fenêtre.

Fragment testé C# :
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ShowGumpListInspector`.

Unit - ne renvoie rien. Le résultat ne peut pas être interprété comme une confirmation du serveur ou de Boolean.


## Exemples

### Ouvrir l'inspecteur

```vb
# Ouvrir l'inspecteur
#
# Sans argument, ouvre une liste de Gumps de serveur actifs ; avec argument - inspecteur détaillé
# gump sélectionné.
#
# Unit - ne renvoie rien. Le résultat ne peut être interprété comme une confirmation du serveur ou
# Boolean.

SUB Main()
    # Aucun argument : InfoGump affiche la dernière fenêtre sélectionnée, InfoGumps affiche la liste des fenêtres.

    UO.InfoGumps()
END SUB
```

**Explication des paramètres et du déroulement:**

- Aucun argument : InfoGump affiche la dernière fenêtre sélectionnée, InfoGumps affiche la liste des fenêtres.

### Recherche spécifique ID

```vb
# Recherche spécifique ID
#
# Sans argument, ouvre une liste de Gumps de serveur actifs ; avec argument - inspecteur détaillé
# gump sélectionné.
#
# Unit - ne renvoie rien. Le résultat ne peut être interprété comme une confirmation du serveur ou
# Boolean.

SUB Main()
    # 0x87654321 est un exemple de ID avec le bit le plus significatif. Il est comparé exactement et non remplacé par le dernier
    # fenêtre.

    UO.InfoGumps(0x87654321)
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x87654321 est un exemple de ID avec le bit le plus significatif. Elle est comparée exactement et n'est pas remplacée par la dernière fenêtre.

### Afficher la liste, puis la fenêtre spécifique

```vb
# Afficher la liste, puis la fenêtre spécifique
#
# Sans argument, ouvre une liste de Gumps de serveur actifs ; avec argument - inspecteur détaillé
# gump sélectionné.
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

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
