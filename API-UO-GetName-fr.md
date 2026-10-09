# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom d'un élément ou d'un personnage connu du client.

## Syntaxe exacte

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## Paramètres

- `id` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

## Retour

String est le nom de l'objet. Un objet inconnu ou un nom qui n'a pas encore été obtenu donne la chaîne vide "". Il ne s'agit pas de serial, ni de type, ni d'une liste complète des propriétés de tooltip.

## Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetName

Lit le nom d'un élément ou d'un personnage connu du client. A ce stade, `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf` sont appelés. Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur. Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d’une action particulière.

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

        public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetName`.

#### 2. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetName() => GetName("self");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetName`.

#### 3. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetName`.

#### 4. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetName` sont appelés.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetName`.

#### 5. ExecuteClientApiCompatibility

La méthode `ExecuteClientApiCompatibility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetName` sont appelés.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 6. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetName`.

#### 7. GetGraphics

La méthode `GetGraphics` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGraphics`.

#### 8. GetColor

La méthode `GetColor` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetColor`.

#### 9. GetLayer

La méthode `GetLayer` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLayer`.

#### 10. ContainerOf

La méthode `ContainerOf` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ContainerOf`.

Résultat de la commande externe : String - nom de l'objet. Un objet inconnu ou un nom qui n'a pas encore été obtenu donne la chaîne vide "". Il ne s'agit pas de serial, ni de type, ni d'une liste complète des propriétés de tooltip.


## Exemples

### Imprimer le nom du personnage

```vb
# Imprimer le nom du personnage
#
# Lit le nom d'un élément ou d'un personnage connu du client.
#
# String est le nom de l'objet. Un objet inconnu ou un nom qui n'a pas encore été obtenu donne
# la chaîne vide "". Il ne s'agit pas de serial, ni de type, ni d'une liste complète des
# propriétés de tooltip.

SUB Main()
    # Sans argument, self est utilisé.
    # Le résultat est le texte du nom, il peut être affiché directement.

    # Sans argument, self est utilisé.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Explication des paramètres et du déroulement:**

- Sans argument, self est utilisé.
- Le résultat est le texte du nom, il peut être affiché directement.

### Traiter un nom de cible inconnu

```vb
# Traiter un nom de cible inconnu
#
# Lit le nom d'un élément ou d'un personnage connu du client.
#
# String est le nom de l'objet. Un objet inconnu ou un nom qui n'a pas encore été obtenu donne
# la chaîne vide "". Il ne s'agit pas de serial, ni de type, ni d'une liste complète des
# propriétés de tooltip.

SUB Main()
    # lasttarget — alias d'objet. GetName n'ouvre pas un nouveau target.
    # Un nom vide ne prouve pas l'absence d'un objet : premièrement, les informations sur serial
    # auraient pu arriver sans nom.

    # lasttarget — alias d'objet. GetName n'ouvre pas un nouveau target.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- lasttarget — alias d'objet. GetName n'ouvre pas un nouveau target.
- Un nom vide ne prouve pas l'absence d'un objet : premièrement, les informations sur serial auraient pu arriver sans nom.

### Comparer le nom sans tenir compte de la casse

```vb
# Comparer le nom sans tenir compte de la casse
#
# Lit le nom d'un élément ou d'un personnage connu du client.
#
# String est le nom de l'objet. Un objet inconnu ou un nom qui n'a pas encore été obtenu donne
# la chaîne vide "". Il ne s'agit pas de serial, ni de type, ni d'une liste complète des
# propriétés de tooltip.

SUB Main()
    # LCASE convertit la chaîne en minuscules à des fins de comparaison.
    # Le nom est défini par le serveur et peut être localisé. Pour sélectionner par type de
    # graphique, utilisez FindType/GetGraphic.

    # LCASE convertit la chaîne en minuscules à des fins de comparaison.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- LCASE convertit la chaîne en minuscules à des fins de comparaison.
- Le nom est défini par le serveur et peut être localisé. Pour sélectionner par type de graphique, utilisez FindType/GetGraphic.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
