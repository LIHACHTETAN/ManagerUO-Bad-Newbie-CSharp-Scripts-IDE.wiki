[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API — Операции экипировки

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-dress"></a>
### [UO.Dress](RU-UO-Topic-character#uodress)

[Персонаж](RU-UO-Topic-character)

Восстанавливает ранее сохранённый именованный набор одежды.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](RU-UO-Topic-character#uodresssavedset)

[Персонаж](RU-UO-Topic-character)

Восстанавливает набор одежды, сохранённый вызовом UO.SetDress() без имени.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](RU-UO-Topic-character#uodressspeed)

[Персонаж](RU-UO-Topic-character)

Читает или задаёт паузу между операциями одевания/раздевания в текущем runtime. Помогает не отправлять серию действий слишком быстро для правил сервера.


<a id="api-uo-equip"></a>
### [UO.Equip](RU-UO-Topic-character#uoequip)

[Персонаж](RU-UO-Topic-character)

Надевает выбранный предмет на указанный слой своего персонажа.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](RU-UO-Topic-character#uoequipdressset)

[Персонаж](RU-UO-Topic-character)

Альтернативное имя DressSavedSet: восстанавливает тот же безымянный набор одежды.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](RU-UO-Topic-character#uoequipitems)

[Персонаж](RU-UO-Topic-character)

Надевает один предмет или массив предметов. Слой каждой вещи определяется по её wearable-данным, поэтому вещь можно надеть из рюкзака.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](RU-UO-Topic-character#uoequiplastweapon)

[Персонаж](RU-UO-Topic-character)

Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.


<a id="api-uo-equipt"></a>
### [UO.EquipT](RU-UO-Topic-character#uoequipt)

[Персонаж](RU-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](RU-UO-Topic-character-Part-2#uogetequipment)

[Персонаж](RU-UO-Topic-character)

Читает список экипировки на ненулевых слоях объекта.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](RU-UO-Topic-items#uogetlayer)

[Предметы](RU-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](RU-UO-Topic-world-geometry#uogetlayercount)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Считает записи неземельной геометрии в одной клетке.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](RU-UO-Topic-character-Part-2#uogetplayerstatustext)

[Персонаж](RU-UO-Topic-character)

Формирует короткий текст имени и здоровья объекта.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](RU-UO-Topic-world-geometry#uogettilelayer)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Читает номер слоя экипировки из записи tiledata.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](RU-UO-Topic-character-Part-4#uoobjatlayer)

[Персонаж](RU-UO-Topic-character)

Находит предмет на указанном слое экипировки собственного персонажа.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](RU-UO-Topic-character-Part-4#uoobjatlayerex)

Читает предмет/контейнер в заданном слое у указанного загруженного персонажа.

Возвращает серийный номер (ID) предмета, экипированного в указанном слое заданного мобайла.

<a id="api-uo-setdress"></a>
### [UO.SetDress](RU-UO-Topic-character-Part-4#uosetdress)

[Персонаж](RU-UO-Topic-character)

Запоминает текущие надетые одежду и доспехи для последующего восстановления.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](RU-UO-Topic-character-Part-4#uosetdressspeed)

[Персонаж](RU-UO-Topic-character)

Задаёт паузу между запросами переодевания.


<a id="api-uo-undress"></a>
### [UO.Undress](RU-UO-Topic-character-Part-5#uoundress)

[Персонаж](RU-UO-Topic-character)

Снимает одежду и доспехи со слоёв 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосы, бороду, рюкзак, верховое животное и банк не затрагивает.


<a id="api-uo-unequip"></a>
### [UO.Unequip](RU-UO-Topic-character-Part-5#uounequip)

[Персонаж](RU-UO-Topic-character)

Снимает свою вещь с указанного слоя в собственный рюкзак.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](RU-UO-Topic-character-Part-5#uounequipitems)

[Персонаж](RU-UO-Topic-character)

Снимает перечисленные собственные надетые вещи в рюкзак. ID чужой вещи не снимает вашу вещь с того же слоя.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](RU-UO-Topic-character-Part-5#uounsetdress)

[Персонаж](RU-UO-Topic-character)

Удаляет запись именованного набора одежды, не снимая вещи.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](RU-UO-Topic-character-Part-5#uowearitem)

[Персонаж](RU-UO-Topic-character)

Надевает выбранный предмет на числовой слой своего персонажа.
