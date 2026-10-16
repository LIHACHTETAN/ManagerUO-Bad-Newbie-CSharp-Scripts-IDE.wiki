[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# Tiempo de ejecución API: listas y globales

## Variables globales compartidas y persistentes


Ambas formas de `UO.SetGlobal` y `UO.GetGlobal` usan un almacenamiento persistente compartido entre procesos. Los scripts, macros C# y comandos de chat de todos los perfiles de Manager, Full_Client y Client ven los mismos valores.

Manager lo guarda en `Manager/Game Manager/CSharp/globals.json`. Un cliente independiente usa la carpeta `Manager` contigua si existe; de lo contrario usa `<carpeta del cliente>/Game Manager/CSharp/globals.json`. Las escrituras son atómicas y cada lectura obtiene datos recientes.

Las mayúsculas importan en las claves. La forma corta y `(globalRegion, varName)` son claves distintas en el mismo almacenamiento. Una clave inexistente devuelve `"N/A"` en ambas formas; un checkpoint no puede revertir un valor más reciente de otro perfil.


[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](ES-UO-Topic-search#uo-clearbadlocationlist)

[Buscar](ES-UO-Topic-search)

Elimina todos los pares guardados por SetBadLocation.


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](ES-UO-Topic-search#uo-clearbadobjectlist)

[Buscar](ES-UO-Topic-search)

Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el tiempo de ejecución actual.


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](ES-UO-Topic-profiles-configuration#uo-getglobal)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el valor de la variable global VarName del GlobalRegion especificado.

<a id="api-uo-glistclear"></a>
### [UO.GListClear](ES-UO-Topic-profiles-configuration#uo-glistclear)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Borra toda la lista temporal antes de una nueva serie de acciones.


<a id="api-uo-glistget"></a>
### [UO.GListGet](ES-UO-Topic-profiles-configuration#uo-glistget)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Lee un valor de una lista temporal por regla o nombre de contador.


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](ES-UO-Topic-profiles-configuration#uo-glistposname)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Lee el nombre del registro por su posición para enumerar las reglas.


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](ES-UO-Topic-profiles-configuration#uo-glistposvalue)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Lee el valor de una entrada por posición, como graphic, de una lista previamente completada.


<a id="api-uo-glistset"></a>
### [UO.GListSet](ES-UO-Topic-profiles-configuration#uo-glistset)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Escribe un valor con nombre en una lista temporal: por ejemplo, graphic reglas de botín o contador de elementos procesados.


<a id="api-uo-glistsize"></a>
### [UO.GListSize](ES-UO-Topic-profiles-configuration#uo-glistsize)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Cuenta las entradas con nombre en una lista temporal para comprobar si están vacías o limitar la fuerza bruta.


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](ES-UO-Topic-party#uo-partymemberslist)

[Grupo](ES-UO-Topic-party)

Bridge filtra las entradas Party.Members que no están vacías y las almacena serial en orden de lista.


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](ES-UO-Topic-profiles-configuration#uo-setglobal)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Establece el valor de una variable global en el ámbito especificado.


[UO.SetGlobalShared](ES-API-UO-SetGlobalShared)


[UO.GetGlobalShared](ES-API-UO-GetGlobalShared)
