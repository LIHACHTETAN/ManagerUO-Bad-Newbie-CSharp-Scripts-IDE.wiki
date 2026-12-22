[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Risoluzione dei problemi

[Sessioni di gioco e riconnessione](IT-Session-Workflow) · [Numeri degli errori e risoluzione dei problemi](IT-Errors)

## Il file non verrà eseguito

Salvalo come `.csx`, esegui Validate e correggi la diagnostica Roslyn. Il codice va dall'alto verso il basso; la classe `Program` non è necessaria.

## Nessun suggerimento

Apri il file come script C# in C# Scripts IDE. Roslyn offre suggerimenti e convalida anche nell’editor offline di Manager.

## Smettere di attendere il completamento dell'operazione

Utilizza `WaitAsync` e passa `Cancellation` alle operazioni asincrone. Non è necessario un blocco arbitrario della chiamata di terze parti per supportare la cancellazione.

## Manager e client autonomo sono diversi

Controllare il profilo selezionato, la sessione e le directory di installazione. Non mischiare file eseguibili di assembly diversi. [Composizione](IT-Installation)

<!-- MANAGER-WORKFLOW-REV10 -->

## Personaggi o file mancanti nell’IDE C#

1. Aprire l’IDE dall’istanza ManagerUO corretta e selezionare il profilo. Verificare il permesso del modulo C# per la sessione. La casella di visualizzazione governa l’interfaccia dell’editor.
2. Controllare la cartella Autoload del profilo. ManagerUO salva l’elenco dei file caricati per profilo in `Game Manager/ScriptWorkspaces`. Le esecuzioni attive e il loro stato compaiono nell’elenco delle esecuzioni.
3. Verificare la connessione del personaggio. L’editor offline consente di modificare e compilare. Le azioni nel mondo di gioco richiedono una sessione attiva.

[Impostazioni dei profili](IT-Settings-and-Profiles) · [Sessioni di ManagerUO](IT-Session-Workflow)
