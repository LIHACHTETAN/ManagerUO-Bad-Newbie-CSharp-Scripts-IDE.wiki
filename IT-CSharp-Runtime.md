[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# Motore di script C#

Il codice sorgente compila Roslyn. Lo script compilato esegue il solito .NET 10/CoreCLR.

<!-- CSharp-CACHE-START -->
Un campo statico appartiene al tipo ed è condiviso dalle sue istanze durante una singola esecuzione. Ogni avvio di `.csx`, `.cs` o `.csproj` isola i tipi definiti dall’utente e i loro campi statici; la cache del codice compilato non conserva questi campi tra gli avvii. I dati statici delle librerie .NET e dell’host condivise rimangono comuni: non usarli per dati di un singolo personaggio.
<!-- CSharp-CACHE-END -->

I punti di annullamento vengono aggiunti alle istruzioni e ai cicli controllati. `finally` salva il rilascio delle risorse. Una chiamata di terze parti bloccante che non supporta l'annullamento non diventa automaticamente annullabile. Per lunghe attese, utilizzare `WaitAsync` e per operazioni asincrone native, passare `Cancellation`.

Gli script compilati dinamicamente hanno le funzionalità del normale codice .NET. Le autorizzazioni di file e giochi API sono determinate dal processo locale e dalla sessione selezionata.

La richiesta di cancellazione è cooperativa. `Task.Delay` senza trasferimento `Cancellation`, in attesa di attività di terze parti e chiamata alla libreria senza supporto di annullamento può continuare dopo aver premuto `Stop`. Una volta effettuata la richiesta di cancellazione, sono vietate ulteriori attività di gioco di tale esecuzione; questo non forza la terminazione immediata di alcun codice .NET.
<!-- EXECUTION-OWNERSHIP -->

## Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## Espansione automatica dello stack

In Windows x64 il thread dedicato allo script riserva inizialmente 32 MiB di stack. Le pagine di memoria vengono assegnate quando sono usate. Se un punto di controllo rileva spazio insufficiente, il motore può riavviare l’esecuzione ancora valida con 64 MiB, quindi con 128 MiB. Lo script riparte dall’inizio e può ripetere operazioni esterne già eseguite.

`Stop`, una disconnessione o un cambio di sessione annulla un riavvio in attesa. Al limite di 128 MiB verificare la profondità della ricorsione e le grandi allocazioni sullo stack. Il controllo opera nei punti previsti del thread dedicato, prima dell’overflow.
