[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Runtime API - Skills

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](EN-UO-Topic-skills#uo-getskillcap)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](EN-UO-Topic-skills#uo-getskillcurrentvalue)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](EN-UO-Topic-skills#uo-getskilllockstate)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](EN-UO-Topic-skills#uo-getskillvalue)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](EN-UO-Topic-skills#uo-setskilllockstate)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](EN-UO-Topic-skills#uo-skilllockstate)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](EN-UO-Topic-skills#uo-skillval)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](EN-UO-Topic-skills#uo-ticksskill)

[Skills](EN-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](EN-UO-Topic-skills#uo-useskill)

[Skills](EN-UO-Topic-skills)

Sends a request to use a spell/skill. The string form with one argument returns 1 if the client accepts the request and 0 if the name is unknown or rejected. This is not confirmation of a successful effect on the server. The form with target first queues the target, then dispatches the action. Compact forms with target=0/-1 search for a character using filters; explicit serial is used directly. The last flag UO.Wait/waitTarget enables waiting for the target queue to be consumed up to 1000 ms; when the timeout occurs, 0 is returned and the queue is cleared. The flag is not a duration in milliseconds.
