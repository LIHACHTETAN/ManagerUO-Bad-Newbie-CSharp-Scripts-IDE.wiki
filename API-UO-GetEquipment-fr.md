# UO.GetEquipment

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la liste des équipements sur les couches d'objets non nulles.

## Syntaxe exacte

```text
UO.GetEquipment(ID:Any) -> Any
```

## Paramètres

- `ID` — Serial/ID d'un objet spécifique : Integer, chaîne décimale/hex ou alias établi self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type. Les lignes my/backpack sélectionnent le sac à dos. Seuls les terrains sélectionnés explicitement 0, "0" ou "ground". Un alias inconnu, un sac à dos manquant, un ID négatif ou un type de valeur inapproprié génèrent un tableau vide.

## Retour

Array<Integer> - serial de chaque article dont Container est égal à ID et Layer n'est pas égal à Invalid. Pour ground/0, un Array vide est renvoyé. Sans entrées, un Array vide est renvoyé. La liste contient ID, pas type et aucun calque.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Il n'y a pas de parcours récursif de sacs imbriqués, de tri par distance, ni de filtre Ignore ou FindDistance/FindVertical. L'instantané du FindType standard ne change pas.
- GetEquipment(self) inclut le sac à dos et d'autres couches non nulles connues ; Le simple fait d’avoir une couche ne signifie pas qu’une arme ou une armure soit portée. GetContent(self) peut inclure des équipements car son parent est un personnage.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit la liste des équipements sur les couches d'objets non nulles. A ce stade, `GetEquipment`, `GetContent` sont appelés. Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur. Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir. Il n'y a pas de parcours récursif de sacs imbriqués, de tri par distance, ni de filtre Ignore ou FindDistance/FindVertical. La photo du FindType classique ne change pas. GetEquipment(self) comprend le sac à dos et d'autres couches non nulles connues ; Le simple fait d’avoir une couche ne signifie pas qu’une arme ou une armure soit portée. GetContent(self) peut inclure des équipements car son parent est un personnage.

```csharp
case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetObject

La méthode `GetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetObject`.

#### 3. GetObject

La méthode `GetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetObject`.

#### 4. GetObject

La méthode `GetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetObject`.

#### 5. GetObject

La méthode `GetObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; fonction `GetObject`.

#### 6. GetEquipment

La méthode `GetEquipment` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetEquipment`.

#### 7. GetContent

La méthode `GetContent` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetContent`.

Le résultat de la commande externe : Array<Integer> - serial de chaque élément dont Container est égal à ID et Layer n'est pas égal à Invalid. Pour ground/0, un Array vide est renvoyé. Sans entrées, un Array vide est renvoyé. La liste contient ID, pas type et aucun calque.


## Exemples

### Obtenir la taille de la liste

```vb
# Obtenir la taille de la liste
#
# Lit la liste des équipements sur les couches d'objets non nulles.
#
# Array<Integer> - serial de chaque article dont Container est égal à ID et Layer n'est pas égal
# à Invalid. Pour ground/0, un Array vide est renvoyé. Sans entrées, un Array vide est renvoyé.
# La liste contient ID, pas type et aucun calque.

SUB Main()
    # ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
    # Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste
    # vide donne 0.

    # ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
    VAR items = UO.GetEquipment('self')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explication des paramètres et du déroulement:**

- ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
- Longueur - nombre d'enregistrements/ID. Ce n'est pas la somme de Amount en piles. La liste vide donne 0.

### Contourner tous les éléments trouvés ID

```vb
# Contourner tous les éléments trouvés ID
#
# Lit la liste des équipements sur les couches d'objets non nulles.
#
# Array<Integer> - serial de chaque article dont Container est égal à ID et Layer n'est pas égal
# à Invalid. Pour ground/0, un Array vide est renvoyé. Sans entrées, un Array vide est renvoyé.
# La liste contient ID, pas type et aucun calque.

SUB Main()
    # ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
    # items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas
    # au dernier index.

    # ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
    VAR items = UO.GetEquipment('self')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
- items[i] - numérique serial. Hex est utilisé uniquement pour la sortie. La boucle n'accède pas au dernier index.

### Vérifiez la première entrée avant de lire

```vb
# Vérifiez la première entrée avant de lire
#
# Lit la liste des équipements sur les couches d'objets non nulles.
#
# Array<Integer> - serial de chaque article dont Container est égal à ID et Layer n'est pas égal
# à Invalid. Pour ground/0, un Array vide est renvoyé. Sans entrées, un Array vide est renvoyé.
# La liste contient ID, pas type et aucun calque.

SUB Main()
    # ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
    # Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence
    # actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

    # ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
    VAR items = UO.GetEquipment('self')
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ID="self" - personnage actuel, ses éléments directs avec Layer non nul sont sélectionnés.
- Deux choses différentes sont vérifiées : l'enregistrement dans l'instantané et l'existence actuelle de l'objet. Ordre sans tri explicite ne signifie pas proximité.

---

[ru](API-UO-GetEquipment) · [en](API-UO-GetEquipment-en) · [uk](API-UO-GetEquipment-uk) · [de](API-UO-GetEquipment-de) · [fr](API-UO-GetEquipment-fr) · [it](API-UO-GetEquipment-it) · [es](API-UO-GetEquipment-es) · [zh-tw](API-UO-GetEquipment-zh-tw) · [ja](API-UO-GetEquipment-ja) · [ko](API-UO-GetEquipment-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
