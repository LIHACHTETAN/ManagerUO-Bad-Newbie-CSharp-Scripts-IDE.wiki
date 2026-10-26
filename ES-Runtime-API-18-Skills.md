[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Tiempo de ejecución API - Habilidades

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](ES-UO-Topic-skills#uogetskillcap)

[Habilidades](ES-UO-Topic-skills)

Lee el límite de habilidades recibido del servidor.


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](ES-UO-Topic-skills#uogetskillcurrentvalue)

[Habilidades](ES-UO-Topic-skills)

Lee el valor efectivo de la habilidad con modificadores.


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](ES-UO-Topic-skills#uogetskilllockstate)

[Habilidades](ES-UO-Topic-skills)

Lee el modo de cambio de habilidad local.


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](ES-UO-Topic-skills#uogetskillvalue-1)

[Habilidades](ES-UO-Topic-skills)

Lee el valor base de la habilidad sin modificadores.


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](ES-UO-Topic-skills#uosetskilllockstate)

[Habilidades](ES-UO-Topic-skills)

Solicita un cambio al modo de habilidad.


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](ES-UO-Topic-skills#uoskilllockstate)

[Habilidades](ES-UO-Topic-skills)

Solicita un cambio al modo de habilidad.


<a id="api-uo-skillval"></a>
### [UO.SkillVal](ES-UO-Topic-skills#uoskillval)

[Habilidades](ES-UO-Topic-skills)

Lee el valor heredado de una habilidad o su modo/crecimiento.


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](ES-UO-Topic-skills#uoticksskill)

[Habilidades](ES-UO-Topic-skills)

Lee la marca guardada TicksSkill.


<a id="api-uo-useskill"></a>
### [UO.UseSkill](ES-UO-Topic-skills#uouseskill-1)

[Habilidades](ES-UO-Topic-skills)

Le pide al servidor que use la habilidad por su nombre. Exactamente un parámetro: skillName. UO.UseSkill("Hiding") intenta ocultar su propio carácter. Si la habilidad necesita un objetivo, selecciónelo con la mira del juego o con anticipación con un comando separado WaitTargetObject.
