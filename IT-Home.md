[Українська](Home) · [Русский](RU-Home) · [English](EN-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ManagerUO — Bad Newbie & C# Scripts IDE

[ManagerUO V70.0.2 Rev 14](IT-Rev14-Guide)


## Iniziare

- [Installazione e composizione](IT-Installation)
- [Primo script C#](IT-CSharp-Quick-Start)
- [Editor e suggerimenti](IT-CSharp-IDE)
- [C# libreria lingua e standard](IT-CSharp-Language-Manual)
- [AutoLoad e direttore](IT-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [Comandi UO per attività](IT-UO-API-by-Topic) — Movimento, bersagli, diario e altre attività.
- [Comandi UO dalla A alla Z](IT-Runtime-API-Alphabetical-Index) — Cerca un comando per nome esatto.
- [Esempi](IT-Examples-and-Recipes)

## Client e mondo di gioco

- [BadNewbie](IT-Bad-Newbie-Features)
- [Profili e impostazioni](IT-Settings-and-Profiles)
- [Cataloghi e directory](IT-Reference-Catalogs)
- [Guide di gioco multilingue](IT-Languages)

## Libro di consultazione completo dei progetti

[Riferimento completo dei costrutti C#](IT-CSharp-Complete-Reference) - parole chiave, operatori e direttive con esempi completi separati.

- [EnhancedMap: server, partecipanti e mappa condivisa](IT-Settings-Enhanced-Map)






[Info / Hide / Mount / Global](IT-Information-and-Shared-Globals)

[Modalità dei comandi e IDE offline](IT-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

[Manager: finestre, registri e mappa](IT-Manager-Workspace-and-Journals)

[Errori di Manager, del client e degli script](IT-Errors)
[Lavorare con una sessione di Manager](IT-Session-Workflow)
