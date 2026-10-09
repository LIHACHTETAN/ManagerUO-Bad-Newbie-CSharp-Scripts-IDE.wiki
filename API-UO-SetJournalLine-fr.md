# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.

## Syntaxe exacte

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## Paramètres

- `index` — Pour le formulaire (index,text) : l'index actuel provient de 0, où 0 est une nouvelle ligne. Pour le formulaire (index) : le nombre d'anciennes lignes à sauter depuis le début du buffer interne, pas l'index Journal ; 0 supprime la restriction. Une limite négative à un argument est limitée à 0.
- `StringIndex` — Nommez index dans un enregistrement compatible à deux arguments : index actuel Journal de 0.
- `text` — Nouveau texte pour une ligne existante, y compris la ligne vide. Obligatoire dans le formulaire de remplacement de texte.
- `Text` — Même valeur de text en enregistrement compatible.

## Retour

Unit - aucune valeur de retour. Si l'index n'est pas valide, la forme à deux arguments ne change rien. La forme à un argument ne modifie pas le texte.

## Comportement

- Le remplacement est local, rien n'est envoyé au serveur. Les champs auteur/heure sont conservés. Un instantané de texte déjà sélectionné reste le même jusqu'à ce que Journal ou la recherche soit répétée.
- La limite à un argument est une extension obsolète : le nombre d'anciennes lignes dans le tampon actuel ; lorsque les enregistrements sont évincés/supprimés, sa signification change. Pour une limite fiable entre les actions, utilisez InJournalBetweenTimes avec Now().
- Référence principale du formulaire à deux arguments :  .

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SetJournalLine

Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.

Formulaires enregistrés :
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

Le remplacement est local, rien n'est envoyé au serveur. Les champs auteur/heure sont conservés. Un instantané de texte déjà sélectionné reste le même jusqu'à ce que Journal ou la recherche soit répétée.

Fragment testé C# :
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetJournalLine`.

#### 2. SetJournalLine

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La limite à un argument est une extension obsolète : le nombre d'anciennes lignes dans le tampon actuel ; lorsque les enregistrements sont évincés/supprimés, sa signification change. Pour une limite fiable entre les actions, utilisez InJournalBetweenTimes avec Now().

Fragment testé C# :
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Référence principale du formulaire à deux arguments :  .

Fragment testé C# :
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Référence principale du formulaire à deux arguments :  .

Fragment testé C# :
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetJournalLine`.

#### 5. SetJournalLine

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Référence principale du formulaire à deux arguments :  .

Fragment testé C# :
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetJournalLine`.

Unit - aucune valeur de retour. Si l'index n'est pas valide, la forme à deux arguments ne change rien. La forme à un argument ne modifie pas le texte.


## Exemples

### Marquer la dernière ligne

```vb
# Marquer la dernière ligne
#
# Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.
#
# Unit - aucune valeur de retour. Si l'index n'est pas valide, la forme à deux arguments ne fait rien
# changements. La forme à un argument ne modifie pas le texte.

SUB Main()
    # 0 - nouvelle ligne ; le deuxième argument est son nouveau texte intégral.
    # Cela modifie le tampon local. Entre la lecture et l’écriture, de nouveaux messages peuvent arriver ; pas d'index
    # est constante ID.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 - nouvelle ligne ; le deuxième argument est son nouveau texte intégral.
- Cela modifie le tampon local. Entre la lecture et l’écriture, de nouveaux messages peuvent arriver ; l'indice n'est pas constant ID.

### Remplacer le texte par une chaîne vide

```vb
# Remplacer le texte par une chaîne vide
#
# Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.
#
# Unit - aucune valeur de retour. Si l'index n'est pas valide, la forme à deux arguments ne fait rien
# changements. La forme à un argument ne modifie pas le texte.

SUB Main()
    # Une ligne vide remplace le texte, mais ne supprime pas l'entrée ni son auteur.
    # L'index invalide est ignoré. exists peut être TRUE même avec text="".

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**Explication des paramètres et du déroulement:**

- Une ligne vide remplace le texte, mais ne supprime pas l'entrée ni son auteur.
- L'index invalide est ignoré. exists peut être TRUE même avec text="".

### Supprimer la restriction de recherche

```vb
# Supprimer la restriction de recherche
#
# Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.
#
# Unit - aucune valeur de retour. Si l'index n'est pas valide, la forme à deux arguments ne fait rien
# changements. La forme à un argument ne modifie pas le texte.

SUB Main()
    # Un argument 0 signifie ne pas sauter les anciennes lignes ; c'est une autre forme de commandement.
    # Recherche sans restrictions et insensible à la casse. Aucun texte n'est remplacé par ce formulaire.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**Explication des paramètres et du déroulement:**

- Un argument 0 signifie ne pas sauter les anciennes lignes ; c'est une autre forme de commandement.
- Recherche sans restrictions et insensible à la casse. Aucun texte n'est remplacé par ce formulaire.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
