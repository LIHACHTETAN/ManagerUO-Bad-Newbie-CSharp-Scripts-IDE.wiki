[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# Runtime API — Identificazione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](IT-UO-Topic-character#uo-charactertitle)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-charname"></a>
### [UO.CharName](IT-UO-Topic-character#uo-charname)

[Carattere](IT-UO-Topic-character)

Restituisce il nome del carattere corrente.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](IT-UO-Topic-character#uo-chartitle)

[Carattere](IT-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](IT-UO-Topic-character-Part-2#uo-getrace)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getsex"></a>
### [UO.GetSex](IT-UO-Topic-character-Part-3#uo-getsex)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-info"></a>
### [UO.Info](IT-UO-Topic-diagnostics-introspection#uo-info)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Senza argomento, consente al targeting locale di selezionare un oggetto o un personaggio caricato. Dopo la selezione, si apre la finestra Informazioni oggetto C# e vengono visualizzate le informazioni nel registro. Il modulo Info(serial) visualizza immediatamente il testo sull'oggetto specificato nel registro e non apre l'ispettore. Se la selezione interattiva non è disponibile, il modulo senza argomento utilizza lasttarget. Per le tessere terrestri e statiche utilizzare InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](IT-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Registra il colore dell'oggetto in formato esadecimale 0xHHHH. Senza argomenti, viene utilizzato lasttarget; non esiste alcun valore di ritorno.

<a id="api-uo-race"></a>
### [UO.Race](IT-UO-Topic-character-Part-4#uo-race)

[Carattere](IT-UO-Topic-character)

Restituisce la razza del personaggio come valore numerico (dalle informazioni estese sullo stato).

<a id="api-uo-sex"></a>
### [UO.Sex](IT-UO-Topic-character-Part-4#uo-sex)

[Carattere](IT-UO-Topic-character)

Restituisce il sesso del carattere corrente.
