# Acquisto e vendita: proprietari delle regole e offerte del venditore

[Українська](Shop-Lists) · [English](EN-Shop-Lists) · [Русский](RU-Shop-Lists) · [Deutsch](DE-Shop-Lists) · [Français](FR-Shop-Lists) · [Italiano](IT-Shop-Lists) · [Español](ES-Shop-Lists) · [繁體中文](ZH-TW-Shop-Lists) · [日本語](JA-Shop-Lists) · [한국어](KO-Shop-Lists)

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

L’automazione dello script opera durante la sua esecuzione; il termine o Stop rimuove il controller. Nell’esempio 5000 è l’attesa in millisecondi durante cui aprire manualmente l’offerta del PNG desiderato. Configurare una regola non apre il negozio e non conferma una transazione.

Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione. Una nuova regola è abilitata, ma un elenco disabilitato non viene abilitato automaticamente. Il profilo grafico non cambia.

-1 o 65535 indica ogni colore;0 indica senza tinta. Per un colore esatto usare 0…65534.

Limite positivo di unità per offerta, massimo 65535. Zero o valori negativi eliminano la regola, diversamente da Amount=0 nel DTO tipizzato. Non è una scorta desiderata nello zaino.

Svuota le regole di acquisto/vendita del proprietario e disabilita entrambi gli automatismi. Definizioni degli elenchi e regole del bottino restano. Le richieste già inviate al server non vengono annullate.

Valore iniziale: Buy/Sell `color=-1`, `quantity=1`; Buy `maxPrice=0`, `name=""`.

C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

## Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

### regole di acquisto

```csharp
UO.BackNewbieAutoBuyRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoBuyLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

### regole di vendita

```csharp
UO.BackNewbieAutoSellRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoSellLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
```

### UO.GetShopList

```csharp
foreach (string row in UO.GetShopList())
    UO.Print(row);
```

[UO.AutoBuy](IT-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](IT-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](IT-UO-Topic-shops-vendors#uoautosell) · [UO.Buy](IT-UO-Topic-shops-vendors#uobuy) · [UO.Sell](IT-UO-Topic-shops-vendors#uosell) · [UO.ClearShopList](IT-UO-Topic-shops-vendors#uoclearshoplist) · [UO.GetShopList](IT-UO-Topic-shops-vendors#uogetshoplist) · [UO.SendShopReply](IT-UO-Topic-shops-vendors#uosendshopreply)
