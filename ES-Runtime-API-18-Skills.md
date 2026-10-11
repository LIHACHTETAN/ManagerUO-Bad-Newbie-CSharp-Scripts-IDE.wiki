[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Tiempo de ejecución API - Habilidades

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](ES-UO-Topic-skills#uo-getskillcap)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](ES-UO-Topic-skills#uo-getskillcurrentvalue)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](ES-UO-Topic-skills#uo-getskilllockstate)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](ES-UO-Topic-skills#uo-getskillvalue)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](ES-UO-Topic-skills#uo-setskilllockstate)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](ES-UO-Topic-skills#uo-skilllockstate)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](ES-UO-Topic-skills#uo-skillval)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](ES-UO-Topic-skills#uo-ticksskill)

[Habilidades](ES-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](ES-UO-Topic-skills#uo-useskill)

[Habilidades](ES-UO-Topic-skills)

Envía una solicitud para usar un hechizo/habilidad. El formato de cadena con un argumento devuelve 1 si el cliente acepta la solicitud y 0 si el nombre es desconocido o rechazado. Esto no es una confirmación de un efecto exitoso en el servidor. El formulario con objetivo primero pone en cola el objetivo y luego envía la acción. Formularios compactos con target=0/-1 buscan un personaje usando filtros; serial explícito se utiliza directamente. El último indicador UO.Wait/waitTarget permite esperar a que se consuma la cola de destino hasta 1000 ms; cuando se agota el tiempo de espera, se devuelve 0 y se borra la cola. La bandera no es una duración en milisegundos.
