# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Salva un'istantanea della finestra grafica del client.

## Sintassi esatta

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## Parametri

- `name` — Nome file facoltativo. .jpg/.jpeg seleziona JPEG, altro/nessuno – PNG. Le directory dal nome vengono rimosse; Viene utilizzato solo il nome di base.
- `file` — Nome file facoltativo. .jpg/.jpeg seleziona JPEG, altro/nessuno – PNG. Le directory dal nome vengono rimosse; Viene utilizzato solo il nome di base.
- `quality` — Integer opzionale, 100 predefinito, limitato a 1..100. Interessa JPEG; PNG non utilizza lossy quality.
- `includeUI` — Boolean opzionale, TRUE predefinito. FALSE disegna il mondo/l'illuminazione senza UI.

## Restituisce

Integer Boolean: 1 - file immagine salvato, 0 - errore di acquisizione/scrittura. Senza una finestra grafica, RequireGameView genera un errore prima di TakeScreenshot.

## Comportamento

- TakeScreenshot scrive su ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente un nome in base alla data se è vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.
- Da UI si legge backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Snap

Salva un'istantanea della finestra grafica del client.

TakeScreenshot scrive su ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente un nome in base alla data se è vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Snap`.

#### 2. Snap

TakeScreenshot scrive su ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente un nome in base alla data se è vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.

Da UI si legge backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Snap`.

#### 3. TakeScreenshot

Da UI si legge backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

Integer Boolean: 1 - file immagine salvato, 0 - errore di acquisizione/scrittura. Senza una finestra grafica, RequireGameView genera un errore prima di TakeScreenshot.

Fonte del progetto: `src/ClassicUO.Client/GameController.cs`; funzione `TakeScreenshot`.

Da UI si legge backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Salva un'istantanea della finestra grafica del client.
#
# Integer Boolean: 1 - file immagine salvato, 0 - errore di acquisizione/scrittura. Senza finestra grafica
# RequireGameView genera un errore prima di TakeScreenshot.

Sub Main()
    # Salva un'istantanea della finestra grafica del client.

    # Salva un'istantanea della finestra grafica del client.
    UO.Print(UO.Snap())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva un'istantanea della finestra grafica del client.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Salva un'istantanea della finestra grafica del client.
#
# Integer Boolean: 1 - file immagine salvato, 0 - errore di acquisizione/scrittura. Senza finestra grafica
# RequireGameView genera un errore prima di TakeScreenshot.

Sub Main()
    # TakeScreenshot scrive su ExecutablePath/Data/Client/Screenshots, cancella i caratteri non validi
    # nome, seleziona automaticamente un nome in base alla data se è vuoto, aggiunge _2/_3 se esiste un file esistente.
    # Non viene utilizzato un percorso assoluto arbitrario.

    # TakeScreenshot scrive su ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente un nome in base alla data se è vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- TakeScreenshot scrive su ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente un nome in base alla data se è vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Salva un'istantanea della finestra grafica del client.
#
# Integer Boolean: 1 - file immagine salvato, 0 - errore di acquisizione/scrittura. Senza finestra grafica
# RequireGameView genera un errore prima di TakeScreenshot.

Sub Main()
    # Da UI si legge backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG si imposta temporaneamente
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY con restauro; PNG SaveAsPng. Errori all'interno di TakeScreenshot
    # log e fornisci 0.

    # Da UI si legge backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Da UI si legge backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
