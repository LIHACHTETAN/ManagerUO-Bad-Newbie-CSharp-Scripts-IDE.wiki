# UO.GetLocked

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la paralysie de mobile.

## Syntaxe exacte

```text
UO.GetLocked(id:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `MobID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.

## Retour

Integer 1 - mobile chargé possède l'attribut IsParalyzed. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de bouger. Le même indicateur est lu comme dans Paralyzed.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de bouger. Le même indicateur est lu que pour Paralyzed.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetLocked

Vérifie la paralysie mobile. A ce stade, les `GetLocked` sont appelés. Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement. Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer. Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de bouger. Le même indicateur est lu que pour Paralyzed.

```csharp
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetLocked`.

#### 2. GetLocked

La méthode `GetLocked` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLocked`.

Résultat de la commande externe : Integer 1 - mobile chargé possède l'attribut IsParalyzed. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de bouger. Le même indicateur est lu comme dans Paralyzed.


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie la paralysie de mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsParalyzed. Integer 0 - l'attribut est manquant,
# l'objet n'est pas mobile, inconnu ou supprimé. Malgré le nom Locked, il ne s'agit pas d'un
# verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de
# bouger. Le même indicateur est lu comme dans Paralyzed.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    # Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une
    # quelconque raison expliquant l'incapacité de bouger. Le même indicateur est lu que pour
    # Paralyzed.

    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    VAR state = UO.GetLocked('self')
    VAR paralyzed = UO.Paralyzed()
    UO.Print('GetLocked: ' + STR(state))
    UO.Print('Paralyzed: ' + STR(paralyzed))
END SUB
```

**Explication des paramètres et du déroulement:**

- L’argument self choisit clairement son caractère. state-uniquement 1/0.
- Malgré le nom Locked, il ne s'agit pas d'un verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de bouger. Le même indicateur est lu que pour Paralyzed.

### Vérifiez le mobile sélectionné

```vb
# Vérifiez le mobile sélectionné
#
# Vérifie la paralysie de mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsParalyzed. Integer 0 - l'attribut est manquant,
# l'objet n'est pas mobile, inconnu ou supprimé. Malgré le nom Locked, il ne s'agit pas d'un
# verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de
# bouger. Le même indicateur est lu comme dans Paralyzed.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en
    # direct vers un lasttarget changeant.
    # Le résultat fait référence au champ IsParalyzed. Les données ne sont mises à jour qu'une fois
    # que le client a reçu l'état approprié.

    # IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetLocked(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
- Le résultat fait référence au champ IsParalyzed. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

### Comparez l'état avant et après la pause

```vb
# Comparez l'état avant et après la pause
#
# Vérifie la paralysie de mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsParalyzed. Integer 0 - l'attribut est manquant,
# l'objet n'est pas mobile, inconnu ou supprimé. Malgré le nom Locked, il ne s'agit pas d'un
# verrou de poitrine, d'un objet sécurisé ou d'une quelconque raison expliquant l'incapacité de
# bouger. Le même indicateur est lu comme dans Paralyzed.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # WAIT(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe
    # toujours.
    # Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et
    # il ne s'agit pas d'un abonnement continu aux événements du serveur.

    # WAIT(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetLocked(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetLocked(target)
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

[ru](API-UO-GetLocked) · [en](API-UO-GetLocked-en) · [uk](API-UO-GetLocked-uk) · [de](API-UO-GetLocked-de) · [fr](API-UO-GetLocked-fr) · [it](API-UO-GetLocked-it) · [es](API-UO-GetLocked-es) · [zh-tw](API-UO-GetLocked-zh-tw) · [ja](API-UO-GetLocked-ja) · [ko](API-UO-GetLocked-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
