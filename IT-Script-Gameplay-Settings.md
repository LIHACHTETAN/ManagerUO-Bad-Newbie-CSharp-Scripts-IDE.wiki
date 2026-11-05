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
| [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) | ritardo degli acquisti automatici | `3` |
| [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) | acquisto automatico | `false` |
| [UO.BackNewbieAutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) | elenchi di regole di acquisto | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) | regole di acquisto | `[]` |
| [UO.BackNewbieAutoCloseDoorDelayMs](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) | ritardo di chiusura delle porte | `0` |
| [UO.BackNewbieAutoCloseDoors](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) | chiusura delle porte dietro al giocatore | `false` |
| [UO.BackNewbieAutoLootBagSerial](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) | borsa di destinazione del bottino | `0` |
| [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) | ritardo di raccolta del bottino | `600` |
| [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) | raccolta automatica del bottino | `false` |
| [UO.BackNewbieAutoLootFromGround](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) | raccolta da terra | `false` |
| [UO.BackNewbieAutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) | elenchi di regole del bottino | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoLootRange](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) | raggio di raccolta | `2` |
| [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) | regole del bottino | `[]` |
| [UO.BackNewbieAutoNavigateAroundObstacles](IT-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) | aggiramento degli ostacoli per Step | `false` |
| [UO.BackNewbieAutoSellDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) | ritardo delle vendite automatiche | `3` |
| [UO.BackNewbieAutoSellEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) | vendita automatica | `false` |
| [UO.BackNewbieAutoSellLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) | elenchi di regole di vendita | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.BackNewbieAutoSellRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) | regole di vendita | `[]` |
| [UO.BackNewbieObstacleLookAhead](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) | controllo anticipato del percorso | `3` |
| [UO.BackNewbieObstacleScanDistance](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) | budget laterale di aggiramento | `2` |
| [UO.BackNewbieViewRange](IT-UO-Topic-gameplay-settings#uobacknewbieviewrange) | distanza di visibilità richiesta | `18` |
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
