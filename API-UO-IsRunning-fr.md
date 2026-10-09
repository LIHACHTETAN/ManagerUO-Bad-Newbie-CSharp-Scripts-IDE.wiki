# UO.IsRunning

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie le drapeau d'exécution dans la dernière direction connue mobile.

## Syntaxe exacte

```text
UO.IsRunning(ObjID:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.
- `MobID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target. L'argument est requis; pour vous-même, transmettez self.

## Retour

Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie le drapeau d'exécution dans la dernière direction connue mobile.

Formulaires enregistrés :
```text
UO.IsRunning(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetRun

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetRun`.

Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie le drapeau d'exécution dans la dernière direction connue mobile.
#
# Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - signe
# manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau de la course peut
# sauvegarder après l'arrêt. Il ne s'agit pas d'une activité d'itinéraire, ni de vitesse ou de quantité.
# étapes restantes. Pour déplacer self, utilisez également Moving().

SUB Main()
    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    # Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas d'une activité de route, ni d'une vitesse
    # et non le nombre d'étapes restantes. Pour déplacer self, utilisez également Moving().

    VAR state = UO.IsRunning('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**Explication des paramètres et du déroulement:**

- L’argument self choisit clairement son caractère. state-uniquement 1/0.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

### Vérifiez le mobile sélectionné

```vb
# Vérifiez le mobile sélectionné
#
# Vérifie le drapeau d'exécution dans la dernière direction connue mobile.
#
# Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - signe
# manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau de la course peut
# sauvegarder après l'arrêt. Il ne s'agit pas d'une activité d'itinéraire, ni de vitesse ou de quantité.
# étapes restantes. Pour déplacer self, utilisez également Moving().

SUB Main()
    # IsNpc exclut l'élément et l'objet inconnu. target enregistre un serial, pas un lien en direct
    # au changement lasttarget.
    # Le résultat fait référence au champ Direction.Running. Les données ne sont mises à jour qu'après réception
    # état correspondant par le client.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsRunning(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
- Le résultat fait référence au champ Direction.Running. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

### Comparez l'état avant et après la pause

```vb
# Comparez l'état avant et après la pause
#
# Vérifie le drapeau d'exécution dans la dernière direction connue mobile.
#
# Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - signe
# manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau de la course peut
# sauvegarder après l'arrêt. Il ne s'agit pas d'une activité d'itinéraire, ni de vitesse ou de quantité.
# étapes restantes. Pour déplacer self, utilisez également Moving().

SUB Main()
    # WAIT(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
    # Deux photographies sont comparées. Des changements intermédiaires peuvent être manqués et ce n'est pas continu
    # abonnement aux événements du serveur.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsRunning(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsRunning(target)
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

[ru](API-UO-IsRunning) · [en](API-UO-IsRunning-en) · [uk](API-UO-IsRunning-uk) · [de](API-UO-IsRunning-de) · [fr](API-UO-IsRunning-fr) · [it](API-UO-IsRunning-it) · [es](API-UO-IsRunning-es) · [zh-tw](API-UO-IsRunning-zh-tw) · [ja](API-UO-IsRunning-ja) · [ko](API-UO-IsRunning-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
