# UO.GetJournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

## Syntaxe exacte

```text
UO.GetJournalSerial(index:Integer) -> String
```

## Paramètres

- `index` — Obligatoire Integer est l'index actuel : 0 signifie la ligne la plus récente, 1 signifie la précédente. Les index sont décalés lorsque les messages arrivent. Il ne s'agit pas d'un serial, ni d'une variante ID du modèle, ni d'un résultat positif de InJournal.

## Retour

String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.

## Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.
- Famille Basic Journal : https://forum.yoko.com.ua/viewtopic.php?p=27633 . La marque de la milliseconde est une adaptation à Now() de ce runtime.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. JournalSerial

Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée. A ce stade, les `JournalSerial` sont appelés. Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles. Famille Basic Journal : https://forum.yoko.com.ua/viewtopic.php?p=27633 . La marque de la milliseconde est une adaptation à Now() de ce runtime.

```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `JournalSerial`.

#### 2. JournalSerial

La méthode `JournalSerial` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `JournalSerial`.

Résultat de la commande externe : String - serial auteur comme 0x00001234 ; si l'index 0x00000000 est incorrect.


## Exemples

### Nouveau champ de saisie

```vb
# Nouveau champ de saisie
#
# Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.

SUB Main()
    # 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
    # String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.

    # 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.

### Champ du message précédent

```vb
# Champ du message précédent
#
# Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.

SUB Main()
    # 1 est la ligne précédente, et non serial=1.
    # L'entrée GetFoundedText/Line* sélectionnée par la recherche ne change pas.

    # 1 est la ligne précédente, et non serial=1.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalSerial(1)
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
# Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.

SUB Main()
    # value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
    # Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà
    # d'une autre entrée.

    # value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
    VAR value = UO.GetJournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

---

[ru](API-UO-GetJournalSerial) · [en](API-UO-GetJournalSerial-en) · [uk](API-UO-GetJournalSerial-uk) · [de](API-UO-GetJournalSerial-de) · [fr](API-UO-GetJournalSerial-fr) · [it](API-UO-GetJournalSerial-it) · [es](API-UO-GetJournalSerial-es) · [zh-tw](API-UO-GetJournalSerial-zh-tw) · [ja](API-UO-GetJournalSerial-ja) · [ko](API-UO-GetJournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
