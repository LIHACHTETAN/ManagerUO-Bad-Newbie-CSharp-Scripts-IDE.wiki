# UO.JournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

## Syntaxe exacte

```text
UO.JournalColor(index:Integer) -> String
```

## Paramètres

- `index` — Obligatoire Integer est l'index actuel : 0 signifie la ligne la plus récente, 1 signifie la précédente. Les index sont décalés lorsque les messages arrivent. Il ne s'agit pas d'un serial, ni d'une variante ID du modèle, ni d'un résultat positif de InJournal.

## Retour

String - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

## Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.
- Famille Basic Journal : https://forum.yoko.com.ua/viewtopic.php?p=27633 . La marque de la milliseconde est une adaptation à Now() de ce runtime.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. JournalColor

Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

Formulaires enregistrés :
```text
UO.JournalColor(index:Integer) -> String
```

Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, commencez par Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

Fragment testé C# :
```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `JournalColor`.

#### 2. JournalColor

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Famille Basic Journal : https://forum.yoko.com.ua/viewtopic.php?p=27633. La marque de la milliseconde est une adaptation à Now() de ce runtime.

Fragment vérifié C# :
```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `JournalColor`.

String - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.


## Exemples

### Nouveau champ de saisie

```vb
# Nouveau champ de saisie
#
# Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# String - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

SUB Main()
    # 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
    # String - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- String - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

### Champ du message précédent

```vb
# Champ du message précédent
#
# Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# String - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

SUB Main()
    # 1 est la ligne précédente, et non serial=1.
    # L'entrée GetFoundedText/Line* sélectionnée par la recherche ne change pas.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalColor(1)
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
# Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.
#
# String - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

SUB Main()
    # value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
    # Pour relire la ligne actuelle 0, appelez à nouveau la commande ; ça pourrait déjà être quelqu'un d'autre
    # enregistrer.

    VAR value = UO.JournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

---

[ru](API-UO-JournalColor) · [en](API-UO-JournalColor-en) · [uk](API-UO-JournalColor-uk) · [de](API-UO-JournalColor-de) · [fr](API-UO-JournalColor-fr) · [it](API-UO-JournalColor-it) · [es](API-UO-JournalColor-es) · [zh-tw](API-UO-JournalColor-zh-tw) · [ja](API-UO-JournalColor-ja) · [ko](API-UO-JournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
