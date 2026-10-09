# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Ottiene un'immagine di uno Graphic dai file grafici installati Ultima Online e la restituisce in memoria nel formato BMP. Utile per controllare le risorse di gioco, le dimensioni delle icone, leggere il colore dei pixel e confrontare le versioni colorate di un oggetto. Il comando in sé non apre una finestra, salva un file o cerca elementi nel mondo.

## Sintassi esatta

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## Parametri

- `ObjType` — Obbligatorio Graphic/type dalla sezione static art: intero 0..65535, stringa con lo stesso numero o nome memorizzato AddType. Ad esempio, 0x0EED è l'arte di una pila d'oro. Questo non è il serial dell'articolo, non la coordinata map/tile e non il numero di animazione del corpo. Per ottenere la grafica di un oggetto caricato, passa UO.GetType(item), dove item è il suo serial. Quando il numero type è fuori intervallo, si ottiene un array vuoto; un nome di stringa sconosciuto provoca un errore di conversione.
- `Hue` — Valore del colore intero obbligatorio: 0 — colori originali dell'arte; un valore positivo è hue dai file client. Sono accettabili stringhe numeriche, incluso il risultato UO.GetColor(item). Il valore è limitato all'intervallo 0..65535: il negativo diventa 0, troppo grande - in 65535. Qui -1 NON significa alcun colore. La grafica della bandiera PartialHue utilizza una colorazione parziale; per gli altri: completo. Il risultato di un particolare hue dipende dalla tabella dei colori caricata.

## Restituisce

Array è un array unidimensionale Integer, ogni elemento 0..255 rappresenta un byte del file BMP completo, a partire dall'intestazione. Indicizzazione con 0. Non è Boolean, non ID, non un percorso, non un oggetto Bitmap e non una matrice di colori RGB. Un array vuoto significa che il numero type non è valido, manca la grafica o i file di gioco richiesti non sono caricati. Controlla GetArrayLength prima di leggere il titolo; un array vuoto non è uguale al numero 0.

## Comportamento

- Sono richiesti esattamente due argomenti. La lettura viene eseguita dalle risorse locali del client, senza richiesta al server. Non è richiesta l'esistenza di un oggetto nel mondo. Per mobile, un numero da GetType significa body; qui lo stesso numero indirizza una sezione di risorse diversa e non fornisce un'immagine dell'animazione del personaggio.
- Formato risultato: 24-bit BMP non compresso. Byte [0]=66 e [1]=77 - BM; [2..5] - dimensione dell'intero file; [10..13] - l'inizio dei pixel, ora 54; [14..17] - dimensione dell'intestazione DIB, ora 40; [18..21] - larghezza; [22..25] - altezza positiva; [26..27] - Piano 1; [28..29] - 24 bit. I numeri multibyte vengono scritti little-endian.
- Ogni pixel occupa tre byte nell'ordine B, G, R. Le righe vanno dal basso verso l'alto e sono riempite con zero byte fino a un multiplo di 4. Lunghezza stringa = Int((width * 3 + 3) / 4) * 4. Per le coordinate x,y dall'angolo in alto a sinistra, offset = 54 + (height - 1 - y) * stride + x * 3. Controllare i limiti e le dimensioni dell'array prima di accedere.
- La trasparenza della grafica originale non è preservata: BMP qui non contiene alpha. Lo sfondo trasparente diventa nero ed è impossibile distinguerlo dal pixel nero originale. Lo screenshot, il ridimensionamento della finestra di gioco, la luce, il raggio di visibilità e le coordinate degli oggetti non sono coinvolti.
- Per ogni chiamata viene generato un array di immagini. Se hai bisogno di grafica più volte, salva il risultato in una variabile ed elaboralo di nuovo. Non chiamare il caricamento/colorazione per ogni pixel all'interno del ciclo. Gli stessi parametri e i file invariati danno lo stesso risultato; non è necessario che hue diversi modifichino ogni pixel, soprattutto con PartialHue.
- Un vero .bmp richiede l'output binario di byte esatti senza codifica del testo. Uno File.WriteLine o JsonSave normale non crea uno BMP. Gli esempi seguenti elaborano l'array in memoria e non promettono la presenza dell'inesistente File.WriteBytes.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Converte da ObjType a ResolveType, Hue mediante conversione numerica. Chiama bridge.GetStaticArt.

Ogni risultato byte si trasforma in uno Integer all'interno di uno BASIC Array.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

Nello streaming del gioco controlla type e il caricamento delle risorse. Aggiunge l'offset della partizione static art, quindi legge ArtInfo.

Se non sono presenti pixel, restituisce un int[] vuoto. Il positivo width/height viene utilizzato per l'intestazione BMP.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

Intestazioni dei moduli per byte 54; limiti hue, tiene conto di PartialHue. Percorre le righe in ordine inverso e scrive BGR con allineamento.

Restituisce l'intero 24-bit BMP come int[]; la trasparenza dei pixel non viene trasferita nel formato di output.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

Questa è una conversione locale di una risorsa in un array di byte. Né la visualizzazione della finestra né il salvataggio su disco fanno parte del comando.


## Esempi

### Controlla la dimensione dell'icona prima di elaborarla tu stesso

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD; chiamare solo per l'intestazione selezionata.
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic oro; 0 - colore originale.
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # Ad esempio, la griglia è progettata per ospitare immagini fino a 64x64.
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjType=0x0EED seleziona la risorsa, Hue=0 lascia i colori originali. L'array viene controllato prima di leggere gli offset 18 e 22. 64 è il limite dell'esempio, non un limite di comando.
- ArtSizeField è una funzione utente BASIC, non un comando UO. Aggiunge quattro byte con i pesi 1, 256, 65536, 16777216. Lo script ti aiuta a scegliere la dimensione della tua cella; Non crea automaticamente un gump.

### Calcola il pixel RGB tenendo conto delle righe invertite BMP

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int arrotonda per difetto; la riga viene riempita con un multiplo di 4 byte.
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # In BMP l'ordine è BGR e il risultato della funzione è il numero 0xRRGGBB.
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetStaticArt restituisce BMP; ArtPixelRGB è una funzione di esempio separata per questo formato. x=0,y=0 indica il pixel in alto a sinistra dell'immagine, non le coordinate mondiali. La sostituzione height-1-y è necessaria a causa dell'ordine delle linee dal basso verso l'alto.
- La funzione restituisce RGB Integer 0..16777215 e utilizza -1 solo come indicatore dell'assenza di un pixel. Il nero 0 è un colore valido, non False e non è un errore. Pertanto il controllo IF rgb < 0 è separato da IF rgb = 0.

### Confronta la versione originale e quella dipinta della stessa arte

```vb
SUB Main()
    # Carichiamo due array una volta e non all'interno di un ciclo.
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # Saltiamo il titolo; confrontare i dati dell'immagine.
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x1F03 - Graphic vesti; 0 e 0x0044 - hue originali e selezionati. Lo stesso Graphic offre le stesse dimensioni. Se il risultato è vuoto, il confronto non inizia.
- changed conta diversi byte di canali di colore, non oggetti o il numero di pixel. Un pixel può cambiare fino a tre byte. PartialHue, la tabella dei colori e i colori originali possono lasciare invariata parte o tutta l'immagine; questa non è la prova di un errore di squadra.

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
