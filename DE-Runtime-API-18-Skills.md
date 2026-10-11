[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Laufzeit API – Fähigkeiten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](DE-UO-Topic-skills#uo-getskillcap)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](DE-UO-Topic-skills#uo-getskillcurrentvalue)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](DE-UO-Topic-skills#uo-getskilllockstate)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](DE-UO-Topic-skills#uo-getskillvalue)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](DE-UO-Topic-skills#uo-setskilllockstate)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](DE-UO-Topic-skills#uo-skilllockstate)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](DE-UO-Topic-skills#uo-skillval)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](DE-UO-Topic-skills#uo-ticksskill)

[Fähigkeiten](DE-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](DE-UO-Topic-skills#uo-useskill)

[Fähigkeiten](DE-UO-Topic-skills)

Sendet eine Anfrage zur Verwendung eines Zaubers/einer Fertigkeit. Die Zeichenfolgenform mit einem Argument gibt 1 zurück, wenn der Client die Anfrage akzeptiert, und 0, wenn der Name unbekannt ist oder abgelehnt wird. Dies ist keine Bestätigung einer erfolgreichen Wirkung auf dem Server. Das Formular mit dem Ziel stellt das Ziel zunächst in die Warteschlange und löst dann die Aktion aus. Kompakte Formulare mit target=0/-1 Suche nach einem Zeichen mithilfe von Filtern; explizit serial wird direkt verwendet. Das letzte Flag UO.Wait/waitTarget ermöglicht das Warten auf die Belegung der Zielwarteschlange bis zu 1000 ms; Wenn die Zeitüberschreitung auftritt, wird 0 zurückgegeben und die Warteschlange gelöscht. Das Flag ist keine Dauer in Millisekunden.
