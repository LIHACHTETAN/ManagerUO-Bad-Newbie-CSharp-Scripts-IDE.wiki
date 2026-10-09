# UO.GetParent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le parent immédiat de l'élément.

## Syntaxe exacte

```text
UO.GetParent(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Serial/ID d'un objet spécifique : Integer, chaîne décimale/hex ou alias établi self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

## Retour

Integer — serial du propriétaire du conteneur/personnage. Pour un élément au sol, il s'agit de 0 ou -1 (bits 0xFFFFFFFF), selon la saisie du client. Pour un objet inconnu ou Mobile - 0. Il ne s'agit pas du graphic du conteneur, ni du ID de l'élément lui-même, ni du propriétaire racine du sac imbriqué.

## Comportement

- Le champ Container d'une rubrique locale est lu, sans parcours récursif et accès au serveur. Vérifiez Exists avant d’interpréter un résultat nul. Ground utilise deux représentations valides.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le parent immédiat de l'élément. A ce stade, les `ContainerOf` sont appelés. Le champ Container d'une rubrique locale est lu, sans parcours récursif et accès au serveur. Vérifiez Exists avant d’interpréter un résultat nul. Ground utilise deux représentations valides.

```csharp
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ContainerOf

La méthode `ContainerOf` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ContainerOf`.

Résultat de la commande externe : Integer - serial du propriétaire du conteneur/personnage. Pour un élément au sol, il s'agit de 0 ou -1 (bits 0xFFFFFFFF), selon la saisie du client. Pour un objet inconnu ou Mobile - 0. Il ne s'agit pas du graphic du conteneur, ni du ID de l'élément lui-même, ni du propriétaire racine du sac imbriqué.


## Exemples

### Découvrez le conteneur de l'article

```vb
# Découvrez le conteneur de l'article
#
# Lit le parent immédiat de l'élément.
#
# Integer — serial du propriétaire du conteneur/personnage. Pour un élément au sol, il s'agit de
# 0 ou -1 (bits 0xFFFFFFFF), selon la saisie du client. Pour un objet inconnu ou Mobile - 0. Il
# ne s'agit pas du graphic du conteneur, ni du ID de l'élément lui-même, ni du propriétaire
# racine du sac imbriqué.

SUB Main()
    # item - serial de la pile trouvée. type=0x0EED est transmis uniquement par FindType.
    # parent désigne le sac à dos lui-même, et non le personnage qui contient le sac à dos.

    # item - serial de la pile trouvée. type=0x0EED est transmis uniquement par FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.GetParent(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- item - serial de la pile trouvée. type=0x0EED est transmis uniquement par FindType.
- parent désigne le sac à dos lui-même, et non le personnage qui contient le sac à dos.

### Découvrez le propriétaire du sac à dos

```vb
# Découvrez le propriétaire du sac à dos
#
# Lit le parent immédiat de l'élément.
#
# Integer — serial du propriétaire du conteneur/personnage. Pour un élément au sol, il s'agit de
# 0 ou -1 (bits 0xFFFFFFFF), selon la saisie du client. Pour un objet inconnu ou Mobile - 0. Il
# ne s'agit pas du graphic du conteneur, ni du ID de l'élément lui-même, ni du propriétaire
# racine du sac imbriqué.

SUB Main()
    # L’argument est le sac à dos lui-même.
    # Le parent du sac à dos équipé sera le personnage serial.

    # L’argument est le sac à dos lui-même.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.GetParent(bag)))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L’argument est le sac à dos lui-même.
- Le parent du sac à dos équipé sera le personnage serial.

### Vérifier l'objet au sol

```vb
# Vérifier l'objet au sol
#
# Lit le parent immédiat de l'élément.
#
# Integer — serial du propriétaire du conteneur/personnage. Pour un élément au sol, il s'agit de
# 0 ou -1 (bits 0xFFFFFFFF), selon la saisie du client. Pour un objet inconnu ou Mobile - 0. Il
# ne s'agit pas du graphic du conteneur, ni du ID de l'élément lui-même, ni du propriétaire
# racine du sac imbriqué.

SUB Main()
    # GetContent("ground") donne les articles ID en dehors des conteneurs.
    # Les deux représentations de la terre sont valables. Un parent nul sans Exists ne suffit pas
    # pour déduire la position d'un objet.

    # GetContent("ground") donne les articles ID en dehors des conteneurs.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.GetParent(item)))
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetContent("ground") donne les articles ID en dehors des conteneurs.
- Les deux représentations de la terre sont valables. Un parent nul sans Exists ne suffit pas pour déduire la position d'un objet.

---

[ru](API-UO-GetParent) · [en](API-UO-GetParent-en) · [uk](API-UO-GetParent-uk) · [de](API-UO-GetParent-de) · [fr](API-UO-GetParent-fr) · [it](API-UO-GetParent-it) · [es](API-UO-GetParent-es) · [zh-tw](API-UO-GetParent-zh-tw) · [ja](API-UO-GetParent-ja) · [ko](API-UO-GetParent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
