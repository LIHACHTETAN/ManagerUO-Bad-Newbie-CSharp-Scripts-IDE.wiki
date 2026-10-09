# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è hex-string serial dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. La squadra stessa non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.

## Sintassi esatta

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## Parametri

- `type` — Uno graphic di un elemento o body di un carattere: un numero intero o una stringa numerica. 0x0EED - oro; 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. Uno type 0x0190 non include 0x0191. Per un elenco di caratteri di entrambi i sessi, utilizzare GetMobiles con body="0x0190|0x0191"; la maschera non viene passata a questo singolo argomento FindType. Un valore negativo o 0xFFFF rimuove il filtro del tipo.
- `color` — Hue/colore: numero intero o stringa numerica. -1 o 0xFFFF significa qualsiasi colore; 0 - in particolare hue 0. Caratteristica della forma a due argomenti: le righe "ground", "backpack", "my" in seconda posizione selezionano l'area di ricerca invece del colore. "my" consente il bypass dei sottocontenitori caricati.
- `container` — Area di ricerca: "ground" - il mondo, "backpack" - il livello più alto del tuo zaino, "my" - uno zaino con sottocontenitori caricati in forma breve; Puoi anche passare serial del contenitore o il nome dell'oggetto salvato. I contenitori non si aprono automaticamente. Le forme estese 7–14 degli argomenti ripetono direttamente sul contenuto del contenitore specificato e non hanno il flag recursive.
- `range` — Il quarto argomento della forma a quattro argomenti: distanza nelle celle. Un valore negativo utilizza l'impostazione generale FindDistance; 0 lascia solo corrispondenze sulla stessa cella. Per un articolo in un contenitore, viene presa in considerazione la posizione del contenitore nel mondo.
- `distance` — Distanza nelle celle alla posizione 4 sotto forma di cinque argomenti. -1 utilizza FindDistance; il numero 0 e superiore imposta un limite esplicito. Questo è il raggio di ricerca, non la lunghezza del percorso.
- `recursive` — SOLO il quinto argomento sotto forma di cinque argomenti: 1/TRUE - cerca anche nei sottocontenitori caricati, 0/FALSE - solo il livello superiore. Questo non è notoriety. Passando alla forma a sei argomenti si cambia il significato della posizione 5.
- `notoriety` — Posiziona 5 nelle forme argomentative 6–14. Reputazione del personaggio: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. Puoi passare un numero, una stringa "3|6" o un array di valori. -1, 0xFFFF o "any" disabilita il filtro. Quando il filtro è attivo gli articoli sono esclusi: non hanno notoriety.
- `nearest` — Posizione 6: 1/TRUE - scegli il carattere adatto più vicino e, nella forma estesa 7–14 - il candidato più vicino di qualsiasi tipo consentito; se la distanza è uguale, viene utilizzato serial. 0/FALSE conserva l'ordine di ricerca. Nella forma a sei argomenti, quando si procede alla ricerca degli elementi viene utilizzato il normale ordine di ricerca degli elementi.
- `maxZ` — Posizione 7: massimo dislivello assoluto di Z con carattere proprio. 0 - la stessa altezza; -1 prende FindVertical. Per gli articoli all'interno di un contenitore, viene controllata l'altezza del contenitore. Questo non è un numero di piano.
- `mobileOnly` — Posizione 8: 1/TRUE - lascia solo personaggi e mob; 0/FALSE - consenti anche gli articoli. Se non ci sono argomenti, FALSE.
- `itemOnly` — Posizione 9: 1/TRUE - lascia solo gli oggetti; 0/FALSE - consente anche i caratteri. Se mancante, FALSE. mobileOnly=TRUE e itemOnly=TRUE simultanei danno un risultato vuoto.
- `includeIgnored` — Posizione 10: 1/TRUE - consente oggetti da IgnoreList; 0/FALSE - escluderli. FALSE predefinito. Il comando IgnoreList in sé non cambia.
- `includeSelf` — Posizione 11: 1/TRUE - consenti il tuo personaggio tra i candidati mobile; 0/FALSE - cancella. FALSE predefinito. Non influisce sugli articoli.
- `aliveOnly` — Posizione 12: 1/TRUE - esclude i caratteri morti; 0/FALSE - consente entrambi gli stati. FALSE predefinito. Questo filtro non controlla lo stato dell'articolo.
- `visibleOnly` — Posizione 13: 1/TRUE - richiede un controllo positivo di IsVisible; 0/FALSE - non utilizzarlo. FALSE predefinito. Il comando funziona ancora solo con oggetti noti al client.
- `nameMask` — Posizione 14: parte testuale del nome, senza distinzione tra maiuscole e minuscole. La stringa "orc|troll" consente una delle due corrispondenze; i delimitatori possono anche essere virgole e punti e virgola. Una stringa vuota, "any" o "-1" rimuove il filtro. Questa è una ricerca di sottostringhe, non un'espressione regolare o una maschera con *. Se l'argomento manca, il filtro è disabilitato.

## Restituisce

String: ad esempio "0x40001234". Se non viene trovato nulla: "". Controlla il risultato confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il numero di passaggi per raggiungerli.

## Comportamento

- Esistono moduli con argomenti 1–14, ma questa non è una firma lunga con parametri saltati arbitrariamente. Seleziona la riga di sintassi esatta; gli argomenti vengono passati in modo posizionale.
- I moduli 1–5 utilizzano la ricerca normale e aggiornano l'elenco FindItem/FindCount/risultati. Per i moduli 6–14, utilizzare direttamente la stringa restituita: il filtraggio dei caratteri viene eseguito in modo separato e non promette di aggiornare questi valori condivisi.
- Per i moduli brevi, per impostazione predefinita la ricerca è nel mondo, qualsiasi colore, distanza FindDistance, senza ricorsione. La linea "my" è una speciale forma abbreviata per uno zaino con sottocontenitori.
- La forma a sei argomenti cerca innanzitutto un carattere corrispondente; In assenza del filtro notoriety e di un carattere adatto è possibile la ricerca di oggetti. I moduli 7–14 combinano i candidati consentiti e applicano filtri aggiuntivi.
- Il passaggio da cinque a sei argomenti è particolarmente importante: recursive diventa notoriety e nearest diventa il sesto argomento. Il valore 1 nella posizione 5 significa quindi innocent, non un attraversamento ricorsivo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. FindType

Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è hex-string serial dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. La squadra stessa non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato. Esistono moduli con argomenti 1–14, ma questa non è una firma lunga con parametri saltati casualmente. Seleziona la riga di sintassi esatta; gli argomenti vengono passati in modo posizionale. I moduli 1–5 utilizzano la ricerca normale e aggiornano l'elenco FindItem/FindCount/risultati. Per i moduli 6–14, utilizzare direttamente la stringa restituita: il filtraggio dei caratteri viene eseguito in modo separato e non promette di aggiornare questi valori condivisi. Per i moduli brevi, per impostazione predefinita la ricerca è nel mondo, qualsiasi colore, distanza FindDistance, senza ricorsione. La linea "my" è una speciale forma abbreviata per uno zaino con sottocontenitori. La forma a sei argomenti cerca innanzitutto un carattere corrispondente; In assenza del filtro notoriety e di un carattere adatto, è possibile la ricerca di oggetti. I moduli 7–14 combinano i candidati consentiti e applicano filtri aggiuntivi. Particolarmente importante è la modifica del numero di argomenti da cinque a sei: recursive viene sostituito da notoriety e nearest diventa il sesto argomento. Il valore 1 nella posizione 5 significa quindi innocent, non un attraversamento ricorsivo.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 2. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 3. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 4. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `FindType`.

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 5. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 6. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 7. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 8. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 9. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `FindType`.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 10. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `FindType`.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 11. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 12. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `FindType`.

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindType`.

#### 13. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 14. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 15. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 16. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 17. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 18. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 19. Register

Il metodo `Register` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 20. FindType

Il metodo `FindType` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `IgnoreTypeLists`, `SelectedIgnoreList` viene letto o modificato.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindType`.

Risultato del comando esterno: String: ad esempio "0x40001234". Se non viene trovato nulla: "". Controlla il risultato confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il numero di passaggi per raggiungerli.


## Esempi

### Trova l'oro nel livello più alto dello zaino ed elabora la mancanza di risultato

```vb
# Trova l'oro nel livello più alto dello zaino ed elabora la mancanza di risultato
#
# Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per
# tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è hex-string serial
# dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. La squadra stessa
# non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.
#
# String: ad esempio "0x40001234". Se non viene trovato nulla: "". Controlla il risultato
# confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il
# numero di passaggi per raggiungerli.

SUB Main()
    # 1: type=0x0EED - alla ricerca dell'oro.
    # 2: color=-1 - qualsiasi hue.
    # 3: container="backpack" - solo il contenuto diretto del tuo zaino.
    # gold riceve la stringa serial. Il controllo gold="" separa l'assenza di un oggetto
    # dall'oggetto trovato. Info(gold) visualizza le informazioni; l'oro non si muove.

    # 1: type=0x0EED - alla ricerca dell'oro.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1: type=0x0EED - alla ricerca dell'oro.
- 2: color=-1 - qualsiasi hue.
- 3: container="backpack" - solo il contenuto diretto del tuo zaino.
- gold riceve la stringa serial. Il controllo gold="" separa l'assenza di un oggetto dall'oggetto trovato. Info(gold) visualizza le informazioni; l'oro non si muove.

### Cerca ricorsivamente un oggetto nelle borse dello zaino caricate

```vb
# Cerca ricorsivamente un oggetto nelle borse dello zaino caricate
#
# Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per
# tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è hex-string serial
# dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. La squadra stessa
# non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.
#
# String: ad esempio "0x40001234". Se non viene trovato nulla: "". Controlla il risultato
# confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il
# numero di passaggi per raggiungerli.

SUB Main()
    # 1: wantedType contiene graphic 0x0EED.
    # 2: -1 rimuove il filtro colorato.
    # 3: "backpack" seleziona il contenitore root.
    # 4: -1 utilizza l'attuale FindDistance.
    # 5: recursive=1 abilita l'attraversamento del sottocontenitore; questa è una forma a cinque
    # argomenti. Il contenuto di un bagaglio chiuso che il server non ha ancora inviato non viene
    # caricato in questo modo.
    # AddObject salva lo serial trovato con il nome found_gold solo dopo aver controllato il
    # risultato.

    # 1: wantedType contiene graphic 0x0EED.
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1: wantedType contiene graphic 0x0EED.
- 2: -1 rimuove il filtro colorato.
- 3: "backpack" seleziona il contenitore root.
- 4: -1 utilizza l'attuale FindDistance.
- 5: recursive=1 abilita l'attraversamento del sottocontenitore; questa è una forma a cinque argomenti. Il contenuto di un bagaglio chiuso che il server non ha ancora inviato non viene caricato in questo modo.
- AddObject salva lo serial trovato con il nome found_gold solo dopo aver controllato il risultato.

### Trova il personaggio più vicino con una delle due reputazioni

```vb
# Trova il personaggio più vicino con una delle due reputazioni
#
# Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per
# tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è hex-string serial
# dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. La squadra stessa
# non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.
#
# String: ad esempio "0x40001234". Se non viene trovato nulla: "". Controlla il risultato
# confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il
# numero di passaggi per raggiungerli.

SUB Main()
    # 1: body=-1 consente qualsiasi body.
    # 2: color=-1 consente qualsiasi colore.
    # 3: "ground" significa oggetti del mondo caricati.
    # 4: radius=10 limita la distanza a dieci celle.
    # 5: reputation="3|6" - attackable o murderer. Questo è notoriety, non recursive.
    # 6: nearest=1 ti chiede di scegliere quello più vicino. Il filtro reputazione esclude gli
    # articoli. L'esempio mostra solo informazioni e non attacca il bersaglio.

    # 1: body=-1 consente qualsiasi body.
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1: body=-1 consente qualsiasi body.
- 2: color=-1 consente qualsiasi colore.
- 3: "ground" significa oggetti del mondo caricati.
- 4: radius=10 limita la distanza a dieci celle.
- 5: reputation="3|6" - attackable o murderer. Questo è notoriety, non recursive.
- 6: nearest=1 ti chiede di scegliere quello più vicino. Il filtro reputazione esclude gli articoli. L'esempio mostra solo informazioni e non attacca il bersaglio.

### Tutti i quattordici parametri: un mob vivente visibile con un nome adatto

```vb
# Tutti i quattordici parametri: un mob vivente visibile con un nome adatto
#
# Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per
# tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è hex-string serial
# dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. La squadra stessa
# non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.
#
# String: ad esempio "0x40001234". Se non viene trovato nulla: "". Controlla il risultato
# confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il
# numero di passaggi per raggiungerli.

SUB Main()
    # 1 body=-1 e 2 hue=-1 non limitano il tipo e il colore.
    # 3 scope="ground" - cerca nel mondo; 4 radius=5 - non più di cinque celle.
    # 5 reputation=-1 consente qualsiasi notoriety; 6 nearest=1 sceglie quello più vicino.
    # 7 maxZ=16 consente un dislivello assoluto fino a unità 16.
    # 8 mobileOnly=1 esclude gli articoli; 9 itemOnly=0 non proibisce i mob.
    # 10 includeIgnored=0 mantiene l'effetto di IgnoreList.
    # 11 includeSelf=0 esclude il suo personaggio.
    # 12 aliveOnly=1 e 13 visibleOnly=1 lasciano vivi i candidati visibili.
    # 14 names="orc|troll" richiede la sottostringa orc o troll con un nome già noto al client.
    # Tutti i filtri devono essere eseguiti contemporaneamente.

    # 1 body=-1 e 2 hue=-1 non limitano il tipo e il colore.
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1 body=-1 e 2 hue=-1 non limitano il tipo e il colore.
- 3 scope="ground" - cerca nel mondo; 4 radius=5 - non più di cinque celle.
- 5 reputation=-1 consente qualsiasi notoriety; 6 nearest=1 sceglie quello più vicino.
- 7 maxZ=16 consente un dislivello assoluto fino a unità 16.
- 8 mobileOnly=1 esclude gli articoli; 9 itemOnly=0 non proibisce i mob.
- 10 includeIgnored=0 mantiene l'effetto di IgnoreList.
- 11 includeSelf=0 esclude il suo personaggio.
- 12 aliveOnly=1 e 13 visibleOnly=1 lasciano vivi i candidati visibili.
- 14 names="orc|troll" richiede la sottostringa orc o troll con un nome già noto al client. Tutti i filtri devono essere eseguiti contemporaneamente.

### Breve forma di ricerca nello zaino

```vb
# Breve forma di ricerca nello zaino
#
# Cerca tra oggetti e personaggi già scaricati dal client. Puoi effettuare la ricerca per
# tipologia, colore, contenitore, distanza e filtri aggiuntivi. Il risultato è hex-string serial
# dell'oggetto selezionato; una stringa vuota indica nessuna corrispondenza. La squadra stessa
# non apre i contenitori, non raccoglie oggetti e non attacca il bersaglio trovato.
#
# String: ad esempio "0x40001234". Se non viene trovato nulla: "". Controlla il risultato
# confrontandolo con una stringa vuota. Non confonderlo con il numero di oggetti trovati o il
# numero di passaggi per raggiungerli.

SUB Main()
    # 1 wantedType=0x0EED - oro.
    # 2 "my" è una stringa speciale con forma a due argomenti: seleziona uno zaino, abilita la
    # ricorsione e qualsiasi colore. Qui il secondo argomento non è hue.
    # Per il livello più alto, supera "backpack" invece di "my"; per il mondo - "ground". Il numero
    # in seconda posizione, invece, sarà un filtro colorato.

    # 1 wantedType=0x0EED - oro.
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1 wantedType=0x0EED - oro.
- 2 "my" è una stringa speciale con forma a due argomenti: seleziona uno zaino, abilita la ricorsione e qualsiasi colore. Qui il secondo argomento non è hue.
- Per il livello più alto, supera "backpack" invece di "my"; per il mondo - "ground". Il numero in seconda posizione, invece, sarà un filtro colorato.

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
