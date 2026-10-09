# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Riproduce un file audio locale.

## Sintassi esatta

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## Parametri

- `file` — Percorso del file audio. Il percorso assoluto viene mantenuto, il percorso relativo viene risolto da CUOEnviroment.ExecutablePath. L'estensione stessa non è controllata: il file legge SoundEffect.FromStream.
- `FileName` — Percorso del file audio. Il percorso assoluto viene mantenuto, il percorso relativo viene risolto da CUOEnviroment.ExecutablePath. L'estensione stessa non è controllata: il file legge SoundEffect.FromStream.

## Restituisce

Integer Boolean: 1 - sound.Play() accettato, 0 - nessun file, errore di riproduzione o errore rilevato. Questa non è la fine della riproduzione.

## Comportamento

- Bridge apre il file per la lettura, decodifica SoundEffect.FromStream, memorizza i suoni ricevuti in un elenco limitato _sounds ed elimina/Dispose quelli vecchi quando viene raggiunto il limite.
- Se un file/errore non esiste, viene visualizzato un messaggio, il risultato è 0. Il comando non attende la fine del suono e non trasferisce il file sul server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. PlayWav

Riproduce un file audio locale.

Bridge apre il file per la lettura, decodifica SoundEffect.FromStream, memorizza i suoni ricevuti in un elenco limitato _sounds ed elimina/Dispose quelli vecchi quando viene raggiunto il limite.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `PlayWav`.

#### 2. PlayWav

Bridge apre il file per la lettura, decodifica SoundEffect.FromStream, memorizza i suoni ricevuti in un elenco limitato _sounds ed elimina/Dispose quelli vecchi quando viene raggiunto il limite.

Integer Boolean: 1 - sound.Play() accettato, 0 - nessun file, errore di riproduzione o errore rilevato. Questa non è la fine della riproduzione.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PlayWav`.

Se un file/errore non esiste, viene visualizzato un messaggio, il risultato è 0. Il comando non attende la fine del suono e non trasferisce il file sul server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Riproduce un file audio locale.
#
# Integer Boolean: 1 - sound.Play() accettato, 0 - nessun file, riproduzione interrotta o rilevata
# errore. Questa non è la fine della riproduzione.

Sub Main()
    # Riproduce un file audio locale.

    # Riproduce un file audio locale.
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Riproduce un file audio locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Riproduce un file audio locale.
#
# Integer Boolean: 1 - sound.Play() accettato, 0 - nessun file, riproduzione interrotta o rilevata
# errore. Questa non è la fine della riproduzione.

Sub Main()
    # Bridge apre il file per la lettura, decodifica SoundEffect.FromStream, memorizza i suoni ricevuti
    # elenco _sounds limitato ed elimina/Dispose quelli vecchi quando viene raggiunto il limite.

    # Bridge apre il file per la lettura, decodifica SoundEffect.FromStream, memorizza i suoni ricevuti in un elenco limitato _sounds ed elimina/Dispose quelli vecchi quando viene raggiunto il limite.
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge apre il file per la lettura, decodifica SoundEffect.FromStream, memorizza i suoni ricevuti in un elenco limitato _sounds ed elimina/Dispose quelli vecchi quando viene raggiunto il limite.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Riproduce un file audio locale.
#
# Integer Boolean: 1 - sound.Play() accettato, 0 - nessun file, riproduzione interrotta o rilevata
# errore. Questa non è la fine della riproduzione.

Sub Main()
    # Se un file/errore non esiste, viene visualizzato un messaggio, il risultato è 0. La squadra non aspetta la fine
    # audio e non trasferisce il file sul server.

    # Se un file/errore non esiste, viene visualizzato un messaggio, il risultato è 0. Il comando non attende la fine del suono e non trasferisce il file sul server.
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Se un file/errore non esiste, viene visualizzato un messaggio, il risultato è 0. Il comando non attende la fine del suono e non trasferisce il file sul server.

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
