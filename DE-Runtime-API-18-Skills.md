[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Laufzeit API – Fähigkeiten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](DE-UO-Topic-skills#uo-getskillcap)

[Fähigkeiten](DE-UO-Topic-skills)

Liest das vom Server empfangene Skill-Limit.


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](DE-UO-Topic-skills#uo-getskillcurrentvalue)

[Fähigkeiten](DE-UO-Topic-skills)

Liest den effektiven Wert der Fertigkeit mit Modifikatoren.


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](DE-UO-Topic-skills#uo-getskilllockstate)

[Fähigkeiten](DE-UO-Topic-skills)

Liest den lokalen Skill-Änderungsmodus.


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](DE-UO-Topic-skills#uo-getskillvalue)

[Fähigkeiten](DE-UO-Topic-skills)

Liest den Basiswert der Fertigkeit ohne Modifikatoren.


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](DE-UO-Topic-skills#uo-setskilllockstate)

[Fähigkeiten](DE-UO-Topic-skills)

Fordert eine Änderung des Skill-Modus an.


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](DE-UO-Topic-skills#uo-skilllockstate)

[Fähigkeiten](DE-UO-Topic-skills)

Fordert eine Änderung des Skill-Modus an.


<a id="api-uo-skillval"></a>
### [UO.SkillVal](DE-UO-Topic-skills#uo-skillval)

[Fähigkeiten](DE-UO-Topic-skills)

Liest den Legacy-Wert einer Fertigkeit oder ihren Modus/Wachstum.


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](DE-UO-Topic-skills#uo-ticksskill)

[Fähigkeiten](DE-UO-Topic-skills)

Liest die gespeicherte Marke TicksSkill.


<a id="api-uo-useskill"></a>
### [UO.UseSkill](DE-UO-Topic-skills#uo-useskill)

[Fähigkeiten](DE-UO-Topic-skills)

Fordert den Server auf, den Skill namentlich zu verwenden. Genau ein Parameter: skillName. UO.UseSkill("Hiding") versucht, seinen eigenen Charakter zu verbergen. Wenn die Fertigkeit ein Ziel benötigt, wählen Sie es mit dem Visier oder im Voraus mit einem separaten Befehl WaitTargetObject aus.
