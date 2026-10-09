# UO.CanChangeName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie le signe connu du client concernant la capacité de renommer mobile.

## Syntaxe exacte

```text
UO.CanChangeName(id:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `MobID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.

## Retour

Integer 1 - mobile chargé possède l'attribut IsRenamable. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. CanChangeName

Vérifie le signe connu du client concernant la capacité de renommer mobile. A ce stade, les `CanChangeName` sont appelés. Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement. Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer. Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

```csharp
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CanChangeName`.

#### 2. CanChangeName

La méthode `CanChangeName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CanChangeName`.

Résultat de la commande externe : Integer 1 - mobile chargé possède l'attribut IsRenamable. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie le signe connu du client concernant la capacité de renommer mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsRenamable. Integer 0 - l'attribut est manquant,
# l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit de la dernière autorisation du
# serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne
# garantit pas qu'une requête ultérieure sera acceptée par le serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    # Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La
    # commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par
    # le serveur.

    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    VAR state = UO.CanChangeName('self')
    IF state THEN
        UO.Print('Rename permission flag is present')
    ELSE
        UO.Print('Rename permission flag is absent')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L’argument self choisit clairement son caractère. state-uniquement 1/0.
- Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

### Vérifiez le mobile sélectionné

```vb
# Vérifiez le mobile sélectionné
#
# Vérifie le signe connu du client concernant la capacité de renommer mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsRenamable. Integer 0 - l'attribut est manquant,
# l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit de la dernière autorisation du
# serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne
# garantit pas qu'une requête ultérieure sera acceptée par le serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en
    # direct vers un lasttarget changeant.
    # Le résultat fait référence au champ IsRenamable. Les données ne sont mises à jour qu'une fois
    # que le client a reçu l'état approprié.

    # IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.CanChangeName(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
- Le résultat fait référence au champ IsRenamable. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

### Comparez l'état avant et après la pause

```vb
# Comparez l'état avant et après la pause
#
# Vérifie le signe connu du client concernant la capacité de renommer mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsRenamable. Integer 0 - l'attribut est manquant,
# l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit de la dernière autorisation du
# serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne
# garantit pas qu'une requête ultérieure sera acceptée par le serveur.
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
        VAR before = UO.CanChangeName(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.CanChangeName(target)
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

[ru](API-UO-CanChangeName) · [en](API-UO-CanChangeName-en) · [uk](API-UO-CanChangeName-uk) · [de](API-UO-CanChangeName-de) · [fr](API-UO-CanChangeName-fr) · [it](API-UO-CanChangeName-it) · [es](API-UO-CanChangeName-es) · [zh-tw](API-UO-CanChangeName-zh-tw) · [ja](API-UO-CanChangeName-ja) · [ko](API-UO-CanChangeName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
