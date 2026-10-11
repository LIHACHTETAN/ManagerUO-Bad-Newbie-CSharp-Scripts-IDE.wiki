[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Runtime API — Навички

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](UO-Topic-skills#uo-getskillcap)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](UO-Topic-skills#uo-getskillcurrentvalue)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](UO-Topic-skills#uo-getskilllockstate)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](UO-Topic-skills#uo-getskillvalue)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](UO-Topic-skills#uo-setskilllockstate)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](UO-Topic-skills#uo-skilllockstate)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](UO-Topic-skills#uo-skillval)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](UO-Topic-skills#uo-ticksskill)

[Навички](UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](UO-Topic-skills#uo-useskill)

[Навички](UO-Topic-skills)

Надсилає запит на застосування заклинання/навички. Рядкова форма з одним аргументом повертає 1 при прийнятті запиту клієнтом та 0 при невідомому імені або відмові. Це не є підтвердженням успішного ефекту на сервері. Форма з target спочатку ставить за мету чергу, потім відправляє дію. Компактні форми з target=0/-1 шукають персонажа за фільтрами; явний serial використовується безпосередньо. Останній прапор UO.Wait/waitTarget включає очікування витрачання черги target до 1000 мс; при тайм-ауті повертається 0 і черга очищається. Прапор не є тривалістю у мілісекундах.
