# UO.Journal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.

## Syntaxe exacte

```text
UO.Journal(StringIndex:Any) -> Any
UO.Journal(index:Integer) -> String
```

## Paramètres

- `index` — Obligatoire Integer est l'index actuel : 0 signifie la ligne la plus récente, 1 signifie la précédente. Les index sont décalés lorsque les messages arrivent. Il ne s'agit pas d'un serial, ni d'une variante ID du modèle, ni d'un résultat positif de InJournal.
- `StringIndex` — Obligatoire Integer est l'index actuel : 0 signifie la ligne la plus récente, 1 signifie la précédente. Les index sont décalés lorsque les messages arrivent. Il ne s'agit pas d'un serial, ni d'une variante ID du modèle, ni d'un résultat positif de InJournal.

## Retour

String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide. Une ligne existante peut également contenir du texte vide : après lecture de LineIndex >= 0 confirme que l'entrée a été sélectionnée. Ce n'est pas le nombre de lignes.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- La lecture directe réinitialise les alternatives ID ; GetFoundedTextID/FoundedParamId après cela donne 0. Journal lui-même ne recalcule pas LineCount.
- Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetJournalText

Lit le texte d'une ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.

Formulaires enregistrés :
```text
UO.Journal(index:Integer) -> String
UO.Journal(StringIndex:Any) -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetJournalText`.

#### 2. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La lecture directe réinitialise les alternatives ID ; GetFoundedTextID/FoundedParamId après cela donne 0. Journal lui-même ne recalcule pas LineCount.

Fragment testé C# :
```csharp
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide. Une ligne existante peut également contenir du texte vide : après lecture de LineIndex >= 0 confirme que l'entrée a été sélectionnée. Ce n'est pas le nombre de lignes.


## Exemples

### La dernière ligne et son auteur

```vb
# La dernière ligne et son auteur
#
# Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.
#
# String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide. L'existant
# ligne, le texte peut également être vide : après lecture de LineIndex >= 0 confirme que l'entrée a été
# sélectionné. Ce n'est pas le nombre de lignes.

SUB Main()
    # 0 est la ligne la plus récente. Tout d'abord, le texte et l'auteur sont lus, puis le résultat est affiché.
    # Print peut ajouter un message ; enregistré text/author se réfère à l'entrée sélectionnée précédemment.

    VAR text = UO.Journal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est la ligne la plus récente. Tout d'abord, le texte et l'auteur sont lus, puis le résultat est affiché.
- Print peut ajouter un message ; enregistré text/author se réfère à l'entrée sélectionnée précédemment.

### Ligne précédente si elle existe

```vb
# Ligne précédente si elle existe
#
# Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.
#
# String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide. L'existant
# ligne, le texte peut également être vide : après lecture de LineIndex >= 0 confirme que l'entrée a été
# sélectionné. Ce n'est pas le nombre de lignes.

SUB Main()
    # 1 est l’entrée précédente, HighJournal est l’index maximum disponible.
    # Le journal peut changer entre les appels. Pour les données de ligne déjà trouvées, utilisez
    # GetFoundedText.

    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.Journal(1)
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 est l’entrée précédente, HighJournal est l’index maximum disponible.
- Le journal peut changer entre les appels. Pour les données de ligne déjà trouvées, utilisez GetFoundedText.

### Distinguer le texte vide et l'absence de ligne

```vb
# Distinguer le texte vide et l'absence de ligne
#
# Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.
#
# String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide. L'existant
# ligne, le texte peut également être vide : après lecture de LineIndex >= 0 confirme que l'entrée a été
# sélectionné. Ce n'est pas le nombre de lignes.

SUB Main()
    # LineIndex=-1 signifie que l'entrée sélectionnée est manquante/supprimée. Len(text)=0 en soi ne fait pas cela
    # signifie.
    # Conservez le résultat du test jusqu'à ce que la sortie de diagnostic soit ajoutée au journal.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- LineIndex=-1 signifie que l'entrée sélectionnée est manquante/supprimée. Len(text)=0 en soi ne signifie pas cela.
- Conservez le résultat du test jusqu'à ce que la sortie de diagnostic soit ajoutée au journal.

---

[ru](API-UO-Journal) · [en](API-UO-Journal-en) · [uk](API-UO-Journal-uk) · [de](API-UO-Journal-de) · [fr](API-UO-Journal-fr) · [it](API-UO-Journal-it) · [es](API-UO-Journal-es) · [zh-tw](API-UO-Journal-zh-tw) · [ja](API-UO-Journal-ja) · [ko](API-UO-Journal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
