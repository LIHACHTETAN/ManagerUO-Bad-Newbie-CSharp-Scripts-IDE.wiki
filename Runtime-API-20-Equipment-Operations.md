[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API — Операції екіпірування

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-dress"></a>
### [UO.Dress](UO-Topic-character#uo-dress)

[Персонаж](UO-Topic-character)

Відновлює раніше збережений іменований набір одягу.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](UO-Topic-character#uo-dresssavedset)

[Персонаж](UO-Topic-character)

Відновлює набір одягу, збережений дзвінком UO.SetDress() без імені.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](UO-Topic-character#uo-dressspeed)

[Персонаж](UO-Topic-character)

Читає або задає паузу між операціями вдягання/роздягання у поточному runtime. Допомагає не надсилати серію дій надто швидко для правил сервера.


<a id="api-uo-equip"></a>
### [UO.Equip](UO-Topic-character#uo-equip)

[Персонаж](UO-Topic-character)

Вдягає обраний предмет на вказаний шар свого персонажа.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](UO-Topic-character#uo-equipdressset)

[Персонаж](UO-Topic-character)

Альтернативне ім'я DressSavedSet: відновлює той самий безіменний набір одягу.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](UO-Topic-character#uo-equipitems)

[Персонаж](UO-Topic-character)

Одягає один предмет або масив предметів. Шар кожної речі визначається за її wearable-даними, тому річ можна надіти з рюкзака.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](UO-Topic-character#uo-equiplastweapon)

[Персонаж](UO-Topic-character)

Запитує повторне екіпірування останніх збережених предметів правої та лівої руки.


<a id="api-uo-equipt"></a>
### [UO.EquipT](UO-Topic-character#uo-equipt)

[Персонаж](UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](UO-Topic-character-Part-2#uo-getequipment)

[Персонаж](UO-Topic-character)

Читає список екіпірування на ненульових шарах об'єкта.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](UO-Topic-items#uo-getlayer)

[Предмети](UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](UO-Topic-world-geometry#uo-getlayercount)

[Світ і геометрія](UO-Topic-world-geometry)

Вважає записи неземельної геометрії лише у клітині.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](UO-Topic-character-Part-2#uo-getplayerstatustext)

[Персонаж](UO-Topic-character)

Формує короткий текст імені та здоров'я об'єкта.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](UO-Topic-world-geometry#uo-gettilelayer)

[Світ і геометрія](UO-Topic-world-geometry)

Читає номер шару екіпірування з запису tiledata.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](UO-Topic-character-Part-4#uo-objatlayer)

[Персонаж](UO-Topic-character)

Знаходить предмет на вказаному прошарку екіпірування власного персонажа.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](UO-Topic-character-Part-4#uo-objatlayerex)

Читає предмет/контейнер у заданому шарі зазначеного завантаженого персонажа.

Повертає серійний номер (ID) предмета, екіпірованого у вказаному шарі заданого мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](UO-Topic-character-Part-4#uo-setdress)

[Персонаж](UO-Topic-character)

Запам'ятовує поточні одягнені одяг та зброю для подальшого відновлення.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](UO-Topic-character-Part-4#uo-setdressspeed)

[Персонаж](UO-Topic-character)

Задає паузу між запитами перевдягання.


<a id="api-uo-undress"></a>
### [UO.Undress](UO-Topic-character-Part-5#uo-undress)

[Персонаж](UO-Topic-character)

Знімає одяг та обладунки з шарів 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосся, бороду, рюкзак, верхова тварина та банк не торкається.


<a id="api-uo-unequip"></a>
### [UO.Unequip](UO-Topic-character-Part-5#uo-unequip)

[Персонаж](UO-Topic-character)

Знімає свою річ із вказаного шару у власний рюкзак.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](UO-Topic-character-Part-5#uo-unequipitems)

[Персонаж](UO-Topic-character)

Знімає перелічені власні одягнені речі у рюкзак. ID чужої речі не знімає вашу річ з того ж шару.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](UO-Topic-character-Part-5#uo-unsetdress)

[Персонаж](UO-Topic-character)

Видаляє запис іменованого набору одягу, не знімаючи речі.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](UO-Topic-character-Part-5#uo-wearitem)

[Персонаж](UO-Topic-character)

Вдягає обраний предмет на числовий шар свого персонажа.
