[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Tiempo de ejecución API - Operaciones del equipo

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-dress"></a>
### [UO.Dress](ES-UO-Topic-character#uo-dress)

[Personaje](ES-UO-Topic-character)

Restaura un conjunto de ropa con nombre previamente guardado.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](ES-UO-Topic-character#uo-dresssavedset)

[Personaje](ES-UO-Topic-character)

Restaura un conjunto de ropa guardada llamando a UO.SetDress() sin nombre.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](ES-UO-Topic-character#uo-dressspeed)

[Personaje](ES-UO-Topic-character)

Lee o establece la pausa entre las operaciones de vestirse/desvestirse en el tiempo de ejecución actual. Ayuda a evitar enviar una serie de acciones demasiado rápido para las reglas del servidor.


<a id="api-uo-equip"></a>
### [UO.Equip](ES-UO-Topic-character#uo-equip)

[Personaje](ES-UO-Topic-character)

Equipa el elemento seleccionado en la capa especificada de tu personaje.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](ES-UO-Topic-character#uo-equipdressset)

[Personaje](ES-UO-Topic-character)

Nombre alternativo DressSavedSet: Restaura el mismo conjunto de ropa sin nombre.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](ES-UO-Topic-character#uo-equipitems)

[Personaje](ES-UO-Topic-character)

Equipa un artículo o una variedad de artículos. La capa de cada artículo está determinada por sus datos de uso, por lo que el artículo se puede poner desde una mochila.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](ES-UO-Topic-character#uo-equiplastweapon)

[Personaje](ES-UO-Topic-character)

Solicita reequipamiento de los últimos elementos guardados a mano derecha e izquierda.


<a id="api-uo-equipt"></a>
### [UO.EquipT](ES-UO-Topic-character#uo-equipt)

[Personaje](ES-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](ES-UO-Topic-character-Part-2#uo-getequipment)

[Personaje](ES-UO-Topic-character)

Lee la lista de equipos en capas de objetos distintos de cero.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](ES-UO-Topic-items#uo-getlayer)

[Objetos](ES-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](ES-UO-Topic-world-geometry#uo-getlayercount)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Cuenta registros de geometría no terrestre en una celda.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](ES-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Personaje](ES-UO-Topic-character)

Genera un texto breve del nombre y la salud del objeto.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](ES-UO-Topic-world-geometry#uo-gettilelayer)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee el número de capa de equipo de la entrada de datos del mosaico.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](ES-UO-Topic-character-Part-4#uo-objatlayer)

[Personaje](ES-UO-Topic-character)

Encuentra un elemento en la capa especificada del equipo de tu propio personaje.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](ES-UO-Topic-character-Part-4#uo-objatlayerex)

Lee un elemento/contenedor en la capa especificada para el carácter cargado especificado.

Devuelve el número de serie (ID) del artículo equipado en la capa especificada del móvil dado.

<a id="api-uo-setdress"></a>
### [UO.SetDress](ES-UO-Topic-character-Part-4#uo-setdress)

[Personaje](ES-UO-Topic-character)

Recuerda ropa y armaduras actualmente usadas para su posterior restauración.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](ES-UO-Topic-character-Part-4#uo-setdressspeed)

[Personaje](ES-UO-Topic-character)

Establece una pausa entre las solicitudes de cambio de ropa.


<a id="api-uo-undress"></a>
### [UO.Undress](ES-UO-Topic-character-Part-5#uo-undress)

[Personaje](ES-UO-Topic-character)

Elimina ropa y armadura de las capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Las manos, el cabello, la barba, la mochila, la montura y el banco no se ven afectados.


<a id="api-uo-unequip"></a>
### [UO.Unequip](ES-UO-Topic-character-Part-5#uo-unequip)

[Personaje](ES-UO-Topic-character)

Saca su objeto de la capa especificada y lo coloca en su propia mochila.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](ES-UO-Topic-character-Part-5#uo-unequipitems)

[Personaje](ES-UO-Topic-character)

Lleva los artículos personales enumerados en la mochila. ID del elemento de otra persona no elimina su elemento de la misma capa.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](ES-UO-Topic-character-Part-5#uo-unsetdress)

[Personaje](ES-UO-Topic-character)

Elimina una entrada para un conjunto de ropa con nombre sin eliminar las prendas.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](ES-UO-Topic-character-Part-5#uo-wearitem)

[Personaje](ES-UO-Topic-character)

Equipa el elemento seleccionado a la capa numérica de tu personaje.
