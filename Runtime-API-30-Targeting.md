[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API — Приціл та цілі

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](UO-Topic-targeting#uocanceltarget)

[Targeting](UO-Topic-targeting)

Скасує активний курсор та очищає підготовлені відповіді на приціл.


<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](UO-Topic-targeting#uocancelwaittarget)

[Targeting](UO-Topic-targeting)

Очищає підготовлені відповіді приціл.


<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](UO-Topic-targeting#uoclientrequestobjecttarget)

[Targeting](UO-Topic-targeting)

Відкриває локальний приціл для вибору предмета або персонажа.


<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](UO-Topic-targeting#uoclientrequesttiletarget)

[Targeting](UO-Topic-targeting)

Відкриває локальний приціл для вибору точки/тайла або об'єкта вручну.


<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](UO-Topic-targeting#uoclienttargetresponse)

[Targeting](UO-Topic-targeting)

Копіює результат останнього локального ClientRequest* масив.


<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](UO-Topic-targeting#uoclienttargetresponsepresent)

[Targeting](UO-Topic-targeting)

Перевіряє, чи отримано відповідь на останній локальний запит вибору.


<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](UO-Topic-targeting#uoiswaittargetactive)

[Targeting](UO-Topic-targeting)

Перевіряє, чи залишилися підготовлені відповіді у черзі target.


<a id="api-uo-target"></a>
### [UO.Target](UO-Topic-targeting#uotarget)

[Targeting](UO-Topic-targeting)

Скасовує/ставить очікувану мету або відправляє явний target-пакет.


<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](UO-Topic-targeting#uotargetbyresource)

[Targeting](UO-Topic-targeting)

Шукає предмет по graphic, готує задану мету та використовує знайдений предмет.


<a id="api-uo-targetid"></a>
### [UO.TargetID](UO-Topic-targeting#uotargetid)

[Targeting](UO-Topic-targeting)

Читає ідентифікатор поточного курсору цілі.


<a id="api-uo-targeting"></a>
### [UO.Targeting](UO-Topic-targeting#uotargeting)

[Targeting](UO-Topic-targeting)

Перевіряє наявність активного курсора вибору мети клієнта.


<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](UO-Topic-targeting#uotargetpresent)

[Targeting](UO-Topic-targeting)

Перевіряє наявність активного курсора вибору мети клієнта.


<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](UO-Topic-targeting#uotargettoobject)

[Targeting](UO-Topic-targeting)

Негайно відповідає вже активний серверний приціл serial об'єкта.


<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](UO-Topic-targeting#uotargettotile)

[Targeting](UO-Topic-targeting)

Негайно відповідає вже активний серверний приціл координатами тайла.


<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](UO-Topic-targeting#uotargettoxyz-1)

[Targeting](UO-Topic-targeting)

Негайно відповідає вже активний серверний приціл координатами тайла.


<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](UO-Topic-targeting#uotickstarget)

[Targeting](UO-Topic-targeting)

Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх оболонки, що викликають.


<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](UO-Topic-targeting#uowaitforclienttargetresponse)

[Targeting](UO-Topic-targeting)

Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.


<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](UO-Topic-targeting#uowaitfortarget)

[Targeting](UO-Topic-targeting)

Чекає на появу активного курсора мети в межах тайм-ауту.


<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](UO-Topic-targeting#uowaittarget)

[Targeting](UO-Topic-targeting)

Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.


<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](UO-Topic-targeting#uowaittargetground)

[Targeting](UO-Topic-targeting)

Шукає річ graphic/hue та ставить його у чергу наступної мети.


<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](UO-Topic-targeting#uowaittargetlast)

[Targeting](UO-Topic-targeting)

Готує відповідь на наступний серверний приціл через аліас lasttarget.


<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](UO-Topic-targeting#uowaittargetobject-1)

[Targeting](UO-Topic-targeting)

Готує одну чи дві послідовні відповіді serial на серверні приціли.


<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](UO-Topic-targeting#uowaittargetobjecttype)

[Targeting](UO-Topic-targeting)

Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.


<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](UO-Topic-targeting#uowaittargetself)

[Targeting](UO-Topic-targeting)

Готує відповідь на наступний серверний приціл через аліас self.


<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](UO-Topic-targeting#uowaittargettile)

[Targeting](UO-Topic-targeting)

Готує координатну ціль із необов'язковою графікою тайлу.


<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](UO-Topic-targeting#uowaittargettype)

[Targeting](UO-Topic-targeting)

Шукає річ graphic/hue та ставить його у чергу наступної мети.
