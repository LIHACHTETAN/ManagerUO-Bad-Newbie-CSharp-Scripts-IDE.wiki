# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la couche d'équipement réelle de l'élément et la convertit en nom de couche Basic.

## Syntaxe exacte

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## Paramètres

- `id` — Serial d'un objet spécifique ou d'un alias résoluble, tel que "self", "backpack", "lasttarget" ou le nom stocké AddObject. Graphic/type n’est pas transmis ici. Le formulaire sans argument utilise self.

## Retour

String est le nom du calque, tel que "Rhand", "Lhand", "Hat", "Bpack" ou "Mount". Le premier nom canonique du numéro de couche est renvoyé, donc Helmet est généré sous la forme "Hat" et Backpack est généré sous la forme "Bpack". Couche zéro, élément inconnu ou self donne "Invalid". Un nombre inconnu non nul est au format "0xNN". Ce n'est pas une hauteur serial, ni graphic ni Z.

## Comportement

- La commande lit les données locales du client. Il n'envoie pas target et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetLayer

Lit la couche d'équipement réelle de l'élément et la convertit en nom de couche Basic. La commande lit les données locales du client. Il n'envoie pas target et ne modifie pas l'objet sur le serveur. Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetLayer`.

#### 2. GetLayer

La méthode `GetLayer` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetLayer` sont appelés.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetLayer`.

#### 3. GetLayer

La méthode `GetLayer` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLayer`.

Résumé des commandes externes : String est le nom de la couche, tel que "Rhand", "Lhand", "Hat", "Bpack" ou "Mount". Le premier nom canonique du numéro de couche est renvoyé, donc Helmet est généré sous la forme "Hat" et Backpack est généré sous la forme "Bpack". Couche zéro, élément inconnu ou self donne "Invalid". Un nombre inconnu non nul est au format "0xNN". Ce n'est pas une hauteur serial, ni graphic ni Z.


## Exemples

### Déterminer le calque de l'objet dans la main droite

```vb
# Déterminer le calque de l'objet dans la main droite
#
# Lit la couche d'équipement réelle de l'élément et la convertit en nom de couche Basic.
#
# String est le nom du calque, tel que "Rhand", "Lhand", "Hat", "Bpack" ou "Mount". Le premier
# nom canonique du numéro de couche est renvoyé, donc Helmet est généré sous la forme "Hat" et
# Backpack est généré sous la forme "Bpack". Couche zéro, élément inconnu ou self donne
# "Invalid". Un nombre inconnu non nul est au format "0xNN". Ce n'est pas une hauteur serial, ni
# graphic ni Z.

SUB Main()
    # ObjAtLayer("Rhand") sélectionne un élément sur la droite ; 0 signifie emplacement vide.
    # GetLayer reçoit serial de l'élément trouvé et renvoie la chaîne "Rhand".

    # ObjAtLayer("Rhand") sélectionne un élément sur la droite ; 0 signifie emplacement vide.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjAtLayer("Rhand") sélectionne un élément sur la droite ; 0 signifie emplacement vide.
- GetLayer reçoit serial de l'élément trouvé et renvoie la chaîne "Rhand".

### Vérifier le nom de la couche du sac à dos

```vb
# Vérifier le nom de la couche du sac à dos
#
# Lit la couche d'équipement réelle de l'élément et la convertit en nom de couche Basic.
#
# String est le nom du calque, tel que "Rhand", "Lhand", "Hat", "Bpack" ou "Mount". Le premier
# nom canonique du numéro de couche est renvoyé, donc Helmet est généré sous la forme "Hat" et
# Backpack est généré sous la forme "Bpack". Couche zéro, élément inconnu ou self donne
# "Invalid". Un nombre inconnu non nul est au format "0xNN". Ce n'est pas une hauteur serial, ni
# graphic ni Z.

SUB Main()
    # id="backpack" — serial du sac à dos du personnage actuel.
    # Le nom canonique Bpack est vérifié, pas l'alias Backpack.

    # id="backpack" — serial du sac à dos du personnage actuel.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- id="backpack" — serial du sac à dos du personnage actuel.
- Le nom canonique Bpack est vérifié, pas l'alias Backpack.

### Gérer le manque de matériel

```vb
# Gérer le manque de matériel
#
# Lit la couche d'équipement réelle de l'élément et la convertit en nom de couche Basic.
#
# String est le nom du calque, tel que "Rhand", "Lhand", "Hat", "Bpack" ou "Mount". Le premier
# nom canonique du numéro de couche est renvoyé, donc Helmet est généré sous la forme "Hat" et
# Backpack est généré sous la forme "Bpack". Couche zéro, élément inconnu ou self donne
# "Invalid". Un nombre inconnu non nul est au format "0xNN". Ce n'est pas une hauteur serial, ni
# graphic ni Z.

SUB Main()
    # lastobject doit être un alias d'article valide.
    # Invalid signifie couche zéro. Cela ne prouve pas en soi que l'article a disparu : l'article
    # dans le sac n'est pas non plus équipé.

    # lastobject doit être un alias d'article valide.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- lastobject doit être un alias d'article valide.
- Invalid signifie couche zéro. Cela ne prouve pas en soi que l'article a disparu : l'article dans le sac n'est pas non plus équipé.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
