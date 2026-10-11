[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# Runtime API — Flag di stato

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-alive"></a>
### [UO.Alive](IT-API-UO-Alive)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-dead"></a>
### [UO.Dead](IT-API-UO-Dead)

[Carattere](IT-UO-Topic-character)

Restituisce true se il personaggio è morto, false altrimenti.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](IT-API-UO-GetAlive)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getdead"></a>
### [UO.GetDead](IT-API-UO-GetDead)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](IT-API-UO-GetHidden)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](IT-API-UO-GetPoisoned)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-hidden"></a>
### [UO.Hidden](IT-API-UO-Hidden)

[Carattere](IT-UO-Topic-character)

il cellulare è nascosto, usa IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](IT-API-UO-IsAlive)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-isdead"></a>
### [UO.IsDead](IT-API-UO-IsDead)

[Carattere](IT-UO-Topic-character)

il cellulare è morto, altrimenti false.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](IT-API-UO-IsHidden)

[Carattere](IT-UO-Topic-character)

il cellulare è nascosto (invisibile), false altrimenti.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](IT-API-UO-IsPoisoned)

[Carattere](IT-UO-Topic-character)

il cellulare è avvelenato, false altrimenti.

<a id="api-uo-poison"></a>
### [UO.Poison](IT-API-UO-Poison)

[Carattere](IT-UO-Topic-character)

Applica l'avvelenamento da abilità alla bottiglia di veleno e all'oggetto.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](IT-API-UO-Poisoned)

[Carattere](IT-UO-Topic-character)

Restituisce true se il proprio personaggio è attualmente avvelenato, altrimenti false .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](IT-API-UO-TicksDead)

[Carattere](IT-UO-Topic-character)

Alla prima lettura nello stato di morte, memorizza UO.Timer e restituisce quell'etichetta. Si tratta di decimi di secondo, non della durata dal momento della morte; l'assenza di un decesso registrato dà 0.
