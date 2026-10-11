[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Durata API - Competenze

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](IT-UO-Topic-skills#uo-getskillcap)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](IT-UO-Topic-skills#uo-getskillcurrentvalue)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](IT-UO-Topic-skills#uo-getskilllockstate)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](IT-UO-Topic-skills#uo-getskillvalue)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](IT-UO-Topic-skills#uo-setskilllockstate)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](IT-UO-Topic-skills#uo-skilllockstate)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](IT-UO-Topic-skills#uo-skillval)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](IT-UO-Topic-skills#uo-ticksskill)

[Abilità](IT-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](IT-UO-Topic-skills#uo-useskill)

[Abilità](IT-UO-Topic-skills)

Invia una richiesta per utilizzare un incantesimo/abilità. La forma stringa con un argomento restituisce 1 se il client accetta la richiesta e 0 se il nome è sconosciuto o rifiutato. Questa non è la conferma di un effetto riuscito sul server. Il modulo con destinazione prima mette in coda la destinazione, quindi invia l'azione. I moduli compatti con target=0/-1 cercano un carattere utilizzando i filtri; esplicito serial viene utilizzato direttamente. L'ultimo flag UO.Wait/waitTarget consente di attendere il consumo della coda di destinazione fino a 1000 ms; quando si verifica il timeout, viene restituito 0 e la coda viene cancellata. Il flag non è una durata in millisecondi.
