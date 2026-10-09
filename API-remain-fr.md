# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie une action stockée par l'enregistreur SetRec pour UseRec.

## Syntaxe exacte

```text
remain() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer Boolean : 1 - la chaîne d'action enregistrée n'est pas vide, 0 - il n'y a aucun enregistrement. Il ne s'agit pas du compteur de file d'attente, du nombre de lectures restantes ou du temps. L'appel de UseRec ne consomme pas d'enregistrement : après l'appel de remain, 1 reste.

## Comportement

- SetRec efface l'entrée précédente et active la capture de la prochaine commande legacy prise en charge. Après une capture, l'enregistrement est désactivé ; Le nom et les arguments saisis de l'action sont conservés.
- remain lit uniquement la présence d'un enregistrement. Il n'y a pas de nom distinct UO.Remain dans le répertoire : appelez remain().

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Remain

Vérifie une action stockée par l'enregistreur SetRec pour UseRec. SetRec efface l'entrée précédente et active la capture de la prochaine commande legacy prise en charge. Après une capture, l'enregistrement est désactivé ; Le nom et les arguments saisis de l'action sont conservés. remain lit uniquement la présence d'un enregistrement. Il n'y a pas de nom distinct UO.Remain dans le répertoire : appelez remain().

```csharp
public int Remain() => UO.RecordedActionRemain();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Remain`.

Résultat de la commande externe : Integer Boolean : 1 - la ligne d'action enregistrée n'est pas vide, 0 - il n'y a aucun enregistrement. Il ne s'agit pas du compteur de file d'attente, du nombre de lectures restantes ou du temps. L'appel de UseRec ne consomme pas d'enregistrement : après l'appel de remain, 1 reste.


## Exemples

### Voir la disponibilité

```vb
# Voir la disponibilité
#
# Vérifie une action stockée par l'enregistreur SetRec pour UseRec.
#
# Integer Boolean : 1 - la chaîne d'action enregistrée n'est pas vide, 0 - il n'y a aucun
# enregistrement. Il ne s'agit pas du compteur de file d'attente, du nombre de lectures
# restantes ou du temps. L'appel de UseRec ne consomme pas d'enregistrement : après l'appel de
# remain, 1 reste.

SUB Main()
    # Il n’y a pas d’arguments ; l'action enregistrée de ce runtime est vérifiée.
    # 1 signifie un enregistrement non vide, 0 signifie son absence.

    # Il n’y a pas d’arguments ; l'action enregistrée de ce runtime est vérifiée.
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; l'action enregistrée de ce runtime est vérifiée.
- 1 signifie un enregistrement non vide, 0 signifie son absence.

### Enregistrer et répéter le paramètre de nom d'objet local

```vb
# Enregistrer et répéter le paramètre de nom d'objet local
#
# Vérifie une action stockée par l'enregistreur SetRec pour UseRec.
#
# Integer Boolean : 1 - la chaîne d'action enregistrée n'est pas vide, 0 - il n'y a aucun
# enregistrement. Il ne s'agit pas du compteur de file d'attente, du nombre de lectures
# restantes ou du temps. L'appel de UseRec ne consomme pas d'enregistrement : après l'appel de
# remain, 1 reste.

SUB Main()
    # SetRec efface d'abord l'ancienne action. Le SetDefault suivant est enregistré sous le nom
    # saved_bag et l'argument backpack.
    # UseRec répète le SetDefault enregistré. L'enregistrement reste disponible ; Il ne s'agit pas
    # d'un transfert d'objets.

    # SetRec efface d'abord l'ancienne action. Le SetDefault suivant est enregistré sous le nom saved_bag et l'argument backpack.
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- SetRec efface d'abord l'ancienne action. Le SetDefault suivant est enregistré sous le nom saved_bag et l'argument backpack.
- UseRec répète le SetDefault enregistré. L'enregistrement reste disponible ; Il ne s'agit pas d'un transfert d'objets.

### Réinitialisez l'enregistrement et vérifiez l'état avant la capture

```vb
# Réinitialisez l'enregistrement et vérifiez l'état avant la capture
#
# Vérifie une action stockée par l'enregistreur SetRec pour UseRec.
#
# Integer Boolean : 1 - la chaîne d'action enregistrée n'est pas vide, 0 - il n'y a aucun
# enregistrement. Il ne s'agit pas du compteur de file d'attente, du nombre de lectures
# restantes ou du temps. L'appel de UseRec ne consomme pas d'enregistrement : après l'appel de
# remain, 1 reste.

SUB Main()
    # Immédiatement après SetRec, la ligne de saisie est vide.
    # available reçoit 0. L'enregistreur reste allumé jusqu'à la prochaine commande legacy
    # compatible ; La lecture de remain elle-même n'écrit rien.

    # Immédiatement après SetRec, la ligne de saisie est vide.
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**Explication des paramètres et du déroulement:**

- Immédiatement après SetRec, la ligne de saisie est vide.
- available reçoit 0. L'enregistreur reste allumé jusqu'à la prochaine commande legacy compatible ; La lecture de remain elle-même n'écrit rien.

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
