[Українська](Script-Gameplay-Settings) · [English](EN-Script-Gameplay-Settings) · [Русский](RU-Script-Gameplay-Settings) · [Deutsch](DE-Script-Gameplay-Settings) · [Français](FR-Script-Gameplay-Settings) · [Italiano](IT-Script-Gameplay-Settings) · [Español](ES-Script-Gameplay-Settings) · [繁體中文](ZH-TW-Script-Gameplay-Settings) · [日本語](JA-Script-Gameplay-Settings) · [한국어](KO-Script-Gameplay-Settings)

# Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. La regola dei valori iniziali riguarda un normale nuovo avvio; un UO.Exec("exec Name") annidato copia le impostazioni correnti dello script chiamante e un contesto di avvio fornito esplicitamente conserva la propria istantanea.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Questa è un’impostazione condivisa dell’host per il personaggio o la sessione corrente, un’eccezione esplicita alle impostazioni locali di esecuzione. Script e chat modificano la stessa configurazione convalidata.

La politica appartiene alla sessione e a finestre concrete del server, non al Profile grafico. Rimane dopo la fine dello script e il distacco della GUI; il comando corrispondente, la chiusura della finestra o la reimpostazione del mondo la rimuove.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

## Valore iniziale

Nuove configurazioni: visibilità 18 per GUI e script, perimetro grafico 14, IgnoreStamina=true in configurazioni separate, IgnoreDistance=false e pausa alla disconnessione=false. I valori salvati esplicitamente restano invariati. I parametri espliciti, incluso moveThroughNPC, non sono sostituiti da impostazioni della GUI.

## Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

## Parametri

C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

| UO | Scopo | Valore iniziale |
| --- | --- | --- |
| [UO.AutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) | selezione del file iniziale | `"autoload.csx"` |
| [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) | ritardo degli acquisti automatici | `3` |
| [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) | acquisto automatico | `false` |
| [UO.AutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uoautobuylists) | elenchi di regole di acquisto | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) | regole di acquisto | `[]` |
| [UO.AutoCloseDoorDelayMs](IT-UO-Topic-gameplay-settings#uoautoclosedoordelayms) | ritardo di chiusura delle porte | `0` |
| [UO.AutoCloseDoors](IT-UO-Topic-gameplay-settings#uoautoclosedoors) | chiusura delle porte dietro al giocatore | `false` |
| [UO.AutoLootBagSerial](IT-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) | borsa di destinazione del bottino | `0` |
| [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) | ritardo di raccolta del bottino | `600` |
| [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) | raccolta automatica del bottino | `false` |
| [UO.AutoLootFromGround](IT-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) | raccolta da terra | `false` |
| [UO.AutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uoautolootlists) | elenchi di regole del bottino | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoLootRange](IT-UO-Topic-gameplay-settings-Part-2#uoautolootrange) | raggio di raccolta | `2` |
| [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uoautolootrules) | regole del bottino | `[]` |
| [UO.AutoNavigateAroundObstacles](IT-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) | aggiramento degli ostacoli per Step | `false` |
| [UO.AutoSellDelay](IT-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) | ritardo delle vendite automatiche | `3` |
| [UO.AutoSellEnabled](IT-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) | vendita automatica | `false` |
| [UO.AutoSellLists](IT-UO-Topic-gameplay-settings-Part-2#uoautoselllists) | elenchi di regole di vendita | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoSellRules](IT-UO-Topic-gameplay-settings-Part-2#uoautosellrules) | regole di vendita | `[]` |
| [UO.ObstacleLookAhead](IT-UO-Topic-gameplay-settings#uoobstaclelookahead) | controllo anticipato del percorso | `3` |
| [UO.ObstacleScanDistance](IT-UO-Topic-gameplay-settings#uoobstaclescandistance) | budget laterale di aggiramento | `2` |
| [UO.ViewRange](IT-UO-Topic-gameplay-settings#uoviewrange) | distanza di visibilità richiesta | `18` |
| [UO.IgnoreDistanceCheck](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) | esclusione del controllo locale della distanza | `false` |
| [UO.IgnoreStaminaCheck](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) | esclusione della soglia locale di resistenza | `true` |
| [UO.KeepGumpOpen](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) | mantenimento di una finestra di gioco aperta | `null` |
| [UO.YokoAutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) | selezione del file iniziale | `"autoload.csx"` |
| [UO.YokoCommandPrefix](IT-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) | prefisso dei comandi in chat | `","` |
| [UO.YokoPauseScriptsOnDisconnect](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) | pausa dopo la perdita di connessione | `false` |
| [UO.YokoSingleProcedureExecution](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) | ammissione di una sola procedura | `false` |
| [UO.YokoSingleProcedurePerFile](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) | esecuzione sequenziale delle procedure di un file | `false` |

## Comportamento reale

Il client invia una richiesta di distanza `0xC8`: il massimo fra GUI, script attivi e distanza esplicita della chat. Alla fine del proprietario la richiesta viene rimossa. La risposta del server limita gli oggetti conservati senza riscrivere i valori richiesti. `FindDistance` è separato.

Per questa esecuzione true imposta `moveCheckStamina=0`, false imposta 1. Il passaggio fra personaggi usa la soglia distinta `moveThroughNPC`, non sostituita da GUI IgnoreStamina. Il server può rifiutare il movimento.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

Il controller ricorda una porta attraversata e le impostazioni del proprietario. Chiude solo una porta osservata aperta da una posizione raggiungibile. Stop annulla le azioni pendenti; il ritardo non modifica le regole del server.

[Manager: finestre, registri e mappa](IT-Manager-Workspace-and-Journals)
