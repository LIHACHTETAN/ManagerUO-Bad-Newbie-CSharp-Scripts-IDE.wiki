# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Collecte un enregistrement compact des propriétés sur un ID.

## Syntaxe exacte

```text
UO.GetMobile(ID:Any) -> Any
```

## Paramètres

- `ID` — Serial/ID d'un objet spécifique : Integer, chaîne décimale/hex ou alias établi self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

## Retour

Array à partir des champs 9 : [0] Integer serial, [1] Nom String, [2] Integer X, [3] Integer Y, [4] Direction Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 0..7. Pour le ID inconnu, le tableau comporte également des champs 9 : le ID transmis est enregistré, le nom est vide, les propriétés numériques indisponibles sont égales à 0. Il ne s'agit pas d'un Pascal record TMobile complet.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array est un tableau avec des index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- Avoir neuf champs ne confirme pas l'existence du personnage ; utilisez Exists. La commande elle-même ne vérifie pas que ID appartient à Mobile. Le nom/les coordonnées de l'élément et les propriétés de zéro caractère peuvent être renvoyées.
- HP/MaxHP d'un autre caractère dépendent de l'échelle envoyée par le serveur. Z - hauteur, pas une couche d'équipement.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Collecte un enregistrement compact des propriétés sur un ID. A ce stade, `GetName`, `GetX`, `GetY`, `GetZ`, `GetHP`, `GetMaxHP`, `GetNotoriety`, `GetDir` sont appelés. Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur. Array est un tableau avec les index de 0. Enregistrez-le dans VAR, vérifiez GetArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir. Avoir neuf champs ne confirme pas l'existence du personnage ; utilisez Exists. L'équipe elle-même ne vérifie pas que ID appartient à Mobile. Le nom/les coordonnées de l'élément et les propriétés de zéro caractère peuvent être renvoyées. HP/MaxHP d'un autre caractère dépendent de l'échelle envoyée par le serveur. Z - hauteur, pas une couche d'équipement.

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetName`.

#### 3. GetX

La méthode `GetX` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 4. GetY

La méthode `GetY` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 5. GetZ

La méthode `GetZ` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetZ`.

#### 6. GetHP

La méthode `GetHP` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetHP`.

#### 7. GetMaxHP

La méthode `GetMaxHP` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMaxHP`.

#### 8. GetNotoriety

La méthode `GetNotoriety` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetNotoriety`.

#### 9. GetDir

La méthode `GetDir` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetDir`.

Résultat de la commande externe : Array à partir des champs 9 : [0] Integer serial, [1] Nom String, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 0..7. Pour le ID inconnu, le tableau comporte également des champs 9 : le ID transmis est enregistré, le nom est vide, les propriétés numériques indisponibles sont égales à 0. Il ne s'agit pas d'un Pascal record TMobile complet.


## Exemples

### Lisez le nom et la santé de votre personnage

```vb
# Lisez le nom et la santé de votre personnage
#
# Collecte un enregistrement compact des propriétés sur un ID.
#
# Array à partir des champs 9 : [0] Integer serial, [1] Nom String, [2] Integer X, [3] Integer
# Y, [4] Direction Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8]
# Integer 0..7. Pour le ID inconnu, le tableau comporte également des champs 9 : le ID transmis
# est enregistré, le nom est vide, les propriétés numériques indisponibles sont égales à 0. Il
# ne s'agit pas d'un Pascal record TMobile complet.

SUB Main()
    # ID=self. [1] est le nom, [5]/[6] est le HP actuel et maximum, et non Mana.
    # Le tableau a corrigé neuf champs. Le nom vide et 0/0 sont possibles avant d'entrer dans le
    # monde.

    # ID=self. [1] est le nom, [5]/[6] est le HP actuel et maximum, et non Mana.
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**Explication des paramètres et du déroulement:**

- ID=self. [1] est le nom, [5]/[6] est le HP actuel et maximum, et non Mana.
- Le tableau a corrigé neuf champs. Le nom vide et 0/0 sont possibles avant d'entrer dans le monde.

### Lire les coordonnées du personnage sélectionné

```vb
# Lire les coordonnées du personnage sélectionné
#
# Collecte un enregistrement compact des propriétés sur un ID.
#
# Array à partir des champs 9 : [0] Integer serial, [1] Nom String, [2] Integer X, [3] Integer
# Y, [4] Direction Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8]
# Integer 0..7. Pour le ID inconnu, le tableau comporte également des champs 9 : le ID transmis
# est enregistré, le nom est vide, les propriétés numériques indisponibles sont égales à 0. Il
# ne s'agit pas d'un Pascal record TMobile complet.

SUB Main()
    # lasttarget doit pointer vers un caractère. [2]/[3]/[4] - X/Y/Z du monde.
    # Tout d'abord, la présence de l'objet est vérifiée. Si target est un article du sac, les
    # coordonnées font référence à son gump.

    # lasttarget doit pointer vers un caractère. [2]/[3]/[4] - X/Y/Z du monde.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- lasttarget doit pointer vers un caractère. [2]/[3]/[4] - X/Y/Z du monde.
- Tout d'abord, la présence de l'objet est vérifiée. Si target est un article du sac, les coordonnées font référence à son gump.

### Vérifier l'état du Mobile sélectionné

```vb
# Vérifier l'état du Mobile sélectionné
#
# Collecte un enregistrement compact des propriétés sur un ID.
#
# Array à partir des champs 9 : [0] Integer serial, [1] Nom String, [2] Integer X, [3] Integer
# Y, [4] Direction Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8]
# Integer 0..7. Pour le ID inconnu, le tableau comporte également des champs 9 : le ID transmis
# est enregistré, le nom est vide, les propriétés numériques indisponibles sont égales à 0. Il
# ne s'agit pas d'un Pascal record TMobile complet.

SUB Main()
    # [7] est la valeur de notoriety, [8] est la direction de 0..7. Aucun champ n'est type.
    # La commande lit les données connues, ne dirige pas le personnage et ne change pas de mode de
    # combat.

    # [7] est la valeur de notoriety, [8] est la direction de 0..7. Aucun champ n'est type.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- [7] est la valeur de notoriety, [8] est la direction de 0..7. Aucun champ n'est type.
- La commande lit les données connues, ne dirige pas le personnage et ne change pas de mode de combat.

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
