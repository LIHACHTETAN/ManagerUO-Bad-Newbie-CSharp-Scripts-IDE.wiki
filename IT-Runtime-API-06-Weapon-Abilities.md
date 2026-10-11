[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# Runtime API - Abilità delle armi

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](IT-UO-Topic-combat#uo-getabilityid)

[Combattimento](IT-UO-Topic-combat)

Risolve il nome dell'abilità di un'arma nel suo numero ID tramite il catalogo delle abilità del client. Per la conversione inversa, utilizzare GetAbilityName.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](IT-UO-Topic-combat#uo-getabilityname)

[Combattimento](IT-UO-Topic-combat)

Restituisce il nome dell'abilità dell'arma in ID, iniziando con 1. Sconosciuto ID restituisce la stringa vuota.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](IT-UO-Topic-combat#uo-getactiveability)

[Combattimento](IT-UO-Topic-combat)

Restituisce il nome dell'abilità di combattimento attualmente attiva del personaggio come una stringa.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](IT-UO-Topic-combat#uo-getweaponabilities)

[Combattimento](IT-UO-Topic-combat)

Restituisce una serie di abilità positive dell'arma ID del personaggio attuale. La bandiera dell'abilità attiva viene rimossa da ID. Se non sono presenti personaggi/abilità, l'array è vuoto.

<a id="api-uo-useability"></a>
### [UO.UseAbility](IT-UO-Topic-combat#uo-useability)

[Combattimento](IT-UO-Topic-combat)

Attiva un'abilità dell'arma tramite il suo nome o il numero ID. CastAbility è un alias di UseAbility. Restituisce 0 se ID non è valido/nessun carattere; Accettare una richiesta non garantisce un successo sul server.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](IT-UO-Topic-combat#uo-useprimaryability)

[Combattimento](IT-UO-Topic-combat)

Attiva l'abilità dell'arma primaria dell'arma attualmente equipaggiata.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](IT-UO-Topic-combat#uo-usesecondaryability)

[Combattimento](IT-UO-Topic-combat)

Attiva l'abilità dell'arma secondaria dell'arma attualmente equipaggiata.
