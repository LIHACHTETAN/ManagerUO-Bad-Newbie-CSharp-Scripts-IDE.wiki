# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea un oggetto per la lettura riga per riga di numeri interi e la scrittura in un file locale. La stessa chiamata File non apre il file.

## Sintassi esatta

```text
File(fileName:Any) -> Any
```

## Parametri

- `fileName` — Percorso del file come stringa. Un percorso assoluto seleziona una posizione esatta; relative viene risolto dalla directory di lavoro del processo client. La cartella principale deve esistere.

## Restituisce

Object con i metodi Open(), Create(), Close(), WriteLn(value), ReadNumber(). Questo è un oggetto script, non un serial, non un testo di contenuto o un handle Integer. Si verificano errori di percorso/accesso durante l'apertura o la scrittura.

## Comportamento

- Open() apre un file esistente per la lettura dall'inizio. Create() crea un file per la scrittura o reimposta completamente il contenuto precedente; questo non è append. Open/Create ripetuto chiude innanzitutto la modalità precedente.
- WriteLn(value) scrive la rappresentazione di stringa del valore e un ritorno a capo, quindi svuota il buffer. Il metodo restituisce Unit. Senza la modalità, Create provoca un errore anziché perdere silenziosamente il record.
- ReadNumber() legge la riga successiva e restituisce Integer. Una stringa non numerica, una stringa vuota, un overflow o la fine del file restituisce 0. Questo metodo non ha una funzione separata EOF; utilizzare un numero noto di record.
- Open/Create/Close restituiscono Unit. Close rilascia il file; ripetuto Close è sicuro. Chiudere esplicitamente il file al termine. L'apertura dello script nell'editor IDE viene eseguita tramite i pulsanti separati File/Open e non tramite questo oggetto.

### Funzioni interne: parametri, stato e effettiva implementazione

Vengono analizzate la creazione di File e le successive operazioni degli esempi. File(path) crea un handle privato. Open, Create e Close sono chiamate separate ai metodi su questo oggetto.

#### 1. File

Crea un oggetto per la lettura riga per riga di numeri interi e la scrittura in un file locale. La stessa chiamata File non apre il file. Open() apre un file esistente per la lettura dall'inizio. Create() crea un file per la scrittura o reimposta completamente il contenuto precedente; questo non è append. Open/Create ripetuto chiude innanzitutto la modalità precedente. WriteLn(value) scrive la rappresentazione di stringa del valore e un ritorno a capo, quindi svuota il buffer. Il metodo restituisce Unit. Senza modalità, Create provoca un errore anziché perdere silenziosamente il record. ReadNumber() legge la riga successiva e restituisce Integer. Una stringa non numerica, una stringa vuota, un overflow o la fine del file restituisce 0. Questo metodo non ha un segno separato EOF; utilizzare un numero noto di record. Open/Create/Close ritorna Unit. Close rilascia il file; ripetere Close è sicuro. Chiudere esplicitamente il file al termine. L'apertura dello script nell'editor IDE viene eseguita tramite i pulsanti separati File/Open e non tramite questo oggetto.

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `File`.

#### 2. Create

Il metodo `Create` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; funzione `Create`.

#### 3. Create

Il metodo `Create` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; funzione `Create`.

#### 4. Open

Il metodo `Open` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; funzione `Open`.

#### 5. Close

Il metodo `Close` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void Close()
        {
            try
            {
                // Dispose the wrappers before the underlying stream: a writer
                // still needs its stream to flush when changing access mode.
                writer?.Dispose();
                reader?.Dispose();
            }
            finally
            {
                stream?.Dispose();
                stream = null;
                reader = null;
                writer = null;
            }
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; funzione `Close`.

Risultato del comando esterno: Object con metodi Open(), Create(), Close(), WriteLn(value), ReadNumber(). Questo è un oggetto script, non un serial, non un testo di contenuto o un handle Integer. Si verificano errori di percorso/accesso durante l'apertura o la scrittura.


## Esempi

### Crea un file con due stringhe numeriche

```vb
# Crea un file con due stringhe numeriche
#
# Crea un oggetto per la lettura riga per riga di numeri interi e la scrittura in un file
# locale. La stessa chiamata File non apre il file.
#
# Object con i metodi Open(), Create(), Close(), WriteLn(value), ReadNumber(). Questo è un
# oggetto script, non un serial, non un testo di contenuto o un handle Integer. Si verificano
# errori di percorso/accesso durante l'apertura o la scrittura.

SUB Main()
    # fileName è un percorso relativo approssimativo. Create sovrascrive completamente questo file;
    # selezionare un nome che non contenga i dati richiesti.
    # Due WriteLn creano le stringhe 50 e 350. Questi metodi non restituiscono il numero di righe
    # scritte. Close esce.

    # fileName è un percorso relativo approssimativo. Create sovrascrive completamente questo file; selezionare un nome che non contenga i dati richiesti.
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- fileName è un percorso relativo approssimativo. Create sovrascrive completamente questo file; selezionare un nome che non contenga i dati richiesti.
- Due WriteLn creano le stringhe 50 e 350. Questi metodi non restituiscono il numero di righe scritte. Close esce.

### Leggi le famose due righe

```vb
# Leggi le famose due righe
#
# Crea un oggetto per la lettura riga per riga di numeri interi e la scrittura in un file
# locale. La stessa chiamata File non apre il file.
#
# Object con i metodi Open(), Create(), Close(), WriteLn(value), ReadNumber(). Questo è un
# oggetto script, non un serial, non un testo di contenuto o un handle Integer. Si verificano
# errori di percorso/accesso durante l'apertura o la scrittura.

SUB Main()
    # Prima dell'esecuzione il file deve contenere due stringhe numeriche, come nell'esempio
    # precedente.
    # ReadNumber restituisce a turno il numero di ciascuna riga. 0 non dimostra il successo:
    # significa anche EOF o una stringa non valida.

    # Prima dell'esecuzione il file deve contenere due stringhe numeriche, come nell'esempio precedente.
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prima dell'esecuzione il file deve contenere due stringhe numeriche, come nell'esempio precedente.
- ReadNumber restituisce a turno il numero di ciascuna riga. 0 non dimostra il successo: significa anche EOF o una stringa non valida.

### Passa dalla scrittura alla lettura con lo stesso oggetto

```vb
# Passa dalla scrittura alla lettura con lo stesso oggetto
#
# Crea un oggetto per la lettura riga per riga di numeri interi e la scrittura in un file
# locale. La stessa chiamata File non apre il file.
#
# Object con i metodi Open(), Create(), Close(), WriteLn(value), ReadNumber(). Questo è un
# oggetto script, non un serial, non un testo di contenuto o un handle Integer. Si verificano
# errori di percorso/accesso durante l'apertura o la scrittura.

SUB Main()
    # Create sovrascrive un file di esempio separato, WriteLn sovrascrive 7.
    # Open chiude la modalità di scrittura e apre la modalità di lettura dall'inizio. value riceve
    # 7. Non è necessario creare un secondo oggetto File per lo stesso percorso.

    # Create sovrascrive un file di esempio separato, WriteLn sovrascrive 7.
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Create sovrascrive un file di esempio separato, WriteLn sovrascrive 7.
- Open chiude la modalità di scrittura e apre la modalità di lettura dall'inizio. value riceve 7. Non è necessario creare un secondo oggetto File per lo stesso percorso.

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
