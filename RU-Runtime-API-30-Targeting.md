[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API — Прицел и цели

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](RU-UO-Topic-targeting#uo-canceltarget)

[Targeting](RU-UO-Topic-targeting)

Отменяет активный курсор и очищает подготовленные ответы на прицел.


<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](RU-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](RU-UO-Topic-targeting)

Очищает подготовленные ответы на прицел.


<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](RU-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](RU-UO-Topic-targeting)

Открывает локальный прицел для ручного выбора предмета или персонажа.


<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](RU-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](RU-UO-Topic-targeting)

Открывает локальный прицел для ручного выбора точки/тайла или объекта.


<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](RU-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](RU-UO-Topic-targeting)

Копирует результат последнего локального ClientRequest* в массив.


<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](RU-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](RU-UO-Topic-targeting)

Проверяет, получен ли ответ на последний локальный запрос выбора.


<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](RU-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](RU-UO-Topic-targeting)

Проверяет, остались ли подготовленные ответы в очереди target.


<a id="api-uo-target"></a>
### [UO.Target](RU-UO-Topic-targeting#uo-target)

[Targeting](RU-UO-Topic-targeting)

Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.


<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](RU-UO-Topic-targeting#uo-targetbyresource)

[Targeting](RU-UO-Topic-targeting)

Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.


<a id="api-uo-targetid"></a>
### [UO.TargetID](RU-UO-Topic-targeting#uo-targetid)

[Targeting](RU-UO-Topic-targeting)

Читает идентификатор текущего курсора цели.


<a id="api-uo-targeting"></a>
### [UO.Targeting](RU-UO-Topic-targeting#uo-targeting)

[Targeting](RU-UO-Topic-targeting)

Проверяет наличие активного курсора выбора цели в клиенте.


<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](RU-UO-Topic-targeting#uo-targetpresent)

[Targeting](RU-UO-Topic-targeting)

Проверяет наличие активного курсора выбора цели в клиенте.


<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](RU-UO-Topic-targeting#uo-targettoobject)

[Targeting](RU-UO-Topic-targeting)

Немедленно отвечает на уже активный серверный прицел serial объекта.


<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](RU-UO-Topic-targeting#uo-targettotile)

[Targeting](RU-UO-Topic-targeting)

Немедленно отвечает на уже активный серверный прицел координатами тайла.


<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](RU-UO-Topic-targeting#uo-targettoxyz)

[Targeting](RU-UO-Topic-targeting)

Немедленно отвечает на уже активный серверный прицел координатами тайла.


<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](RU-UO-Topic-targeting#uo-tickstarget)

[Targeting](RU-UO-Topic-targeting)

Читает отметку времени последней подготовки цели через WaitTargetObject/WaitTargetTile и их вызывающие оболочки.


<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](RU-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](RU-UO-Topic-targeting)

Ждёт завершения локального выбора ClientRequestObjectTarget/ClientRequestTileTarget.


<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](RU-UO-Topic-targeting#uo-waitfortarget)

[Targeting](RU-UO-Topic-targeting)

Ждёт появления активного курсора цели в пределах тайм-аута.


<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](RU-UO-Topic-targeting#uo-waittarget)

[Targeting](RU-UO-Topic-targeting)

Ставит serial в очередь следующего target-запроса, либо выбирает цель по фильтрам.


<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](RU-UO-Topic-targeting#uo-waittargetground)

[Targeting](RU-UO-Topic-targeting)

Ищет предмет по graphic/hue и ставит его в очередь следующей цели.


<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](RU-UO-Topic-targeting#uo-waittargetlast)

[Targeting](RU-UO-Topic-targeting)

Готовит ответ на следующий серверный прицел через алиас lasttarget.


<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](RU-UO-Topic-targeting#uo-waittargetobject)

[Targeting](RU-UO-Topic-targeting)

Готовит один или два последовательных ответа serial на серверные прицелы.


<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](RU-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](RU-UO-Topic-targeting)

Готовит две последовательные цели: заданный объект и найденный предмет на земле.


<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](RU-UO-Topic-targeting#uo-waittargetself)

[Targeting](RU-UO-Topic-targeting)

Готовит ответ на следующий серверный прицел через алиас self.


<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](RU-UO-Topic-targeting#uo-waittargettile)

[Targeting](RU-UO-Topic-targeting)

Готовит координатную цель с необязательной графикой тайла.


<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](RU-UO-Topic-targeting#uo-waittargettype)

[Targeting](RU-UO-Topic-targeting)

Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
