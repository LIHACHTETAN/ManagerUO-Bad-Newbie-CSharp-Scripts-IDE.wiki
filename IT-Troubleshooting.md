[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Risoluzione dei problemi

## Il file non verrà eseguito

Salvalo come `.csx`, esegui Validate e correggi la diagnostica Roslyn. Il codice va dall'alto verso il basso; la classe `Program` non è necessaria.

## Nessun suggerimento

Utilizza C# Scripts IDE della sessione completa connessa. Verifica che il file sia riconosciuto come script C#. I suggerimenti provengono da Roslyn tramite il bridge di sessione.

## Smettere di attendere il completamento dell'operazione

Utilizza `WaitAsync` e passa `Cancellation` alle operazioni asincrone. Non è necessario un blocco arbitrario della chiamata di terze parti per supportare la cancellazione.

## Manager e client autonomo sono diversi

Controllare il profilo selezionato, la sessione e le directory di installazione. Non mischiare file eseguibili di assembly diversi. [Composizione](IT-Installation)
