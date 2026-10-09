# UO.IsFemale

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie le signe du sexe féminin mobile.

## Syntaxe exacte

```text
UO.IsFemale(ObjID:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `MobID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.

## Retour

Integer 1 - mobile chargé possède l'attribut IsFemale. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie le trait de genre féminin mobile.

Formulaires enregistrés :
```text
UO.IsFemale(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsFemale

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsFemale`.

Integer 1 - mobile chargé possède l'attribut IsFemale. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie le signe du sexe féminin mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsFemale. Integer 0 - aucun signe, objet
# n'est pas mobile, inconnu ou supprimé. Ne détermine pas la race, le nom, l'âge ou le type de propriétaire
# objet.

SUB Main()
    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    # Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

    VAR state = UO.IsFemale('self')
    IF state THEN
        UO.Print('Female flag is set')
    ELSE
        UO.Print('Female flag is not set')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L’argument self choisit clairement son caractère. state-uniquement 1/0.
- Ne détermine pas la race, le nom, l'âge ou le type du propriétaire de l'objet.

### Vérifiez le mobile sélectionné

```vb
# Vérifiez le mobile sélectionné
#
# Vérifie le signe du sexe féminin mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsFemale. Integer 0 - aucun signe, objet
# n'est pas mobile, inconnu ou supprimé. Ne détermine pas la race, le nom, l'âge ou le type de propriétaire
# objet.

SUB Main()
    # IsNpc exclut l'élément et l'objet inconnu. target enregistre un serial, pas un lien en direct
    # au changement lasttarget.
    # Le résultat fait référence au champ IsFemale. Les données ne sont mises à jour qu'après réception
    # état correspondant par le client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsFemale(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
- Le résultat fait référence au champ IsFemale. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

### Comparez l'état avant et après la pause

```vb
# Comparez l'état avant et après la pause
#
# Vérifie le signe du sexe féminin mobile.
#
# Integer 1 - mobile chargé possède l'attribut IsFemale. Integer 0 - aucun signe, objet
# n'est pas mobile, inconnu ou supprimé. Ne détermine pas la race, le nom, l'âge ou le type de propriétaire
# objet.

SUB Main()
    # WAIT(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
    # Deux photographies sont comparées. Des changements intermédiaires peuvent être manqués et ce n'est pas continu
    # abonnement aux événements du serveur.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsFemale(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsFemale(target)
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

[ru](API-UO-IsFemale) · [en](API-UO-IsFemale-en) · [uk](API-UO-IsFemale-uk) · [de](API-UO-IsFemale-de) · [fr](API-UO-IsFemale-fr) · [it](API-UO-IsFemale-it) · [es](API-UO-IsFemale-es) · [zh-tw](API-UO-IsFemale-zh-tw) · [ja](API-UO-IsFemale-ja) · [ko](API-UO-IsFemale-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
