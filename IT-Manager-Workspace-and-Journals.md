[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: finestre, registri e mappa

Manager e Full_Client condividono una sessione di gioco. Chiudere la finestra di gioco non la termina. Finestre, pannelli selezionati, filtri e bozze vengono salvati in Game Manager. Ripristinare una bozza non la invia automaticamente.

La chat di gioco mostra messaggi del server, parlato, urla, gruppo, gilda, alleanza, sussurri, emote, incantesimi, chat GM e chat globale. Le caselle determinano le categorie visibili. La chat globale mostra canale e mittente.

Il registro degli script riunisce output, debug ed errori di esecuzione, inclusi `UO.Print`, `UO.AddToSystemJournal` e `UO.AddToSystemJournalEx`. Mostra l’output di una sessione di script attiva anche quando il personaggio è offline. La diagnostica del codice incompleto è in IDE Problems.

Nel campo messaggi di Manager, `/`, `\` e `|` inviano il testo a gruppo, gilda e alleanza. Per esempio, `/2 ciao` invia un messaggio privato al secondo membro del gruppo. L’invio è disponibile quando il personaggio selezionato è in gioco.

Imposta le ultime righe per ogni registro, per esempio 50 o 100. Le nuove righe sostituiscono le più vecchie. 0 disattiva questa riduzione; il limite protettivo è 2000 righe per personaggio. Anche la vista di tutti i personaggi mostra le ultime N righe, mantenendo separate le cronologie. Le impostazioni restano al riavvio; non viene inviato un comando per cancellare il diario di gioco.

La mappa del Manager mostra solo l’ultimo punto di morte per personaggio. La morte successiva sostituisce il punto precedente. Cambiare profili o livelli e riavviare non ripristina i vecchi indicatori.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [UO API](IT-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## Pannello BadNewbie: impostazioni indipendenti

Il pannello BadNewbie è disponibile nella barra laterale e nell’area di lavoro di Manager e può essere separato in una finestra. Il profilo selezionato dispone di 22 impostazioni indipendenti, tra cui ViewRange, AutoCloseDoors e IgnoreStaminaCheck. Modifica e salvataggio funzionano anche offline o con il modulo disattivato.

Sono valori predefiniti del motore per le esecuzioni future, separati dal Profile grafico del client. Gli script già attivi mantengono i propri valori. Lo stato indica l’applicazione immediata o differita. Revisioni e aggiornamenti tra finestre proteggono i dati più recenti e quelli di altri profili.

File portabile: `Game Manager/BadNewbie/<profileGuidN>.json`. All’avvio solo un file salvato esistente sostituisce i valori predefiniti; senza file restano quelli del motore. Vedere le [impostazioni di esecuzione](IT-Script-Gameplay-Settings).
