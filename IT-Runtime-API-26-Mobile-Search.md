[Українська](Runtime-API-26-Mobile-Search) · [Русский](RU-Runtime-API-26-Mobile-Search) · [English](EN-Runtime-API-26-Mobile-Search) · [Deutsch](DE-Runtime-API-26-Mobile-Search) · [Français](FR-Runtime-API-26-Mobile-Search) · [Italiano](IT-Runtime-API-26-Mobile-Search) · [Español](ES-Runtime-API-26-Mobile-Search) · [繁體中文](ZH-TW-Runtime-API-26-Mobile-Search) · [日本語](JA-Runtime-API-26-Mobile-Search) · [한국어](KO-Runtime-API-26-Mobile-Search)

# Runtime API - Cerca caratteri

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-findbynotoriety"></a>
### [UO.FindByNotoriety](IT-UO-Topic-search#uo-findbynotoriety)

[Cerca](IT-UO-Topic-search)

Cerca un personaggio caricato per distanza e maschera di notorietà. Restituisce serial o 0. Accetta argomenti da 2 a 32: distanza e valori di notorietà fino a 31. La maschera può anche essere passata come stringa o array; Vengono applicati i filtri di ricerca generali.

<a id="api-uo-findmobile"></a>
### [UO.FindMobile](IT-UO-Topic-search-Part-2#uo-findmobile)

Trova il personaggio/creatura caricato più vicino utilizzando filtri di stringhe congiunte. Escluso il giocatore stesso.

Cerca cellulari ClassicUO caricati con filtri di stato/intervallo/verticale/direzione/tipo progressivamente più ristretti. La forma con zero argomenti equivale a tutti i filtri impostati su "all". Restituisce il mobile serial o 0 selezionato quando nessun mobile corrisponde.
