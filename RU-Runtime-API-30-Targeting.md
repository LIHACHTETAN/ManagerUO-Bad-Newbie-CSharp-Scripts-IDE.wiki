[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API — Прицел и цели

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](RU-API-UO-CancelTarget)

[Targeting](RU-UO-Topic-targeting)

Отменяет текущий курсор таргета, если он активен.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](RU-API-UO-CancelWaitTarget)

[Targeting](RU-UO-Topic-targeting)

Отменяет текущую ловушку на таргет (установленную через WaitTargetObject , WaitTargetXYZ , WaitTargetTile и т.

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](RU-API-UO-ClientRequestObjectTarget)

[Targeting](RU-UO-Topic-targeting)

Открывает локальный прицел выбора предмета/персонажа пользователем. Сбрасывает предыдущий ответ. Это не ожидание серверного прицела и не автоматическая цель. Результат читайте через ClientTargetResponse после ClientTargetResponsePresent/WaitForClientTargetResponse. Выбор земли не принимается как объект; устаревший callback предыдущего запроса игнорируется.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](RU-API-UO-ClientRequestTileTarget)

[Targeting](RU-UO-Topic-targeting)

Открывает локальный прицел пользователя, который допускает выбор тайла и объекта. Ответ берётся через ClientTargetResponse; новый запрос сбрасывает старый ответ.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](RU-API-UO-ClientTargetResponse)

[Targeting](RU-UO-Topic-targeting)

Возвращает копию массива [serial, graphic, x, y, z]. У земли/статики serial равен 0. До ответа, при отмене или неподходящем выборе массив пустой. Сначала проверяйте его длину; факт завершения выбора не гарантирует пяти элементов.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](RU-API-UO-ClientTargetResponsePresent)

[Targeting](RU-UO-Topic-targeting)

Возвращает 1, если callback последнего пользовательского выбора уже завершился, иначе 0. Завершение может означать отмену; отдельно проверяйте длину ClientTargetResponse().

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](RU-API-UO-IsWaitTargetActive)

[Targeting](RU-UO-Topic-targeting)

Возвращает true , если ловушка таргета сейчас взведена, то есть предыдущий вызов WaitTargetObject , WaitTargetSelf , WaitTargetLast , WaitTargetTile , WaitTargetXYZ , WaitTargetType или WaitTargetGround поставил в очередь ответ на таргет, который ещё не сработал.

<a id="api-uo-target"></a>
### [UO.Target](RU-API-UO-Target)

[Targeting](RU-UO-Topic-targeting)

Разные перегрузки выполняют разные операции. Target() отменяет текущий/подготовленный target. Target(object) ставит объект в очередь, как WaitTargetObject. Target(targetKey,target) отправляет протокольный ответ с явным идентификатором прицела; target может быть serial, именованным объектом или строкой 'lasttile'. Семь аргументов задают targetKey, объект, targetType, graphic/type, x,y,z; targetType=0 — объект, 1 — клетка. Для обычного скрипта предпочтительны WaitTargetObject/WaitTargetTile: targetKey для низкоуровневой формы должен соответствовать серверному запросу.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](RU-API-UO-TargetByResource)

[Targeting](RU-UO-Topic-targeting)

Отправляет серверу пакет «target by resource», нацеливаясь на указанный объект с типом ресурса.

<a id="api-uo-targetid"></a>
### [UO.TargetID](RU-API-UO-TargetID)

[Targeting](RU-UO-Topic-targeting)

Возвращает ID текущего курсора цели.

<a id="api-uo-targeting"></a>
### [UO.Targeting](RU-API-UO-Targeting)

[Targeting](RU-UO-Topic-targeting)

Возвращает 1, если сейчас активен серверный/клиентский механизм прицела TargetManager, иначе 0. Проверка не выбирает цель и не ставит ответ в очередь.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](RU-API-UO-TargetPresent)

[Targeting](RU-UO-Topic-targeting)

Возвращает 1, если сейчас активен серверный/клиентский механизм прицела TargetManager, иначе 0. Проверка не выбирает цель и не ставит ответ в очередь.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](RU-API-UO-TargetToObject)

[Targeting](RU-UO-Topic-targeting)

В этой сборке вызывает WaitTargetObject и ставит serial в очередь ответа. Поэтому команда может подготовить ответ и до появления серверного прицела. Возвращаемого значения нет; отправка ответа не гарантирует успех серверного действия.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](RU-API-UO-TargetToTile)

[Targeting](RU-UO-Topic-targeting)

Ставит ответ type,x,y,z в очередь серверного target через WaitTargetTile. Название TargetToTile не означает обязательного немедленного ответа: если прицела ещё нет, ответ остаётся подготовленным.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](RU-API-UO-TargetToXYZ)

[Targeting](RU-UO-Topic-targeting)

Ставит координаты x,y,z в очередь ответа на серверный прицел с graphic/type=0. Используются координаты игровой карты, не пиксели экрана.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](RU-API-UO-TicksTarget)

[Targeting](RU-UO-Topic-targeting)

Возвращает сохранённое значение UO.Timer на момент подготовки target в соответствующих командах. Единица — десятая доля секунды; не является ID прицела.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](RU-API-UO-WaitForClientTargetResponse)

[Targeting](RU-UO-Topic-targeting)

Ожидает завершения последнего локального выбора пользователем: 1 — callback получен, 0 — тайм-аут. Параметр в миллисекундах, шаг опроса не более 25 мс. Отмена тоже завершает запрос, поэтому проверяйте массив ClientTargetResponse().

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](RU-API-UO-WaitForTarget)

[Targeting](RU-UO-Topic-targeting)

Ждёт появления серверного прицела не более указанного количества миллисекунд. Возвращает 1 при наличии прицела и 0 при истечении времени. Нулевой или отрицательный timeout означает проверку без длительного ожидания. Период опроса в этой сборке — не более 25 мс; утверждение старого справочника про 100 мс здесь не применяется. Не выбирает объект и не устанавливает автоматическую цель. Проверяется общий TargetManager: активный локальный курсор выбора тоже может влиять на результат. Не используйте ClientRequestObjectTarget как способ дождаться серверного запроса.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](RU-API-UO-WaitTarget)

[Targeting](RU-UO-Topic-targeting)

Компактный выбор автоматической цели. Конкретный serial/именованный объект ставится в очередь напрямую. Значения 0 и -1 включают поиск по загруженным персонажам/предметам с фильтрами type, color, distance, notoriety, nearest и maxZ; учитывается Ignore. При отсутствии совпадения подготовленная цель очищается. Команда не начинает каст или применение предмета.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](RU-API-UO-WaitTargetGround)

[Targeting](RU-UO-Topic-targeting)

Ищет загруженный предмет на земле по графике и необязательному цвету, затем ставит его serial в очередь target. Это поиск предмета, не статического тайла карты. При отсутствии результата отменяет следующий автоматический ответ.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](RU-API-UO-WaitTargetLast)

[Targeting](RU-UO-Topic-targeting)

Ставит lasttarget в очередь ответа на серверный прицел. Убедитесь, что последняя цель ещё действительна.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](RU-API-UO-WaitTargetObject)

[Targeting](RU-UO-Topic-targeting)

Ставит serial в очередь ответа на серверный прицел. Если прицел уже доступен, менеджер может ответить сразу; иначе цель ожидает следующего прицела. Два аргумента задают последовательность из двух объектов. Само действие (каст, применение инструмента или навыка) эта команда не запускает. Строковая форма разрешает именованные объекты, например self и lasttarget.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](RU-API-UO-WaitTargetObjectType)

[Targeting](RU-UO-Topic-targeting)

Готовит последовательность из двух целей: явно заданный объект id и найденный на земле предмет графики type/цвета color. Если один из объектов не найден, следующая автоматическая цель отменяется.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](RU-API-UO-WaitTargetSelf)

[Targeting](RU-UO-Topic-targeting)

Ставит текущего персонажа в очередь ответа на серверный прицел. Эквивалент WaitTargetObject("self").

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](RU-API-UO-WaitTargetTile)

[Targeting](RU-UO-Topic-targeting)

Ставит координаты тайла в очередь ответа на серверный прицел. Форма с одним аргументом принимает только строку 'lasttile'. Если последнего тайла нет, следующий автоматический ответ отменяется. Форма x,y,z использует graphic/type=0; форма type,x,y,z позволяет указать графику. Используйте действительные координаты карты и высоту; это не команда выбора местности мышью.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](RU-API-UO-WaitTargetType)

[Targeting](RU-UO-Topic-targeting)

Ищет предмет заданной графики в рюкзаке, включая загруженное содержимое вложенных контейнеров, и ставит найденный serial в очередь target. Опущенный color равен -1 (любой цвет). При отсутствии предмета сообщает об этом и отменяет следующий автоматический ответ.
