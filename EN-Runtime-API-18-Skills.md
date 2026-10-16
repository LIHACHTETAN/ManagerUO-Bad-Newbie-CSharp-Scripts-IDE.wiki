[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Runtime API - Skills

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](EN-UO-Topic-skills#uo-getskillcap)

[Skills](EN-UO-Topic-skills)

Reads the skill limit received from the server.


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](EN-UO-Topic-skills#uo-getskillcurrentvalue)

[Skills](EN-UO-Topic-skills)

Reads the effective value of the skill with modifiers.


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](EN-UO-Topic-skills#uo-getskilllockstate)

[Skills](EN-UO-Topic-skills)

Reads the local skill change mode.


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](EN-UO-Topic-skills#uo-getskillvalue)

[Skills](EN-UO-Topic-skills)

Reads the base value of the skill without modifiers.


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](EN-UO-Topic-skills#uo-setskilllockstate)

[Skills](EN-UO-Topic-skills)

Requests a change to skill mode.


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](EN-UO-Topic-skills#uo-skilllockstate)

[Skills](EN-UO-Topic-skills)

Requests a change to skill mode.


<a id="api-uo-skillval"></a>
### [UO.SkillVal](EN-UO-Topic-skills#uo-skillval)

[Skills](EN-UO-Topic-skills)

Reads the legacy value of a skill or its mode/growth.


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](EN-UO-Topic-skills#uo-ticksskill)

[Skills](EN-UO-Topic-skills)

Reads the saved mark TicksSkill.


<a id="api-uo-useskill"></a>
### [UO.UseSkill](EN-UO-Topic-skills#uo-useskill)

[Skills](EN-UO-Topic-skills)

Asks the server to use the skill by name. Exactly one parameter: skillName. UO.UseSkill("Hiding") tries to hide his own character. If the skill needs a target, select it with the game sight or in advance with a separate command WaitTargetObject.
