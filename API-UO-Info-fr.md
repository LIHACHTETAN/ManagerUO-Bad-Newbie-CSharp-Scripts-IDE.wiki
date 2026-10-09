# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Affiche des informations sur l'élément ou le personnage chargé : serial, graphic/type, couleur, coordonnées et propriétés de l'objet.

## Syntaxe exacte

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## Paramètres

- `object` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer. Sous forme sans argument, la procédure normale utilise lasttarget ; La commande interactive vous invite à sélectionner un objet avec la souris.

## Retour

Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

## Comportement

- Sur la ligne de commande/macro de commande, info ouvre le réticule sans argument, puis la fenêtre et le message Basic Object Information. info serial ouvre immédiatement une fenêtre et affiche des informations sans vue.
- Dans SUB/FUNCTION normal, y compris à partir de AutoLoad, Info génère du texte dans le journal et ne crée pas de fenêtre ni de vue manuelle. Pour lire des valeurs individuelles par programme, utilisez GetSerial/GetGraphic/GetX/GetQuantity et autres getters.
- Le type d'objet détermine des champs supplémentaires : l'objet a Container, Layer, Amount ; le personnage a HP/Mana/Stamina, notoriety et d'autres états. Un objet inaccessible donne un message, pas des informations sur un autre objet.
- Info fait référence aux objets ; InfoGump/InfoGumps - vers les fenêtres du serveur, InfoTile - vers la terre/statique.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Affiche des informations sur l'élément ou le personnage chargé : serial, graphic/type, couleur, coordonnées et propriétés de l'objet.

Formulaires enregistrés :
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

Sur la ligne de commande/macro de commande, info ouvre le réticule sans argument, puis la fenêtre et le message Basic Object Information. info serial ouvre immédiatement une fenêtre et affiche des informations sans vue.

Fragment testé C# :
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Dans SUB/FUNCTION normal, y compris à partir de AutoLoad, Info affiche du texte dans le journal et ne crée pas de fenêtre ni de vue manuelle. Pour lire des valeurs individuelles par programme, utilisez GetSerial/GetGraphic/GetX/GetQuantity et autres getters.

Fragment testé C# :
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le type d'objet détermine des champs supplémentaires : l'objet a Container, Layer, Amount ; le personnage a HP/Mana/Stamina, notoriety et d'autres états. Un objet inaccessible donne un message, pas des informations sur un autre objet.

Fragment testé C# :
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetObjectInfoText`.

Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.


## Exemples

### Informations sur vous-même tirées du script

```vb
# Informations sur vous-même tirées du script
#
# Affiche des informations sur l'élément ou le personnage chargé : serial, graphic/type, couleur,
# coordonnées et propriétés de l'objet.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # object=self - propre personnage.
    # Le texte est publié dans le journal. Info n'a pas de chaîne de retour.

    UO.Info('self')
END SUB
```

**Explication des paramètres et du déroulement:**

- object=self - propre personnage.
- Le texte est publié dans le journal. Info n'a pas de chaîne de retour.

### Vérifier un objet nommé

```vb
# Vérifier un objet nommé
#
# Affiche des informations sur l'élément ou le personnage chargé : serial, graphic/type, couleur,
# coordonnées et propriétés de l'objet.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # chest doit être spécifié via AddObject ; c'est serial de la poitrine.
    # Exists empêche de demander des informations sur un objet manquant.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- chest doit être spécifié via AddObject ; c'est serial de la poitrine.
- Exists empêche de demander des informations sur un objet manquant.

### Dernière cible et lecture séparée type

```vb
# Dernière cible et lecture séparée type
#
# Affiche des informations sur l'élément ou le personnage chargé : serial, graphic/type, couleur,
# coordonnées et propriétés de l'objet.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # Info() dans cette procédure sélectionne lasttarget.
    # GetGraphic renvoie séparément le numérique graphic/type. Info lui-même ne renvoie rien.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Info() dans cette procédure sélectionne lasttarget.
- GetGraphic renvoie séparément le numérique graphic/type. Info lui-même ne renvoie rien.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
