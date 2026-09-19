# Runtime API — Именованные параметры

**Символов: 47**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-above"></a>
### [above](API-above)

`above` — специальное строковое значение для отбора в `UO.FindMobile`. Высота объекта строго больше Z персонажа. Равная Z не подходит.

<a id="api-all"></a>
### [all](API-all)

`all` — специальное строковое значение для отбора в `UO.FindMobile`. Не добавляет условия в своей позиции. Остальные переданные фильтры и общий радиус продолжают действовать.

<a id="api-backpack"></a>
### [backpack](API-backpack)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-below"></a>
### [below](API-below)

`below` — специальное строковое значение для отбора в `UO.FindMobile`. Высота объекта строго меньше Z персонажа. Равная Z не подходит.

<a id="api-east"></a>
### [east](API-east)

`east` — специальное строковое значение для отбора в `UO.FindMobile`. X объекта строго больше X персонажа. Y не ограничивается.

<a id="api-far"></a>
### [far](API-far)

`far` — специальное строковое значение для отбора в `UO.FindMobile`. Расстояние не меньше 10 клеток; верхнюю границу задаёт UO.FindDistance(). Это не безлимитный поиск.

<a id="api-finditem"></a>
### [finditem](API-finditem)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-human"></a>
### [human](API-human)

`human` — специальное строковое значение для отбора в `UO.FindMobile`. Graphic тела входит в набор humanoid тел движка: 0x0190–0x0193, 0x025D–0x0260, 0x029A–0x029B, 0x02B6–0x02B7. Это включает соответствующие человеческие, эльфийские и горгульи тела; принадлежность игроку не проверяется.

<a id="api-lastcorpse"></a>
### [lastcorpse](API-lastcorpse)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-laststatus"></a>
### [laststatus](API-laststatus)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-lasttarget"></a>
### [lasttarget](API-lasttarget)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-medium"></a>
### [medium](API-medium)

`medium` — специальное строковое значение для отбора в `UO.FindMobile`. Расстояние от 5 до 9 клеток включительно.

<a id="api-mob"></a>
### [mob](API-mob)

`mob` — специальное строковое значение для отбора в `UO.FindMobile`. IsNpc не равен 0 И graphic НЕ входит в набор human. Может подойти животное или питомец; враждебность не проверяется.

<a id="api-near"></a>
### [near](API-near)

`near` — специальное строковое значение для отбора в `UO.FindMobile`. Расстояние не больше 4 клеток, включая 4. Персонаж на тех же X/Y тоже может подойти.

<a id="api-north"></a>
### [north](API-north)

`north` — специальное строковое значение для отбора в `UO.FindMobile`. Y объекта строго меньше Y персонажа. X не ограничивается: это северная полуплоскость, а не направление взгляда.

<a id="api-npc"></a>
### [npc](API-npc)

`npc` — специальное строковое значение для отбора в `UO.FindMobile`. IsNpc не равен 0 И graphic входит в набор human. NPC с нечеловеческим телом сюда не попадает.

<a id="api-self"></a>
### [self](API-self)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-south"></a>
### [south](API-south)

`south` — специальное строковое значение для отбора в `UO.FindMobile`. Y объекта строго больше Y персонажа. X не ограничивается.

<a id="api-uo-backpack"></a>
### [UO.Backpack](API-UO-Backpack)

[Containers](UO-Topic-containers)

Возвращает ID рюкзака текущего персонажа.

<a id="api-uo-connected"></a>
### [UO.Connected](API-UO-Connected)

[Client & Connection](UO-Topic-client-connection)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dir"></a>
### [UO.Dir](API-UO-Dir)

[Movement](UO-Topic-movement)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-direction"></a>
### [UO.Direction](API-UO-Direction)

[Movement](UO-Topic-movement)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-finditem"></a>
### [UO.FindItem](API-UO-FindItem)

[Search](UO-Topic-search)

Возвращает ID последнего объекта, найденного через FindType , FindTypeEx или FindTypesArrayEx .

<a id="api-uo-followers"></a>
### [UO.Followers](API-UO-Followers)

[Mobiles](UO-Topic-mobiles)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-followersmax"></a>
### [UO.FollowersMax](API-UO-FollowersMax)

[Mobiles](UO-Topic-mobiles)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getfollowers"></a>
### [UO.GetFollowers](API-UO-GetFollowers)

[Mobiles](UO-Topic-mobiles)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getfollowersmax"></a>
### [UO.GetFollowersMax](API-UO-GetFollowersMax)

[Mobiles](UO-Topic-mobiles)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getgold"></a>
### [UO.GetGold](API-UO-GetGold)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getpetscurrent"></a>
### [UO.GetPetsCurrent](API-UO-GetPetsCurrent)

[Mobiles](UO-Topic-mobiles)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getpetsmax"></a>
### [UO.GetPetsMax](API-UO-GetPetsMax)

[Mobiles](UO-Topic-mobiles)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getworldnum"></a>
### [UO.GetWorldNum](API-UO-GetWorldNum)

[World & Geometry](UO-Topic-world-geometry)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-gold"></a>
### [UO.Gold](API-UO-Gold)

[Character](UO-Topic-character)

Возвращает текущее количество золота персонажа (как отображается в окне статуса).

<a id="api-uo-ismoving"></a>
### [UO.IsMoving](API-UO-IsMoving)

[Movement](UO-Topic-movement)

Читает состояние движения текущего персонажа: 1 — движется, 0 — не движется. Само чтение не запускает движение.

<a id="api-uo-isonline"></a>
### [UO.IsOnline](API-UO-IsOnline)

[Client & Connection](UO-Topic-client-connection)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-laststatus"></a>
### [UO.LastStatus](API-UO-LastStatus)

[Character](UO-Topic-character)

Возвращает серийный номер (ID) последнего мобайла или объекта, для которого был получен статус.

<a id="api-uo-lasttarget"></a>
### [UO.LastTarget](API-UO-LastTarget)

[Targeting](UO-Topic-targeting)

Возвращает серийный номер (ID) последнего объекта или мобайла, на который был применен таргет.

<a id="api-uo-moving"></a>
### [UO.Moving](API-UO-Moving)

[Movement](UO-Topic-movement)

Читает состояние движения текущего персонажа: 1 — движется, 0 — не движется. Само чтение не запускает движение.

<a id="api-uo-name"></a>
### [UO.Name](API-UO-Name)

[Items](UO-Topic-items)

Для задания имён списков покупки и продажи команд Buy, Sell, спиков вещей одеяния команд Dress, Arm, отдельных типов и обьектов, команд AddObject, AddType используются имена, которые придумывает пользователь.

<a id="api-uo-online"></a>
### [UO.Online](API-UO-Online)

[Client & Connection](UO-Topic-client-connection)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-petscurrent"></a>
### [UO.PetsCurrent](API-UO-PetsCurrent)

[Mobiles](UO-Topic-mobiles)

Возвращает текущее количество петов/фолловеров персонажа.

<a id="api-uo-petsmax"></a>
### [UO.PetsMax](API-UO-PetsMax)

[Mobiles](UO-Topic-mobiles)

Возвращает максимальное количество петов/фолловеров, которых может иметь персонаж.

<a id="api-uo-self"></a>
### [UO.Self](API-UO-Self)

[Character](UO-Topic-character)

Возвращает serial (ID) текущего персонажа (игрока).

<a id="api-uo-worldnum"></a>
### [UO.WorldNum](API-UO-WorldNum)

[World & Geometry](UO-Topic-world-geometry)

Возвращает номер текущего мира (фасета), в котором находится персонаж.

<a id="api-uo-x"></a>
### [UO.X](API-UO-X)

[World & Geometry](UO-Topic-world-geometry)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-y"></a>
### [UO.Y](API-UO-Y)

[World & Geometry](UO-Topic-world-geometry)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-z"></a>
### [UO.Z](API-UO-Z)

[World & Geometry](UO-Topic-world-geometry)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-west"></a>
### [west](API-west)

`west` — специальное строковое значение для отбора в `UO.FindMobile`. X объекта строго меньше X персонажа. Y не ограничивается.
