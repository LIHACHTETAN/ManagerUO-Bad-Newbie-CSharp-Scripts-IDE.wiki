# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le champ timestamp de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

## Syntaxe exacte

```text
UO.JournalTimer(index:Integer) -> Integer
```

## Paramètres

- `index` — Obligatoire Integer est l'index actuel : 0 signifie la ligne la plus récente, 1 signifie la précédente. Les index sont décalés lorsque les messages arrivent. Il ne s'agit pas d'un serial, ni d'une variante ID du modèle, ni d'un résultat positif de InJournal.

## Retour

Integer - label d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). 0 pour l'enregistrement avant de démarrer runtime ; -1 pour index/heure non valide. Ce n’est pas l’âge de l’enregistrement ni les dixièmes de seconde UO.Timer().

## Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.
- Famille Basic Journal : https://forum.yoko.com.ua/viewtopic.php?p=27633 . La marque de la milliseconde est une adaptation à Now() de ce runtime.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. JournalTimer

Lit le champ timestamp de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

Formulaires enregistrés :
```text
UO.JournalTimer(index:Integer) -> Integer
```

Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

Fragment testé C# :
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `JournalTimer`.

Integer - label d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). 0 pour l'enregistrement avant de démarrer runtime ; -1 pour index/heure non valide. Ce n’est pas l’âge de l’enregistrement ni les dixièmes de seconde UO.Timer().


## Exemples

### Nouveau champ de saisie

```vb
# Nouveau champ de saisie
#
# Lit le champ timestamp de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# Integer - label d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). 0 pour enregistrer jusqu'à
# lancez runtime ; -1 pour index/heure non valide. Ce n'est pas l'âge de l'enregistrement ni les dixièmes de secondes
# UO.Timer().

SUB Main()
    # 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
    # Integer - label d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). 0 pour enregistrer jusqu'à
    # lancez runtime ; -1 pour index/heure non valide. Ce n'est pas l'âge de l'enregistrement ni les dixièmes de secondes
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- Integer - label d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). 0 pour l'enregistrement avant de démarrer runtime ; -1 pour index/heure non valide. Ce n’est pas l’âge de l’enregistrement ni les dixièmes de seconde UO.Timer().

### Champ du message précédent

```vb
# Champ du message précédent
#
# Lit le champ timestamp de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# Integer - label d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). 0 pour enregistrer jusqu'à
# lancez runtime ; -1 pour index/heure non valide. Ce n'est pas l'âge de l'enregistrement ni les dixièmes de secondes
# UO.Timer().

SUB Main()
    # 1 est la ligne précédente, et non serial=1.
    # L'entrée GetFoundedText/Line* sélectionnée par la recherche ne change pas.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 est la ligne précédente, et non serial=1.
- L'entrée GetFoundedText/Line* sélectionnée par la recherche ne change pas.

### Enregistrer la valeur avant la prochaine action

```vb
# Enregistrer la valeur avant la prochaine action
#
# Lit le champ timestamp de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# Integer - label d'enregistrement en millisecondes à partir du début de runtime, compatible avec Now(). 0 pour enregistrer jusqu'à
# lancez runtime ; -1 pour index/heure non valide. Ce n'est pas l'âge de l'enregistrement ni les dixièmes de secondes
# UO.Timer().

SUB Main()
    # value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
    # Pour relire la ligne actuelle 0, appelez à nouveau la commande ; ça pourrait déjà être quelqu'un d'autre
    # enregistrer.

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
