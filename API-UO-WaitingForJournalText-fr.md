# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Attend du texte avec des modes de comparaison supplémentaires et un lancement optionnel de compétences/objets.

## Syntaxe exacte

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## Paramètres

- `startTime` — Libellé obligatoire Now(), Integer millisecondes à partir du début de runtime. Les lignes avec une étiquette d'au moins startTime sont vérifiées ; 0 inclut des entrées avec une étiquette zéro.
- `maxDelay` — Temps d'attente maximum obligatoire en millisecondes. 0 et les valeurs négatives signifient un passage immédiat plutôt qu'une attente infinie.
- `text` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `equals` — Integer facultatif : 0 (par défaut) - sous-chaîne ; valeur non nulle - tout le texte doit correspondre à une alternative.
- `ignoreCase` — Integer en option : 0 (par défaut) - sensible à la casse ; différent de zéro - ignorer.
- `skillNameOrObjectId` — Compétence facultative par nom, chaîne serial/hex ou alias d'objet résoluble. Le nom de la compétence est reconnu en premier, sinon l'objet est utilisé. 0/chaîne vide désactive l'action. La compétence/l'objet est déclenché une fois avant la recherche.

## Retour

Unit - aucune valeur de retour, n'affecte pas l'appel à une variable. Une fois terminé, GetFoundedTextIndex >= 0 signifie que l'entrée sélectionnée est toujours disponible ; -1 - introuvable/enregistrement supprimé. GetFoundedTextID affiche l'alternative correspondante uniquement si la sélection réussit.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Sondage avec pause jusqu'à 25 ms ; l'arrêt du script l'interrompt. Une liste d'alternatives vide ne trouve pas de texte. Pour le résultat Boolean, utilisez WaitJournalLine avec ses propres paramètres et la signification d'un délai d'attente nul.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitingForJournalText

Attend du texte avec des modes de comparaison supplémentaires et un lancement optionnel de compétences/objets.

Formulaires enregistrés :
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitingForJournalText`.

#### 2. WaitingForJournalText

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Sondage avec pause jusqu'à 25 ms ; l'arrêt du script l'interrompt. Une liste d'alternatives vide ne trouve pas de texte. Pour le résultat Boolean, utilisez WaitJournalLine avec ses propres paramètres et la signification d'un délai d'attente nul.

Fragment testé C# :
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitingForJournalText`.

#### 3. WaitingForJournalText

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Sondage avec pause jusqu'à 25 ms ; l'arrêt du script l'interrompt. Une liste d'alternatives vide ne trouve pas de texte. Pour le résultat Boolean, utilisez WaitJournalLine avec ses propres paramètres et la signification d'un délai d'attente nul.

Fragment testé C# :
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitingForJournalText`.

#### 4. WaitingForJournalText

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Sondage avec pause jusqu'à 25 ms ; l'arrêt du script l'interrompt. Une liste d'alternatives vide ne trouve pas de texte. Pour le résultat Boolean, utilisez WaitJournalLine avec ses propres paramètres et la signification d'un délai d'attente nul.

Fragment testé C# :
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)
        {
            int timeout = Math.Max(0, maxDelay);
            bool exactMatch = equals != 0;
            bool caseInsensitive = ignoreCase != 0;
            string pattern = text ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);
            SelectJournalEntry(null);

            TriggerWaitAction(skillNameOrObjectId);

            do
            {
                int journalCount = Math.Max(0, bridge.JournalEntryCount());
                for (int index = 0; index < journalCount; index++)
                {
                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);
                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);
                    if (lineTime < 0 || lineTime < startTime)
                        continue;

                    string journalText = entry.Text;
                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);
                    if (matchId >= 0)
                    {
                        SelectJournalEntry(entry);
                        foundedTextId = matchId;
                        return;
                    }
                }
                if (timeSource.Now >= deadline)
                    break;
                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));
            }
            while (true);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitingForJournalText`.

#### 5. JournalEntryCount

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Sondage avec pause jusqu'à 25 ms ; l'arrêt du script l'interrompt. Une liste d'alternatives vide ne trouve pas de texte. Pour le résultat Boolean, utilisez WaitJournalLine avec ses propres paramètres et la signification d'un délai d'attente nul.

Fragment testé C# :
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `JournalEntryCount`.

#### 6. Wait

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Sondage avec pause jusqu'à 25 ms ; l'arrêt du script l'interrompt. Une liste d'alternatives vide ne trouve pas de texte. Pour le résultat Boolean, utilisez WaitJournalLine avec ses propres paramètres et la signification d'un délai d'attente nul.

Fragment testé C# :
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Wait`.

Unit - aucune valeur de retour, n'affecte pas l'appel à une variable. Une fois terminé, GetFoundedTextIndex >= 0 signifie que l'entrée sélectionnée est toujours disponible ; -1 - introuvable/enregistrement supprimé. GetFoundedTextID affiche l'alternative correspondante uniquement si la sélection réussit.


## Exemples

### Attendez-vous à une sous-chaîne

```vb
# Attendez-vous à une sous-chaîne
#
# Attend du texte avec des modes de comparaison supplémentaires et un lancement optionnel de compétences/objets.
#
# Unit - aucune valeur de retour, n'affecte pas l'appel à une variable. Après l'achèvement
# GetFoundedTextIndex >= 0 signifie que l'entrée sélectionnée est toujours disponible ; -1 - introuvable/enregistré
# supprimé. GetFoundedTextID affiche l'alternative correspondante uniquement si la sélection réussit.

SUB Main()
    # startTime — marquez avant d'attendre ; maxDelay = 2000 ms ; comparaison de sous-chaînes sensibles à la casse.
    # La commande ne renvoie pas TRUE/FALSE : l'entrée sélectionnée est cochée.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- startTime — marquez avant d'attendre ; maxDelay = 2000 ms ; comparaison de sous-chaînes sensibles à la casse.
- La commande ne renvoie pas TRUE/FALSE : l'entrée sélectionnée est cochée.

### Correspondance exacte sans cas

```vb
# Correspondance exacte sans cas
#
# Attend du texte avec des modes de comparaison supplémentaires et un lancement optionnel de compétences/objets.
#
# Unit - aucune valeur de retour, n'affecte pas l'appel à une variable. Après l'achèvement
# GetFoundedTextIndex >= 0 signifie que l'entrée sélectionnée est toujours disponible ; -1 - introuvable/enregistré
# supprimé. GetFoundedTextID affiche l'alternative correspondante uniquement si la sélection réussit.

SUB Main()
    # startTime=0; maxDelay=0 - un passage. equals=1 - tout le texte, ignoreCase=1 - aucune casse.
    # Le numéro alternatif 0 ou 1 s'affiche ; une longue ligne avec des mots supplémentaires ne fonctionnera pas.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- startTime=0; maxDelay=0 - un passage. equals=1 - tout le texte, ignoreCase=1 - aucune casse.
- Le numéro alternatif 0 ou 1 s'affiche ; une longue ligne avec des mots supplémentaires ne fonctionnera pas.

### Exécutez la compétence et attendez des résultats

```vb
# Exécutez la compétence et attendez des résultats
#
# Attend du texte avec des modes de comparaison supplémentaires et un lancement optionnel de compétences/objets.
#
# Unit - aucune valeur de retour, n'affecte pas l'appel à une variable. Après l'achèvement
# GetFoundedTextIndex >= 0 signifie que l'entrée sélectionnée est toujours disponible ; -1 - introuvable/enregistré
# supprimé. GetFoundedTextID affiche l'alternative correspondante uniquement si la sélection réussit.

SUB Main()
    # Le sixième argument Hiding exécute la compétence une fois. equals=0 - sous-chaîne, ignoreCase=1 - sans
    # inscrivez-vous.
    # Les mots hidden/failed sont des exemples, remplacez-les par le texte de votre serveur. Au lieu d'une compétence, vous pouvez spécifier
    # serial ou lastobject pour utiliser l'article.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le sixième argument Hiding exécute la compétence une fois. equals=0 - sous-chaîne, ignoreCase=1 - aucun cas.
- Les mots hidden/failed sont des exemples, remplacez-les par le texte de votre serveur. Au lieu d'une compétence, vous pouvez spécifier serial ou lastobject pour utiliser l'objet.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
