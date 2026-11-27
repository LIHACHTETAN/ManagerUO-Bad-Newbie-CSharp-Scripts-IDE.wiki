[Українська](Command-Modes-and-Offline-IDE) · [Русский](RU-Command-Modes-and-Offline-IDE) · [English](EN-Command-Modes-and-Offline-IDE) · [Deutsch](DE-Command-Modes-and-Offline-IDE) · [Français](FR-Command-Modes-and-Offline-IDE) · [Italiano](IT-Command-Modes-and-Offline-IDE) · [Español](ES-Command-Modes-and-Offline-IDE) · [繁體中文](ZH-TW-Command-Modes-and-Offline-IDE) · [日本語](JA-Command-Modes-and-Offline-IDE) · [한국어](KO-Command-Modes-and-Offline-IDE)

# Modalità dei comandi e IDE offline

Il contesto determina la visualizzazione: i comandi della chat grafica aprono una tabella con campi, valori, Ctrl+C e scorrimento. Gli script C# ricevono testo senza finestre o mirino, anche con il gioco aperto. Sono disponibili solo i dati noti al client.

Info e InfoTile senza argomenti attivano il mirino nella chat grafica. In uno script Info() legge l’ultimo oggetto bersaglio o il giocatore; InfoTile() il terreno sotto il giocatore. serial, type e coordinate selezionano un elemento preciso. Il terzo argomento di InfoTile(x,y,map) è la mappa.

InfoGump() legge l’ultima finestra attiva del server o del client. ID o indice seleziona una finestra; last, LastGump e Last Gump indicano l’ultima. InfoGumps restituisce l’elenco senza gli ispettori. Solo i comandi grafici aprono la tabella.

Hide nasconde localmente un oggetto caricato senza usare Hiding. Resend/Resync annulla questa modifica e ripristina la precedente visualizzazione, anche dopo più Hide. I dati e il flag Hidden del server non cambiano.

Manager include C# IDE, API Manual e SessionHost. Non serve una cartella Full_Client accanto. Con Client l’editor esterno usa la stessa sessione senza un nuovo accesso. Modifica, verifica C#, compilazione, decompilazione e guida funzionano offline; le azioni di gioco richiedono un mondo attivo. Le impostazioni sono in Game Manager.

```text
#InfoTile
#UO.InfoTile()
#InfoGump
#InfoGump LastGump
```

```csharp
string tileReport = UO.InfoTile(UO.GetX(), UO.GetY(), UO.GetWorldNum());
string gumpReport = UO.InfoGump();
UO.Print(tileReport);
UO.Print(gumpReport);
```

[UO.Resend()](IT-API-UO-Resend)

[Sessioni di gioco e riconnessione](IT-Sessions-and-Reconnect)
