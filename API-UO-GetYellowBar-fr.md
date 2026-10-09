# UO.GetYellowBar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie le drapeau jaune de la barre de santé mobile.

## Syntaxe exacte

```text
UO.GetYellowBar(id:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `MobID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.

## Retour

Integer 1 - mobile chargé possède l'attribut IsYellowHits. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit d'un indicateur serveur/compatible, pas d'une couleur de thème IDE ou d'une quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Il s'agit d'un indicateur serveur/compatible, et non d'une couleur de thème IDE ou d'une quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetYellowBar

Vérifie le drapeau jaune de la barre de santé mobile.

Formulaires enregistrés :
```text
UO.GetYellowBar(id:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetYellowBar`.

#### 2. GetYellowBar

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetYellowBar`.

Integer 1 - mobile chargé possède l'attribut IsYellowHits. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit d'un indicateur serveur/compatible, pas d'une couleur de thème IDE ou d'une quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie le drapeau jaune de la barre de santé mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsYellowHits. Integer 0 - aucun signe,
# l'objet n'est pas mobile, inconnu ou supprimé. Ceci est un indicateur serveur/compatible, pas une couleur
# sujets IDE et non quantité HP. L'absence de flag ne prouve pas la vulnérabilité : le serveur peut
# désigner la protection différemment.

SUB Main()
    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    # Il s'agit d'un indicateur serveur/compatible, et non d'une couleur de thème IDE ou d'une quantité HP. Pas de drapeau
    # prouve la vulnérabilité : le serveur peut indiquer la protection différemment.

    VAR state = UO.GetYellowBar('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**Explication des paramètres et du déroulement:**

- L’argument self choisit clairement son caractère. state-uniquement 1/0.
- Il s'agit d'un indicateur serveur/compatible, et non d'une couleur de thème IDE ou d'une quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

### Vérifiez le mobile sélectionné

```vb
# Vérifiez le mobile sélectionné
#
# Vérifie le drapeau jaune de la barre de santé mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsYellowHits. Integer 0 - aucun signe,
# l'objet n'est pas mobile, inconnu ou supprimé. Ceci est un indicateur serveur/compatible, pas une couleur
# sujets IDE et non quantité HP. L'absence de flag ne prouve pas la vulnérabilité : le serveur peut
# désigner la protection différemment.

SUB Main()
    # IsNpc exclut l'élément et l'objet inconnu. target enregistre un serial, pas un lien en direct
    # au changement lasttarget.
    # Le résultat fait référence au champ IsYellowHits. Les données ne sont mises à jour qu'après réception
    # état correspondant par le client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetYellowBar(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
- Le résultat fait référence au champ IsYellowHits. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

### Comparez l'état avant et après la pause

```vb
# Comparez l'état avant et après la pause
#
# Vérifie le drapeau jaune de la barre de santé mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsYellowHits. Integer 0 - aucun signe,
# l'objet n'est pas mobile, inconnu ou supprimé. Ceci est un indicateur serveur/compatible, pas une couleur
# sujets IDE et non quantité HP. L'absence de flag ne prouve pas la vulnérabilité : le serveur peut
# désigner la protection différemment.

SUB Main()
    # WAIT(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
    # Deux photographies sont comparées. Des changements intermédiaires peuvent être manqués et ce n'est pas continu
    # abonnement aux événements du serveur.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetYellowBar(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetYellowBar(target)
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

[ru](API-UO-GetYellowBar) · [en](API-UO-GetYellowBar-en) · [uk](API-UO-GetYellowBar-uk) · [de](API-UO-GetYellowBar-de) · [fr](API-UO-GetYellowBar-fr) · [it](API-UO-GetYellowBar-it) · [es](API-UO-GetYellowBar-es) · [zh-tw](API-UO-GetYellowBar-zh-tw) · [ja](API-UO-GetYellowBar-ja) · [ko](API-UO-GetYellowBar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
