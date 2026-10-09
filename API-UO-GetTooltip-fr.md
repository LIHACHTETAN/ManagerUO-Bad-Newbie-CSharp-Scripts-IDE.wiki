# UO.GetTooltip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.

## Syntaxe exacte

```text
UO.GetTooltip(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Objet serial/ID obligatoire, non type et non cliloc. Sont autorisés Integer, décimal/chaîne hex, self, backpack, lasttarget, finditem ou le nom AddObject. 0 signifie aucun objet.

## Retour

String — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Chaîne vide si ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; numérique ID cliloc et les paramètres sont renvoyés par GetTooltipRec.

## Comportement

- Si l'entrée existe déjà dans OPL, son texte est renvoyé immédiatement. S'il n'y a pas d'entrée, une requête de propriétés est envoyée et une réponse est attendue jusqu'à 200 ms avec une vérification toutes les 10 ms. Une pause ne garantit pas une réponse.
- Nous avons besoin d'un objet accessible et d'une prise en charge des propriétés par le serveur. Un résultat vide ne constitue pas une preuve de l'absence de l'objet : utilisez Exists seul.
- Le texte peut contenir du balisage du serveur. N'analysez pas les propriétés numériques par position de ligne ; pour cela, utilisez GetTooltipRec.
- Répertoire principal : 

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.

Formulaires enregistrés :
```text
UO.GetTooltip(ObjID:Any) -> Any
```

Si l'entrée existe déjà dans OPL, son texte est renvoyé immédiatement. S'il n'y a pas d'entrée, une requête de propriétés est envoyée et une réponse est attendue jusqu'à 200 ms avec une vérification toutes les 10 ms. Une pause ne garantit pas une réponse.

Fragment testé C# :
```csharp
case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Nous avons besoin d'un objet accessible et d'une prise en charge des propriétés par le serveur. Un résultat vide ne constitue pas une preuve de l'absence de l'objet : utilisez Exists seul.

Fragment testé C# :
```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTooltip`.

String — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Chaîne vide si ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; numérique ID cliloc et les paramètres sont renvoyés par GetTooltipRec.


## Exemples

### Propriétés de l'article dans le sac à dos

```vb
# Propriétés de l'article dans le sac à dos
#
# Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.
#
# String — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Vide
# chaîne lorsque ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; numérique ID cliloc et
# les paramètres sont renvoyés par GetTooltipRec.

SUB Main()
    # FindType : or 0x0EED, tout hue=-1, contenu direct de backpack. ObjID=item - trouvé
    # serial.
    # Le résultat de getter est le texte, pas la quantité d’or. Pour la quantité, utilisez FindCount(item).

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetTooltip(item))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindType : or 0x0EED, tout hue=-1, contenu direct de backpack. ObjID=item - trouvé serial.
- Le résultat de getter est le texte, pas la quantité d’or. Pour la quantité, utilisez FindCount(item).

### Ne gérer aucune réponse

```vb
# Ne gérer aucune réponse
#
# Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.
#
# String — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Vide
# chaîne lorsque ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; numérique ID cliloc et
# les paramètres sont renvoyés par GetTooltipRec.

SUB Main()
    # ObjID=lasttarget doit pointer vers l'objet souhaité.
    # Une chaîne vide est traitée séparément ; ne pas répéter automatiquement la requête dans une boucle infinie
    # nécessaire.

    VAR text = UO.GetTooltip('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID=lasttarget doit pointer vers l'objet souhaité.
- Une chaîne vide est traitée séparément ; Il n’est pas nécessaire de répéter automatiquement la demande dans une boucle sans fin.

### Enregistrer le texte jusqu'à la prochaine action

```vb
# Enregistrer le texte jusqu'à la prochaine action
#
# Lit le texte des propriétés de l'objet fini à partir de OPL. GetTooltip et GetCliloc sont des synonymes.
#
# String — le nom et le texte des propriétés, séparés par une nouvelle ligne, ou uniquement la partie non vide. Vide
# chaîne lorsque ObjID=0 ou si les propriétés ne sont pas reçues. C'est un texte tout fait ; numérique ID cliloc et
# les paramètres sont renvoyés par GetTooltipRec.

SUB Main()
    # id et saved sont des variables distinctes : un ID unique d'un objet et un instantané de son texte.
    # saved ne changera pas automatiquement si les propriétés sur le serveur changent ultérieurement.

    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetTooltip(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**Explication des paramètres et du déroulement:**

- id et saved sont des variables distinctes : un ID unique d'un objet et un instantané de son texte.
- saved ne changera pas automatiquement si les propriétés sur le serveur changent ultérieurement.

---

[ru](API-UO-GetTooltip) · [en](API-UO-GetTooltip-en) · [uk](API-UO-GetTooltip-uk) · [de](API-UO-GetTooltip-de) · [fr](API-UO-GetTooltip-fr) · [it](API-UO-GetTooltip-it) · [es](API-UO-GetTooltip-es) · [zh-tw](API-UO-GetTooltip-zh-tw) · [ja](API-UO-GetTooltip-ja) · [ko](API-UO-GetTooltip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
