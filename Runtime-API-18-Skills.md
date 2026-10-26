[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Runtime API — Навички

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](UO-Topic-skills#uogetskillcap)

[Навички](UO-Topic-skills)

Читає межу навички, отриману від сервера.


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](UO-Topic-skills#uogetskillcurrentvalue)

[Навички](UO-Topic-skills)

Читає ефективне значення навички з модифікаторами.


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](UO-Topic-skills#uogetskilllockstate)

[Навички](UO-Topic-skills)

Читає локальний режим зміни навички.


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](UO-Topic-skills#uogetskillvalue-1)

[Навички](UO-Topic-skills)

Читає базове значення навички без модифікаторів.


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](UO-Topic-skills#uosetskilllockstate)

[Навички](UO-Topic-skills)

Запитує зміну режиму навички.


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](UO-Topic-skills#uoskilllockstate)

[Навички](UO-Topic-skills)

Запитує зміну режиму навички.


<a id="api-uo-skillval"></a>
### [UO.SkillVal](UO-Topic-skills#uoskillval)

[Навички](UO-Topic-skills)

Читає legacy-значення навички або його режим/приріст.


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](UO-Topic-skills#uoticksskill)

[Навички](UO-Topic-skills)

Читає збережену позначку TicksSkill.


<a id="api-uo-useskill"></a>
### [UO.UseSkill](UO-Topic-skills#uouseskill-1)

[Навички](UO-Topic-skills)

Просить сервер застосувати навичку за назвою. Рівно один параметр: skillName. UO.UseSkill("Hiding") намагається приховати власного персонажа. Якщо потрібна мета, виберіть її ігровим прицілом або заздалегідь окремою командою WaitTargetObject.
