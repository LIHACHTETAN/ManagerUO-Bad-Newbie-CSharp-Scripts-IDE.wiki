# UO.GetRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie le drapeau d'exécution dans la dernière direction connue mobile.

## Syntaxe exacte

```text
UO.GetRun() -> Integer
UO.GetRun(id:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucun nouveau target. GetRun a également un formulaire GetRun() pour self.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucun nouveau target. GetRun a également un formulaire GetRun() pour self.
- `MobID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucun nouveau target. GetRun a également un formulaire GetRun() pour self.

## Retour

Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetRun

Vérifie le drapeau d'exécution dans la dernière direction connue mobile. A ce stade, les `GetRun` sont appelés. Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement. Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

```csharp
public int GetRun() => bridge.GetRun(bridge.Self);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetRun`.

#### 2. GetRun

La méthode `GetRun` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetRun` sont appelés.

```csharp
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetRun`.

#### 3. GetRun

La méthode `GetRun` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetRun`.

Résultat de la commande externe : Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().


## Exemples

### Vérifiez votre propre état

```vb
# Vérifiez votre propre état
#
# Vérifie le drapeau d'exécution dans la dernière direction connue mobile.
#
# Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - l'attribut est
# manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut
# être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou
# du nombre de pas restants. Pour déplacer self, utilisez également Moving().
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    # Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité
    # du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez
    # également Moving().

    # L’argument self choisit clairement son caractère. state-uniquement 1/0.
    VAR state = UO.GetRun('self')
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
# Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - l'attribut est
# manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut
# être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou
# du nombre de pas restants. Pour déplacer self, utilisez également Moving().
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en
    # direct vers un lasttarget changeant.
    # Le résultat fait référence au champ Direction.Running. Les données ne sont mises à jour qu'une
    # fois que le client a reçu l'état approprié.

    # IsNpc exclut l'élément et l'objet inconnu. target stocke un serial, plutôt qu'un lien en direct vers un lasttarget changeant.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetRun(target)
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
# Integer 1 - mobile chargé possède l'attribut Direction.Running. Integer 0 - l'attribut est
# manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut
# être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou
# du nombre de pas restants. Pour déplacer self, utilisez également Moving().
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
        VAR before = UO.GetRun(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetRun(target)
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

[ru](API-UO-GetRun) · [en](API-UO-GetRun-en) · [uk](API-UO-GetRun-uk) · [de](API-UO-GetRun-de) · [fr](API-UO-GetRun-fr) · [it](API-UO-GetRun-it) · [es](API-UO-GetRun-es) · [zh-tw](API-UO-GetRun-zh-tw) · [ja](API-UO-GetRun-ja) · [ko](API-UO-GetRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
