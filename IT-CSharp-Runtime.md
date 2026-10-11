[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# Motore di script C#

Il codice sorgente compila Roslyn. Lo script compilato esegue il solito .NET 10/CoreCLR.


Il codice preparato può essere utilizzato in più sessioni, ma gli oggetti e gli argomenti del gioco vengono passati separatamente per ogni esecuzione. La cache di compilazione non unisce i caratteri.

I punti di annullamento vengono aggiunti alle istruzioni e ai cicli controllati. `finally` salva il rilascio delle risorse. Una chiamata di terze parti bloccante che non supporta l'annullamento non diventa automaticamente annullabile. Per lunghe attese, utilizzare `WaitAsync` e per operazioni asincrone native, passare `Cancellation`.

Gli script compilati dinamicamente hanno le funzionalità del normale codice .NET. Le autorizzazioni di file e giochi API sono determinate dal processo locale e dalla sessione selezionata.

La richiesta di cancellazione è cooperativa. `Task.Delay` senza trasferimento `Cancellation`, in attesa di attività di terze parti e chiamata alla libreria senza supporto di annullamento può continuare dopo aver premuto `Stop`. Una volta effettuata la richiesta di cancellazione, sono vietate ulteriori attività di gioco di tale esecuzione; questo non forza la terminazione immediata di alcun codice .NET.
