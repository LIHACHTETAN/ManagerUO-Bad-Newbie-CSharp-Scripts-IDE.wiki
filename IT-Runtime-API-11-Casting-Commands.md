[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# Runtime API: comandi Cast

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-cast"></a>
### [UO.Cast](IT-UO-Topic-magic#uo-cast)

[Magia](IT-UO-Topic-magic)

Richiede l'uso di un incantesimo per nome. Esattamente un parametro: spellName, ad esempio UO.Cast("Heal"). Il bersaglio viene selezionato separatamente: con il mouse utilizzando il mirino visualizzato o tramite WaitTargetObject prima di Cast. Accettare una richiesta non conferma un effetto positivo.


<a id="api-uo-castability"></a>
### [UO.CastAbility](IT-UO-Topic-magic#uo-castability)

[Magia](IT-UO-Topic-magic)

Attiva/disattiva l'abilità attualmente selezionata dell'arma attuale tramite UseAbility: richiamare nuovamente un'abilità già selezionata la deseleziona.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](IT-UO-Topic-magic#uo-casttoobject)

[Magia](IT-UO-Topic-magic)

Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numerico ID.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](IT-UO-Topic-magic#uo-isactivespellability)

[Magia](IT-UO-Topic-magic)

Controlla se il server ha segnalato lo stato attivo dell'abilità/incantesimo selezionato. Utile prima di riattivare un'abilità canalizzata. Non accende nulla, non lancia né seleziona un bersaglio.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](IT-UO-Topic-magic#uo-ticksspell)

[Magia](IT-UO-Topic-magic)

Legge il contrassegno salvato TicksSpell.
