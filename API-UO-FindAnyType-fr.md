# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche le mobile chargé le plus proche avec l'un des corps graphic donnés. Utilisé pour rechercher un type spécifique de créature. Cette équipe ne recherche pas d'objets dans le coffre ou au sol : elle a besoin de FindType/FindList.

## Syntaxe exacte

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## Paramètres

- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 quitte la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `type` — Corps Graphic mobile, pas serial et non article graphic. Numéro 0..65534 ou chaîne hex, par exemple 0x003B. Plusieurs valeurs sont combinées sous forme de OR : le nombre 5, la chaîne "5|6" ou un tableau plat de nombres/chaînes numériques. Vous pouvez mélanger des tableaux plats et des arguments individuels. L'ordre des valeurs ne donne pas de priorité. Les jetons non numériques sont exclus ; un masque complètement erroné ne trouve rien. Les tableaux imbriqués ne sont pas des nombres et sont ignorés en tant qu'éléments non valides ; les masques multidimensionnels ne sont pas pris en charge.
- `type2` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type3` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type4` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type5` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type6` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type7` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type8` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type9` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type10` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type11` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type12` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type13` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type14` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type15` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type16` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type17` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type18` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type19` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type20` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type21` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type22` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type23` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type24` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type25` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type26` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type27` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type28` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type29` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type30` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.
- `type31` — Masque supplémentaire en option type ; mêmes formes que type. Se combine avec les précédents via OR, ne définit pas de rayon séparé, hue, Z ou de priorité.

## Retour

Integer - serial du mobile ou 0 sélectionné, s'il n'y en a pas. Il s'agit de ID, et non de graphic/type, du nombre d'objets trouvés ou de TRUE/FALSE : utilisez IF found <> 0 THEN, et non found = TRUE. Une fois trouvé, ID peut être transmis à UO.AddObject, UO.Attack ou UO.Follow, mais chaque action de jeu est appelée séparément.

## Comportement

- La recherche lit uniquement mobiles déjà téléchargé par le client ; les enregistrements détruits et Ignore sont exclus. L'appel lui-même n'ouvre pas target, n'attaque pas, ne va pas vers la cible et ne demande pas d'objets distants au serveur.
- La distance est géométrique max(abs(dx),abs(dy)), et non la longueur de l'itinéraire. La proximité ne garantit pas l'absence de mur ni l'accessibilité d'un autre étage. La condition peut changer au retour.
- La vie, la furtivité et la ligne de vue ne sont pas automatiquement vérifiées. S'ils sont importants, utilisez GetMobiles avec aliveOnly/visibleOnly ou vos propres chèques. Le statut Enemy d'un serveur ne rend aucun NPC éligible.
- Ne modifie pas FindItem, FindCount ou GetFoundItems. Ces champs peuvent contenir les résultats d'une autre commande précédente : utilisez directement le ID renvoyé.
- Des arguments 2 aux arguments 32 : distance et aux masques 31 type. Un tableau plat vous permet de transmettre plus de valeurs. Chaque valeur suivante après type est toujours body/type, et non hue ou notoriety.
- Cette équipe n'a pas de filtre Z, notoriety, de race de joueur ou de classe vestimentaire. Self n'est PAS exclu : si votre propre graphic est inclus dans le masque et que self n'est pas dans Ignore, vous pouvez obtenir votre propre serial à une distance de 0.
- Sélectionne le plus proche ; la même distance est autorisée par le plus petit serial. -1/any/0xFFFF/un masque vide sans types concrets donne 0 : La commande nécessite au moins un type explicite. Le type proche du spécifique wildcard est ignoré.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. RegisterCompactSearchApi

Enregistre le nombre exact d'arguments et de noms de paramètres.

Les options ne deviennent pas des options pour une autre commande portant un nom similaire.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

Prépare le masque de requête et les contraintes.

Renvoie le premier serial ou Integer 0 correspondant.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

Convertit les scalaires et les éléments de masque plat en un ensemble d'entiers.

Un masque complètement erroné reçoit un marqueur de non-correspondance ; le tableau imbriqué ne devient pas 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Développe les masques plats individuels en un seul tableau de valeurs.

Ne construit pas les paires body/hue ; le nombre d'arguments est limité par l'enregistrement.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

Renvoie serial du mobiles non supprimé chargé, y compris self.

FindAnyType vérifie Ignore, rayon et graphic, puis trie par distance et serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

Les exemples montrent des procédures prêtes à l'emploi et des fonctions complètes définies par l'utilisateur ; Les méthodes internes C# ne sont pas appelées séparément de BASIC.


## Exemples

### Enregistrez la créature la plus proche du type souhaité

```vb
SUB Main()
    # Remplacez 0x003B par graphic sur le corps de créature de votre serveur.
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x003B - body, pas ID. Renvoie creature - ID du mobile spécifique trouvé. L'équipe ne vérifie pas Z, sa santé ou son agressivité.

### Tableau de vues et vue supplémentaire

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # Protection contre votre propre ID si le masque est changé ultérieurement.
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- bodies et 0x000C séparés sont combinés. Si self est trouvé, cet exemple ignorera simplement l'action ; il ne cherche pas le prochain candidat. Pour exclure self dans la requête elle-même, utilisez le filtre GetMobiles correspondant.

### Renvoie la distance à la vue souhaitée la plus proche

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1 est ici une aide et n'est pas un retour de FindAnyType.
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- body - graphic, radius - limite de recherche X/Y. L'assistant renvoie la distance ou son propre code -1 ; UO.FindAnyType lui-même renvoie serial ou 0.

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
