# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Attend un message approprié dans le journal local.

## Syntaxe exacte

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## Paramètres

- `StartTime` — Libellé de début requis : Integer Now() en millisecondes, 0 est le début de l'exécution. Decimal OLE date à partir de LineTime (dates modernes 20000...100000 jours) est également accepté. Les entiers 20000...100000 sont toujours des millisecondes, pas une date. Ne communiquez pas l’âge de l’entrée.
- `Str` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide. Recherche insensible à la casse.
- `MaxWaitTimeMS` — Délai d'expiration obligatoire Integer en millisecondes ; une valeur positive limite l'attente, 0 signifie attente sans limite. Les valeurs négatives sont limitées à 0. L'arrêt du script interrompt l'attente.

## Retour

Boolean - TRUE si le texte est trouvé, FALSE s'il y a un délai d'attente positif sans correspondance. Ce n'est pas un indice ou une quantité. Les valeurs booléennes peuvent également apparaître dans le script sous la forme 1/0.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- La limite initiale est fixe lors de l'appel, l'interrogation a lieu environ toutes les ms 25. L'anticipation elle-même ne déclenche pas la compétence ou l'objet. LineCount après avoir attendu fait référence à la dernière recherche.
- Pour filtrer uniquement les chaînes système, utilisez WaitJournalLineSystem.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Attend un message approprié dans le journal local.

Formulaires enregistrés :
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.

Fragment testé C# :
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La limite initiale est fixe lors de l'appel, l'interrogation a lieu environ toutes les 25 ms. L'anticipation elle-même ne déclenche pas la compétence ou l'objet. LineCount après avoir attendu fait référence à la dernière recherche.

Fragment testé C# :
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour filtrer uniquement les chaînes système, utilisez WaitJournalLineSystem.

Fragment testé C# :
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoire principal : 

Fragment testé C# :
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `InJournalBetweenTimes`.

#### 5. Wait

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Répertoire principal : 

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

Boolean - TRUE si le texte est trouvé, FALSE s'il y a un délai d'attente positif sans correspondance. Ce n'est pas un indice ou une quantité. Les valeurs booléennes peuvent également apparaître dans le script sous la forme 1/0.


## Exemples

### En attente après la balise enregistrée

```vb
# En attente après la balise enregistrée
#
# Attend un message approprié dans le journal local.
#
# Boolean - TRUE si le texte est trouvé, FALSE s'il y a un délai d'attente positif sans correspondance. Ce n'est pas
# indice et non quantité. Les valeurs booléennes peuvent également apparaître dans le script sous la forme 1/0.

SUB Main()
    # started — frontière avant d'attendre. 3000 - attente maximale en millisecondes. Le modèle contient deux
    # résultat.
    # FALSE - texte introuvable pendant cette période ; le serveur aurait pu utiliser une formulation différente.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- started — frontière avant d'attendre. 3000 - attente maximale en millisecondes. Le modèle contient deux résultats.
- FALSE - texte introuvable pendant cette période ; le serveur aurait pu utiliser une formulation différente.

### Un petit contrôle dès le début de l'exécution

```vb
# Un petit contrôle dès le début de l'exécution
#
# Attend un message approprié dans le journal local.
#
# Boolean - TRUE si le texte est trouvé, FALSE s'il y a un délai d'attente positif sans correspondance. Ce n'est pas
# indice et non quantité. Les valeurs booléennes peuvent également apparaître dans le script sous la forme 1/0.

SUB Main()
    # 0 est le début de runtime, pas le délai d'attente. 100 - délai d'attente.
    # La ligne trouvée se trouve peut-être déjà dans le journal avant l'appel.

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est le début de runtime, pas le délai d'attente. 100 - délai d'attente.
- La ligne trouvée se trouve peut-être déjà dans le journal avant l'appel.

### Limite de calendrier de la ligne sélectionnée

```vb
# Limite de calendrier de la ligne sélectionnée
#
# Attend un message approprié dans le journal local.
#
# Boolean - TRUE si le texte est trouvé, FALSE s'il y a un délai d'attente positif sans correspondance. Ce n'est pas
# indice et non quantité. Les valeurs booléennes peuvent également apparaître dans le script sous la forme 1/0.

SUB Main()
    # stamp stocke Decimal LineTime sans CInt/STR : il s'agit d'une date calendaire, pas de Now(). 1500 —
    # millisecondes d'attente.
    # La frontière est activée. La chaîne sélectionnée elle-même peut convenir si elle contient response.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- stamp stocke Decimal LineTime sans CInt/STR : il s'agit d'une date calendaire, pas de Now(). 1500 - millisecondes à attendre.
- La frontière est activée. La chaîne sélectionnée elle-même peut convenir si elle contient response.

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
