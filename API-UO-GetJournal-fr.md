# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.

## Syntaxe exacte

```text
UO.GetJournal(index:Integer) -> String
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

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetJournalText

Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*. Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection. La lecture directe réinitialise les alternatives ID ; GetFoundedTextID/FoundedParamId après cela donne 0. Journal lui-même ne recalcule pas LineCount. Répertoires principaux : https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetJournalText`.

Résultat de la commande externe : String - texte de la ligne, ou ligne vide si l'index est incorrect / log vide. Une ligne existante peut également contenir du texte vide : après lecture de LineIndex >= 0 confirme que l'entrée a été sélectionnée. Ce n'est pas le nombre de lignes.


## Exemples

### La dernière ligne et son auteur

```vb
# La dernière ligne et son auteur
#
# Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour
# GetFoundedText/Line*.
#
# String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide.
# Une ligne existante peut également contenir du texte vide : après lecture de LineIndex >= 0
# confirme que l'entrée a été sélectionnée. Ce n'est pas le nombre de lignes.

SUB Main()
    # 0 est la ligne la plus récente. Tout d'abord, le texte et l'auteur sont lus, puis le résultat
    # est affiché.
    # Print peut ajouter un message ; enregistré text/author se réfère à l'entrée sélectionnée
    # précédemment.

    # 0 est la ligne la plus récente. Tout d'abord, le texte et l'auteur sont lus, puis le résultat est affiché.
    VAR text = UO.GetJournal(0)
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
# Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour
# GetFoundedText/Line*.
#
# String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide.
# Une ligne existante peut également contenir du texte vide : après lecture de LineIndex >= 0
# confirme que l'entrée a été sélectionnée. Ce n'est pas le nombre de lignes.

SUB Main()
    # 1 est l’entrée précédente, HighJournal est l’index maximum disponible.
    # Le journal peut changer entre les appels. Pour les données de ligne déjà trouvées, utilisez
    # GetFoundedText.

    # 1 est l’entrée précédente, HighJournal est l’index maximum disponible.
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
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
# Lit le texte de la ligne à l'index actuel et sélectionne cette entrée pour
# GetFoundedText/Line*.
#
# String - texte de la ligne, ou une ligne vide si l'index est incorrect/le journal est vide.
# Une ligne existante peut également contenir du texte vide : après lecture de LineIndex >= 0
# confirme que l'entrée a été sélectionnée. Ce n'est pas le nombre de lignes.

SUB Main()
    # LineIndex=-1 signifie que l'entrée sélectionnée est manquante/supprimée. Len(text)=0 en soi ne
    # signifie pas cela.
    # Conservez le résultat du test jusqu'à ce que la sortie de diagnostic soit ajoutée au journal.

    # LineIndex=-1 signifie que l'entrée sélectionnée est manquante/supprimée. Len(text)=0 en soi ne signifie pas cela.
    VAR text = UO.GetJournal(0)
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

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
