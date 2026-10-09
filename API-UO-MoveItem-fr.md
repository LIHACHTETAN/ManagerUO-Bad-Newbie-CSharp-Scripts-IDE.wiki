# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Transfère un objet/une pile spécifique le long de serial : capturez-le et déposez-le dans un conteneur ou sur le sol.

## Syntaxe exacte

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## Paramètres

- `id` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer.
- `item` — Serial d'un élément/caractère spécifique : nombre, hex/chaîne décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; Veuillez vérifier Exists avant de continuer.
- `amount` — Le nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de piles qui limite MassMove. 0 par défaut.
- `targetContainer` — Conteneur Serial ou nom d'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le conteneur correct. ground ou 0 sélectionne clairement le terrain ; -1 est le précédent sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `container` — Conteneur Serial ou nom d'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le conteneur correct. ground ou 0 sélectionne clairement le terrain ; -1 est le précédent sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `x` — Avec un conteneur - X dans Gump, par défaut 65535 (automatiquement). Au sol - monde X, personnage par défaut X.
- `y` — Y dans un gump ou un monde Y ; caractère 65535 par défaut pour le conteneur ou Y pour le terrain.
- `z` — Hauteur, par défaut 0 dans un conteneur ou Z d'un personnage au sol.
- `timeout` — Septième argument : attente maximale en ms, 1000 par défaut ; une valeur négative est égale à 0. Utilisé uniquement avec le huitième waitConfirmation=true.
- `waitConfirmation` — Le huitième argument : true/1 inclut l’attente d’un changement observé dans le monde ; false/0 (par défaut) renvoie le résultat de l'envoi d'une requête.

## Retour

Integer 1 - le client a accepté la demande de capture et de réinitialisation ; 0 - La demande n'a pas pu être complétée. Lorsque waitConfirmation=true, l'unité nécessite en outre un changement observable du conteneur/des coordonnées ou une diminution de la pile d'origine. Il ne s'agit pas du serial de la nouvelle pile ni du nombre de items transférés. Le serveur peut refuser de fonctionner.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Toutes les longueurs d'argument de 1 à 8 sont prises en charge. Lorsque x est spécifié, vous pouvez omettre y/z : pour eux, les valeurs par défaut décrites s'appliquent.
- Le nom de destination connu est résolu avant la capture. Pour l’utilisation des terres ground/0 explicitement ; une faute de frappe dans le nom ne doit pas jeter l'article par terre.
- L'objet peut être dans un coffre, un sac ou un sac à dos : ground fixe la destination au sol quel que soit le contenant d'origine. Le premier argument spécifie serial de l'objet lui-même, et non le coffre ou type. L'équipe effectue elle-même le plaquage ; Il n'est pas nécessaire de saisir au préalable l'élément avec la souris.
- Lorsque DropCheckCoord est activé, le déversement au sol au-delà de deux cellules est rejeté. Le serveur vérifie en outre la disponibilité de l'espace. X/Y - cellules de carte, pas de pixels vidés ; Z — hauteur de la surface sélectionnée, y compris le négatif. Pour un conteneur, X/Y signifie toujours une place à l'intérieur de sa gump.
- L'attente de confirmation utilise l'état du monde du client : pour une pile partielle - une diminution de quantité, pour un tout - un conteneur, pour le sol un autre X/Y/Z. À l’intérieur du conteneur, l’emplacement exact de la gomme n’est pas confirmé par cette attente ; la disparition/fusion de pile peut compliquer la vérification.
- Ceci n’est pas une confirmation de l’individu transaction ID. Si l'élément était déjà dans le même conteneur, la correspondance avec le conteneur ne prouve pas un nouveau déplacement dans le gump.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. MoveItem

Transfère un objet/une pile spécifique le long de serial : capturez-le et déposez-le dans un conteneur ou sur le sol.

Formulaires enregistrés :
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

Toutes les longueurs d'argument de 1 à 8 sont prises en charge. Lorsque x est spécifié, vous pouvez omettre y/z : pour eux, les valeurs par défaut décrites s'appliquent.

Fragment testé C# :
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `MoveItem`.

#### 2. MoveItem

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le nom de destination connu est résolu avant la capture. Pour l’utilisation du sol ground/0 explicitement ; une faute de frappe dans le nom ne doit pas jeter l'article par terre.

Fragment testé C# :
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `MoveItem`.

#### 3. MoveItem

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'objet peut être dans un coffre, un sac ou un sac à dos : ground fixe la destination au sol quel que soit le contenant d'origine. Le premier argument spécifie serial de l'objet lui-même, et non le coffre ou type. L'équipe effectue elle-même le plaquage ; Il n'est pas nécessaire de saisir au préalable l'élément avec la souris.

Fragment testé C# :
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `MoveItem`.

#### 4. MoveItem

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Lorsque DropCheckCoord est allumé, le déversement au sol au-delà de deux cellules est rejeté. Le serveur vérifie en outre la disponibilité de l'espace. X/Y - cellules de carte, pas de pixels vidés ; Z — hauteur de la surface sélectionnée, y compris le négatif. Pour un conteneur, X/Y signifie toujours une place à l'intérieur de sa gump.

Fragment testé C# :
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `MoveItem`.

#### 5. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'attente de confirmation utilise l'état du monde du client : pour une pile partielle - une diminution de quantité, pour un tout - un conteneur, pour le sol un autre X/Y/Z. À l’intérieur du conteneur, l’emplacement exact de la gomme n’est pas confirmé par cette attente ; la disparition/fusion de pile peut compliquer la vérification.

Fragment testé C# :
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 6. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ceci n’est pas une confirmation de l’individu transaction ID. Si l'élément était déjà dans le même conteneur, la correspondance avec le conteneur ne prouve pas un nouveau déplacement dans le gump.

Fragment testé C# :
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 7. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ceci n’est pas une confirmation de l’individu transaction ID. Si l'élément était déjà dans le même conteneur, la correspondance avec le conteneur ne prouve pas un nouveau déplacement dans le gump.

Fragment testé C# :
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 8. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ceci n’est pas une confirmation de l’individu transaction ID. Si l'élément était déjà dans le même conteneur, la correspondance avec le conteneur ne prouve pas un nouveau déplacement dans le gump.

Fragment testé C# :
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 9. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ceci n’est pas une confirmation de l’individu transaction ID. Si l'élément était déjà dans le même conteneur, la correspondance avec le conteneur ne prouve pas un nouveau déplacement dans le gump.

Fragment testé C# :
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

Integer 1 - le client a accepté la demande de capture et de réinitialisation ; 0 - La demande n'a pas pu être complétée. Lorsque waitConfirmation=true, l'unité nécessite en outre un changement observable du conteneur/des coordonnées ou une diminution de la pile d'origine. Il ne s'agit pas du serial de la nouvelle pile ni du nombre de items transférés. Le serveur peut refuser de fonctionner.


## Exemples

### L'article entier dans le sac à dos

```vb
# L'article entier dans le sac à dos
#
# Transfère un objet/une pile spécifique le long de serial : capturez-le et déposez-le dans un conteneur ou sur le sol.
#
# Integer 1 - le client a accepté la demande de capture et de réinitialisation ; 0 - La demande n'a pas pu être complétée. Quand
# L'unité waitConfirmation=true nécessite en outre un changement observable
# conteneur/coordonnées ou réduire la pile d'origine. Ce n'est pas serial de la nouvelle pile ni un numéro
# transféré items. Le serveur peut refuser de fonctionner.

SUB Main()
    # loot - nom AddObject ; amount est absent et égal à 0, but - sac à dos.
    # Un élément/une pile est transféré, pas tous les éléments d'un type donné.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**Explication des paramètres et du déroulement:**

- loot - nom AddObject ; amount est absent et égal à 0, but - sac à dos.
- Un élément/une pile est transféré, pas tous les éléments d'un type donné.

### Une partie de la pile vers un emplacement spécifique du coffre

```vb
# Une partie de la pile vers un emplacement spécifique du coffre
#
# Transfère un objet/une pile spécifique le long de serial : capturez-le et déposez-le dans un conteneur ou sur le sol.
#
# Integer 1 - le client a accepté la demande de capture et de réinitialisation ; 0 - La demande n'a pas pu être complétée. Quand
# L'unité waitConfirmation=true nécessite en outre un changement observable
# conteneur/coordonnées ou réduire la pile d'origine. Ce n'est pas serial de la nouvelle pile ni un numéro
# transféré items. Le serveur peut refuser de fonctionner.

SUB Main()
    # amount=10 unités d'une pile, chest - nom du conteneur, x/y=60/70 à l'intérieur d'une gump, z=0.
    # La quantité n'a pas la valeur « dix piles » adoptée par MassMove.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**Explication des paramètres et du déroulement:**

- amount=10 unités d'une pile, chest - nom du conteneur, x/y=60/70 à l'intérieur d'une gump, z=0.
- La quantité n'a pas la valeur « dix piles » adoptée par MassMove.

### Le sol sous le personnage

```vb
# Le sol sous le personnage
#
# Transfère un objet/une pile spécifique le long de serial : capturez-le et déposez-le dans un conteneur ou sur le sol.
#
# Integer 1 - le client a accepté la demande de capture et de réinitialisation ; 0 - La demande n'a pas pu être complétée. Quand
# L'unité waitConfirmation=true nécessite en outre un changement observable
# conteneur/coordonnées ou réduire la pile d'origine. Ce n'est pas serial de la nouvelle pile ni un numéro
# transféré items. Le serveur peut refuser de fonctionner.

SUB Main()
    # ground choisit clairement la terre ; Les X/Y/Z manquants sont tirés du personnage.
    # Pour un autre point, passez ses coordonnées mondiales, en tenant compte de la portée et de DropCheckCoord.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**Explication des paramètres et du déroulement:**

- ground choisit clairement la terre ; Les X/Y/Z manquants sont tirés du personnage.
- Pour un autre point, passez ses coordonnées mondiales, en tenant compte de la portée et de DropCheckCoord.

### Du coffre au sol à côté du personnage

```vb
# Du coffre au sol à côté du personnage
#
# Transfère un objet/une pile spécifique le long de serial : capturez-le et déposez-le dans un conteneur ou sur le sol.
#
# Integer 1 - le client a accepté la demande de capture et de réinitialisation ; 0 - La demande n'a pas pu être complétée. Quand
# L'unité waitConfirmation=true nécessite en outre un changement observable
# conteneur/coordonnées ou réduire la pile d'origine. Ce n'est pas serial de la nouvelle pile ni un numéro
# transféré items. Le serveur peut refuser de fonctionner.

SUB Main()
    # ground_item - serial enregistré de l'élément sélectionné dans un coffre ouvert. Coffre original
    # n’est pas transmis en tant que paramètre distinct. amount=0 prend la totalité de la pile ; par exemple, 10 prendra jusqu'à dix
    # unités de cette pile.
    # ground choisit clairement la terre. x/y - coordonnées absolues de cellule par cellule le long de X à partir de
    # caractère; z est tiré du personnage et convient si la surface adjacente est à la même hauteur. Sur
    # escaliers, table ou autre sol, définissez le Z réel de la surface souhaitée.
    # sent=1 signifie l'envoi d'une requête par le client ; sans le huitième paramètre, la confirmation du serveur n'est pas possible
    # attendu. La valeur 0 signifie que la demande a échoué. Il s'agit d'une vérification de 1/0, donc
    # valide sent = TRUE et sent = FALSE.
    # A remettre directement sous vos pieds, UO.MoveItem('ground_item', 0, 'ground') suffit : tout
    # trois coordonnées seront extraites du personnage. Pour placer à l'intérieur d'un coffre, au lieu de ground, précisez
    # serial/nom du coffre et coordonnées du gump.

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ground_item - serial enregistré de l'élément sélectionné dans un coffre ouvert. Le coffre d'origine n'est pas transmis en tant que paramètre distinct. amount=0 prend la totalité de la pile ; par exemple, 10 prendra jusqu'à dix unités de cette pile.
- ground choisit clairement la terre. x/y - la cellule absolue coordonne une cellule le long de X à partir du caractère ; z est tiré du personnage et convient si la surface adjacente est à la même hauteur. Sur un escalier, une table ou un autre sol, réglez le Z réel de la surface souhaitée.
- sent=1 signifie l'envoi d'une requête par le client ; sans le huitième paramètre, la confirmation du serveur n'est pas attendue. La valeur 0 signifie que la demande a échoué. Il s'agit d'un contrôle 1/0, donc sent = TRUE et sent = FALSE sont valides.
- Pour tomber directement à vos pieds, UO.MoveItem('ground_item', 0, 'ground') suffit : les trois coordonnées seront tirées du personnage. Pour le placer à l'intérieur d'un coffre, au lieu de ground, précisez serial/le nom du coffre et les coordonnées de son gump.

### Demander une confirmation observable

```vb
# Demander une confirmation observable
#
# Transfère un objet/une pile spécifique le long de serial : capturez-le et déposez-le dans un conteneur ou sur le sol.
#
# Integer 1 - le client a accepté la demande de capture et de réinitialisation ; 0 - La demande n'a pas pu être complétée. Quand
# L'unité waitConfirmation=true nécessite en outre un changement observable
# conteneur/coordonnées ou réduire la pile d'origine. Ce n'est pas serial de la nouvelle pile ni un numéro
# transféré items. Le serveur peut refuser de fonctionner.

SUB Main()
    # timeout=1500 ms est utilisé car waitConfirmation=TRUE. x/y=-1 - placement automatique.
    # 0 peut signifier qu'une demande déjà envoyée a expiré. Ne répétez pas le transfert aveuglément ; d'abord
    # vérifier l'état actuel de l'article.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- timeout=1500 ms est utilisé car waitConfirmation=TRUE. x/y=-1 - placement automatique.
- 0 peut signifier qu'une demande déjà envoyée a expiré. Ne répétez pas le transfert aveuglément ; Veuillez d'abord vérifier l'état actuel de l'article.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
