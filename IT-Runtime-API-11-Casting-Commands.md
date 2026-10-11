[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API: comandi Cast

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-cast"></a>
### [UO.Cast](IT-UO-Topic-magic#uo-cast)

[Magia](IT-UO-Topic-magic)

Invia una richiesta per utilizzare un incantesimo/abilità. La forma stringa con un argomento restituisce 1 se il client accetta la richiesta e 0 se il nome è sconosciuto o rifiutato. Questa non è la conferma di un effetto riuscito sul server. Il modulo con destinazione prima mette in coda la destinazione, quindi invia l'azione. I moduli compatti con target=0/-1 cercano un carattere utilizzando i filtri; esplicito serial viene utilizzato direttamente. L'ultimo flag UO.Wait/waitTarget consente di attendere il consumo della coda di destinazione fino a 1000 ms; quando si verifica il timeout, viene restituito 0 e la coda viene cancellata. Il flag non è una durata in millisecondi.

<a id="api-uo-castability"></a>
### [UO.CastAbility](IT-UO-Topic-magic#uo-castability)

[Magia](IT-UO-Topic-magic)

Attiva un'abilità dell'arma tramite il suo nome o il numero ID. CastAbility è un alias di UseAbility. Restituisce 0 se ID non è valido/nessun carattere; Accettare una richiesta non garantisce un successo sul server.

<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](IT-UO-Topic-magic#uo-casttoobject)

[Magia](IT-UO-Topic-magic)

Queues/sets the object target and submits the spell through the ClassicUO cast bridge. The target UO.Wait is cancelled when the cast request itself is rejected so a failed `CastToObject` does not leave a stale target trap behind.

<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](IT-UO-Topic-magic#uo-isactivespellability)

[Magia](IT-UO-Topic-magic)

Restituisce true se l'incantesimo o l'abilità specificata è attualmente attiva sul personaggio, altrimenti false .

<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](IT-UO-Topic-magic#uo-ticksspell)

[Magia](IT-UO-Topic-magic)

Restituisce il valore memorizzato di UO.Timer al momento dell'accettazione della richiesta di cast. L'unità è un decimo di secondo; non conferma il risultato dell'incantesimo.
