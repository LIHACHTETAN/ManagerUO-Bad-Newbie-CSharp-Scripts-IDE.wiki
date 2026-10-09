# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

## Syntaxe exacte

```text
UO.JournalSerial(index:Integer) -> String
```

## Paramètres

- `index` — Obligatoire Integer est l'index actuel : 0 signifie la ligne la plus récente, 1 signifie la précédente. Les index sont décalés lorsque les messages arrivent. Il ne s'agit pas d'un serial, ni d'une variante ID du modèle, ni d'un résultat positif de InJournal.

## Retour

String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.

## Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.
- Famille Basic Journal : https://forum.yoko.com.ua/viewtopic.php?p=27633 . La marque de la milliseconde est une adaptation à Now() de ce runtime.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. JournalSerial

Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

Formulaires enregistrés :
```text
UO.JournalSerial(index:Integer) -> String
```

Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

Fragment testé C# :
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `JournalSerial`.

#### 2. JournalSerial

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Famille Basic Journal : https://forum.yoko.com.ua/viewtopic.php?p=27633. La marque de la milliseconde est une adaptation à Now() de ce runtime.

Fragment vérifié C# :
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `JournalSerial`.

String - serial par l'auteur sous le nom de 0x00001234 ; si l'index 0x00000000 est incorrect.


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

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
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

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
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
    # Pour relire la ligne actuelle 0, appelez à nouveau la commande ; ça pourrait déjà être quelqu'un d'autre
    # enregistrer.

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
