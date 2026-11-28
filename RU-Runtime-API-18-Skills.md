[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Runtime API — Навыки

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](RU-UO-Topic-skills#uo-getskillcap)

[Навыки](RU-UO-Topic-skills)

Читает предел навыка, полученный от сервера.


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](RU-UO-Topic-skills#uo-getskillcurrentvalue)

[Навыки](RU-UO-Topic-skills)

Читает эффективное значение навыка с модификаторами.


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](RU-UO-Topic-skills#uo-getskilllockstate)

[Навыки](RU-UO-Topic-skills)

Читает локальный режим изменения навыка.


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](RU-UO-Topic-skills#uo-getskillvalue)

[Навыки](RU-UO-Topic-skills)

Читает базовое значение навыка без модификаторов.


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](RU-UO-Topic-skills#uo-setskilllockstate)

[Навыки](RU-UO-Topic-skills)

Запрашивает изменение режима навыка.


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](RU-UO-Topic-skills#uo-skilllockstate)

[Навыки](RU-UO-Topic-skills)

Запрашивает изменение режима навыка.


<a id="api-uo-skillval"></a>
### [UO.SkillVal](RU-UO-Topic-skills#uo-skillval)

[Навыки](RU-UO-Topic-skills)

Читает legacy-значение навыкa или его режим/прирост.


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](RU-UO-Topic-skills#uo-ticksskill)

[Навыки](RU-UO-Topic-skills)

Читает сохранённую отметку TicksSkill.


<a id="api-uo-useskill"></a>
### [UO.UseSkill](RU-UO-Topic-skills#uo-useskill)

[Навыки](RU-UO-Topic-skills)

Просит сервер применить навык по названию. Ровно один параметр: skillName. UO.UseSkill("Hiding") пытается скрыть собственного персонажа. Если навыку нужна цель, выберите её игровым прицелом или заранее отдельной командой WaitTargetObject.
