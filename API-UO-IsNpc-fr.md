# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie si l'objet est mobile : NPC, un monstre ou un personnage joueur incluant self.

## Syntaxe exacte

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucun nouveau target. Seul IsNpc possède également un formulaire sans arguments enregistrés : self est utilisé.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucun nouveau target. Seul IsNpc possède également un formulaire sans arguments enregistrés : self est utilisé.

## Retour

Integer 1 - chargé, non supprimé mobile. Integer 0 est un élément inconnu de serial ou un objet distant. Le nom IsNPC ne signifie pas « personnage non-joueur uniquement » : votre propre personnage et les autres joueurs donnent également 1.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- IsNpc et IsNPC portent le même nom, sans tenir compte de la casse. Ce résultat ne peut pas distinguer de manière fiable le joueur de NPC ; les règles de cette distinction dépendent du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. IsNpc

Vérifie si l'objet est mobile : NPC, un monstre ou un personnage joueur incluant self.

Formulaires enregistrés :
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `IsNpc`.

#### 2. IsNpc

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `IsNpc`.

#### 3. IsNpc

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

IsNpc et IsNPC portent le même nom et ne sont pas sensibles à la casse. Ce résultat ne peut pas distinguer de manière fiable le joueur de NPC ; les règles de cette distinction dépendent du serveur.

Fragment testé C# :
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `IsNpc`.

#### 4. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

IsNpc et IsNPC portent le même nom et ne sont pas sensibles à la casse. Ce résultat ne peut pas distinguer de manière fiable le joueur de NPC ; les règles de cette distinction dépendent du serveur.

Fragment testé C# :
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 5. IsNpc

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

IsNpc et IsNPC portent le même nom et ne sont pas sensibles à la casse. Ce résultat ne peut pas distinguer de manière fiable le joueur de NPC ; les règles de cette distinction dépendent du serveur.

Fragment testé C# :
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsNpc`.

Integer 1 - chargé, non supprimé mobile. Integer 0 est un élément inconnu de serial ou un objet distant. Le nom IsNPC ne signifie pas « personnage non-joueur uniquement » : votre propre personnage et les autres joueurs donnent également 1.


## Exemples

### Vérifiez votre propre caractère

```vb
# Vérifiez votre propre caractère
#
# Vérifie si l'objet est mobile : NPC, un monstre ou un personnage joueur incluant self.
#
# Integer 1 - chargé, non supprimé mobile. Integer 0 - élément inconnu de serial ou
# objet distant. Le nom IsNPC ne signifie pas « personnage non-joueur uniquement » : son propre personnage
# et d'autres joueurs donnent également 1.

SUB Main()
    # Les parenthèses vides sélectionnent self. mobile est un caractère 1/0, et non un caractère serial.
    # Cette équipe n'exclut pas son caractère.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les parenthèses vides sélectionnent self. mobile est un caractère 1/0, et non un caractère serial.
- Cette équipe n'exclut pas son caractère.

### Distinguer mobile, un objet et une cible inconnue

```vb
# Distinguer mobile, un objet et une cible inconnue
#
# Vérifie si l'objet est mobile : NPC, un monstre ou un personnage joueur incluant self.
#
# Integer 1 - chargé, non supprimé mobile. Integer 0 - élément inconnu de serial ou
# objet distant. Le nom IsNPC ne signifie pas « personnage non-joueur uniquement » : son propre personnage
# et d'autres joueurs donnent également 1.

SUB Main()
    # lasttarget doit être sélectionné à l’avance. Exists sépare d'abord l'objet inconnu.
    # Le deuxième chèque obtient serial target. Cela ne classe pas le joueur comme un ennemi.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- lasttarget doit être sélectionné à l’avance. Exists sépare d'abord l'objet inconnu.
- Le deuxième chèque obtient serial target. Cela ne classe pas le joueur comme un ennemi.

### Lire uniquement les hits de mobile

```vb
# Lire uniquement les hits de mobile
#
# Vérifie si l'objet est mobile : NPC, un monstre ou un personnage joueur incluant self.
#
# Integer 1 - chargé, non supprimé mobile. Integer 0 - élément inconnu de serial ou
# objet distant. Le nom IsNPC ne signifie pas « personnage non-joueur uniquement » : son propre personnage
# et d'autres joueurs donnent également 1.

SUB Main()
    # Tout d'abord, le type d'objet est vérifié, puis les champs HP connus du client sont lus.
    # Les hits d'autres personnes peuvent être normalisés par le serveur. IsNpc ne demande pas le statut complet.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Tout d'abord, le type d'objet est vérifié, puis les champs HP connus du client sont lus.
- Les hits d'autres personnes peuvent être normalisés par le serveur. IsNpc ne demande pas le statut complet.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
