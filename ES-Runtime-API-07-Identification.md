[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# Tiempo de ejecución API — Identificación

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](ES-API-UO-CharacterTitle)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-charname"></a>
### [UO.CharName](ES-API-UO-CharName)

[Personaje](ES-UO-Topic-character)

Devuelve el nombre del personaje actual.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](ES-API-UO-CharTitle)

[Personaje](ES-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](ES-API-UO-GetRace)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-getsex"></a>
### [UO.GetSex](ES-API-UO-GetSex)

[Personaje](ES-UO-Topic-character)

Lee el valor registrado del carácter/estado del cliente actual o del tiempo de ejecución. El tipo se especifica en la firma; para escribir, utilice el método Set apropiado si está registrado.

<a id="api-uo-info"></a>
### [UO.Info](ES-API-UO-Info)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Sin un argumento, habilita la orientación local para seleccionar un elemento o personaje cargado. Después de la selección, se abre la ventana C# Información del objeto y muestra la información en el registro. El formulario Info(serial) muestra inmediatamente texto sobre el objeto especificado en el registro y no abre el inspector. Si la selección interactiva no está disponible, el formulario sin argumento usa lasttarget. Para mosaicos terrestres y estáticos utilice InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](ES-API-UO-InfoColor)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Registra el color del objeto en hexadecimal 0xHHHH. Sin argumento, se utiliza lasttarget; no hay valor de retorno.

<a id="api-uo-race"></a>
### [UO.Race](ES-API-UO-Race)

[Personaje](ES-UO-Topic-character)

Devuelve la raza del personaje como un valor numérico (de la información de estado extendida).

<a id="api-uo-sex"></a>
### [UO.Sex](ES-API-UO-Sex)

[Personaje](ES-UO-Topic-character)

Devuelve el género del personaje actual.
