# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le numéro de l’alternative au modèle de recherche correspondant.

## Syntaxe exacte

```text
UO.FoundedParamId() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer - index de 0 dans la liste des alternatives non vides via | : success|failed donne 0 pour success et 1 pour failed. S'il existe plusieurs alternatives appropriées, la première du modèle est retenue. Sans correspondance ou après Journal direct également 0. Ce n'est pas le serial de l'auteur, ni le numéro de ligne, ni le type du message.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Vérifiez d’abord le résultat de la recherche > 0. La valeur 0 en elle-même ne confirme pas le succès. Les espaces de bord et les alternatives vides sont supprimés avant la numérotation.
- Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . Dans cette adaptation, ID signifie alternative, les champs auteur et type sont disponibles séparément via LineID/LineMsgType.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie le numéro de l’alternative au modèle de recherche correspondant. Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection. Vérifiez d’abord le résultat de la recherche > 0. La valeur 0 en elle-même ne confirme pas le succès. Les espaces de bord et les alternatives vides sont supprimés avant la numérotation. Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . Dans cette adaptation, ID signifie alternative, les champs auteur et type sont disponibles séparément via LineID/LineMsgType.

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : Integer - index de 0 dans la liste des alternatives non vides via | : success|failed donne 0 pour success et 1 pour failed. S'il existe plusieurs alternatives appropriées, la première du modèle est retenue. Sans correspondance ou après Journal direct également 0. Ce n'est pas le serial de l'auteur, ni le numéro de ligne, ni le type du message.


## Exemples

### Deux résultats

```vb
# Deux résultats
#
# Renvoie le numéro de l’alternative au modèle de recherche correspondant.
#
# Integer - index de 0 dans la liste des alternatives non vides via | : success|failed donne 0
# pour success et 1 pour failed. S'il existe plusieurs alternatives appropriées, la première du
# modèle est retenue. Sans correspondance ou après Journal direct également 0. Ce n'est pas le
# serial de l'auteur, ni le numéro de ligne, ni le type du message.

SUB Main()
    # success est une alternative à 0, failed est une alternative à 1. Le succès de la recherche est
    # vérifié séparément.
    # Il s'agit d'une analyse de texte et non d'une confirmation d'une opération de jeu par le
    # serveur.

    # success est une alternative à 0, failed est une alternative à 1. Le succès de la recherche est vérifié séparément.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- success est une alternative à 0, failed est une alternative à 1. Le succès de la recherche est vérifié séparément.
- Il s'agit d'une analyse de texte et non d'une confirmation d'une opération de jeu par le serveur.

### Trois sélections sans étui

```vb
# Trois sélections sans étui
#
# Renvoie le numéro de l’alternative au modèle de recherche correspondant.
#
# Integer - index de 0 dans la liste des alternatives non vides via | : success|failed donne 0
# pour success et 1 pour failed. S'il existe plusieurs alternatives appropriées, la première du
# modèle est retenue. Sans correspondance ou après Journal direct également 0. Ce n'est pas le
# serial de l'auteur, ni le numéro de ligne, ni le type du message.

SUB Main()
    # -1 désactive le registre. Les résultats 0, 1, 2 correspondent à l'ordre des alternatives.
    # Si la chaîne contient plusieurs options, le premier modèle correspondant dans l'ordre est
    # renvoyé.

    # -1 désactive le registre. Les résultats 0, 1, 2 correspondent à l'ordre des alternatives.
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- -1 désactive le registre. Les résultats 0, 1, 2 correspondent à l'ordre des alternatives.
- Si la chaîne contient plusieurs options, le premier modèle correspondant dans l'ordre est renvoyé.

### Enregistrez le résultat avant de lire une autre ligne

```vb
# Enregistrez le résultat avant de lire une autre ligne
#
# Renvoie le numéro de l’alternative au modèle de recherche correspondant.
#
# Integer - index de 0 dans la liste des alternatives non vides via | : success|failed donne 0
# pour success et 1 pour failed. S'il existe plusieurs alternatives appropriées, la première du
# modèle est retenue. Sans correspondance ou après Journal direct également 0. Ce n'est pas le
# serial de l'auteur, ni le numéro de ligne, ni le type du message.

SUB Main()
    # Journal(0) inverse la sélection et réinitialise les alternatives ID, de sorte que outcome est
    # stocké à l'avance.
    # Le nouvel appel getter après Journal ne décrit plus le modèle précédent.

    # Journal(0) inverse la sélection et réinitialise les alternatives ID, de sorte que outcome est stocké à l'avance.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Journal(0) inverse la sélection et réinitialise les alternatives ID, de sorte que outcome est stocké à l'avance.
- Le nouvel appel getter après Journal ne décrit plus le modèle précédent.

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
