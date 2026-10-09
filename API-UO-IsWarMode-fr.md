# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la position de combat de mobile.

## Syntaxe exacte

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `MobID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.

## Retour

Integer 1 - mobile chargé possède l'attribut InWarMode. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie la position de combat de mobile.

Formulaires enregistrés :
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. WarMode

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WarMode`.

#### 3. WarMode

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

Fragment testé C# :
```csharp
public int WarMode() => bridge.WarMode();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WarMode`.

#### 4. IsWarMode

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

Fragment testé C# :
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsWarMode`.

#### 5. WarMode

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

Fragment testé C# :
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WarMode`.

#### 6. WarMode

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

Fragment testé C# :
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WarMode`.

Integer 1 - mobile chargé possède l'attribut InWarMode. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie la position de combat de mobile.
#
# Integer 1 - mobile chargé possède l'attribut InWarMode. Integer 0 - aucun signe,
# l'objet n'est pas mobile, inconnu ou supprimé. Ne dit pas qui le personnage attaque ou
# active le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

SUB Main()
    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    # Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. Lire le mode de quelqu'un d'autre
    # limité par les données reçues du serveur.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L’argument self choisit clairement son caractère. state-uniquement 1/0.
- Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

### Vérifiez le mobile sélectionné

```vb
# Vérifiez le mobile sélectionné
#
# Vérifie la position de combat de mobile.
#
# Integer 1 - mobile chargé possède l'attribut InWarMode. Integer 0 - aucun signe,
# l'objet n'est pas mobile, inconnu ou supprimé. Ne dit pas qui le personnage attaque ou
# active le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

SUB Main()
    # IsNpc exclut l'élément et l'objet inconnu. target enregistre un serial, pas un lien en direct
    # au changement lasttarget.
    # Le résultat fait référence au champ InWarMode. Les données ne sont mises à jour qu'après réception
    # état correspondant par le client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
- Le résultat fait référence au champ InWarMode. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

### Comparez l'état avant et après la pause

```vb
# Comparez l'état avant et après la pause
#
# Vérifie la position de combat de mobile.
#
# Integer 1 - mobile chargé possède l'attribut InWarMode. Integer 0 - aucun signe,
# l'objet n'est pas mobile, inconnu ou supprimé. Ne dit pas qui le personnage attaque ou
# active le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

SUB Main()
    # WAIT(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
    # Deux photographies sont comparées. Des changements intermédiaires peuvent être manqués et ce n'est pas continu
    # abonnement aux événements du serveur.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

---

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
