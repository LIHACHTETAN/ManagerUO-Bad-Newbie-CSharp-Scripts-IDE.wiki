# Runtime API — Координаты

**Символов: 7**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-getx"></a>
### [UO.GetX](API-UO-GetX)

[World & Geometry](UO-Topic-world-geometry)

Возвращает координату X объекта или мобила с указанным ObjID .

<a id="api-uo-gety"></a>
### [UO.GetY](API-UO-GetY)

[World & Geometry](UO-Topic-world-geometry)

Возвращает координату Y объекта или мобила с указанным ObjID .

<a id="api-uo-getyellowbar"></a>
### [UO.GetYellowBar](API-UO-GetYellowBar)

[Character](UO-Topic-character)

Возвращает 1, если у загруженного персонажа установлен флаг жёлтой полосы здоровья (IsYellowHits), иначе 0. Это именно клиентский флаг, а не независимое доказательство серверной неуязвимости.

<a id="api-uo-getz"></a>
### [UO.GetZ](API-UO-GetZ)

[World & Geometry](UO-Topic-world-geometry)

Возвращает координату Z (высоту) объекта или мобила с указанным ObjID .

<a id="api-uo-lasttargetx"></a>
### [UO.LastTargetX](API-UO-LastTargetX)

[Targeting](UO-Topic-targeting)

Возвращает игровую координату X загруженного объекта LastTarget.

<a id="api-uo-lasttargety"></a>
### [UO.LastTargetY](API-UO-LastTargetY)

[Targeting](UO-Topic-targeting)

Возвращает игровую координату Y загруженного объекта LastTarget.

<a id="api-uo-waittargetxyz"></a>
### [UO.WaitTargetXYZ](API-UO-WaitTargetXYZ)

[Targeting](UO-Topic-targeting)

Ставит координаты x,y,z в очередь ответа на серверный прицел с graphic/type=0. Используются координаты игровой карты, не пиксели экрана.
