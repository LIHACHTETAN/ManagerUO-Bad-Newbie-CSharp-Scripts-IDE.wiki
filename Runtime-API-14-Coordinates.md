# Runtime API — Координаты

**Версия 51.0.1 · Символов: 11**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getx"></a>
### [GetX](API-GetX)

Возвращает координату X объекта или мобила с указанным ObjID .

<a id="api-gety"></a>
### [GetY](API-GetY)

Возвращает координату Y объекта или мобила с указанным ObjID .

<a id="api-getyellowbar"></a>
### [GetYellowBar](API-GetYellowBar)

Возвращает 1, если у загруженного персонажа установлен флаг жёлтой полосы здоровья (IsYellowHits), иначе 0. Это именно клиентский флаг, а не независимое доказательство серверной неуязвимости.

<a id="api-getz"></a>
### [GetZ](API-GetZ)

Возвращает координату Z (высоту) объекта или мобила с указанным ObjID .

<a id="api-uo-getx"></a>
### [UO.GetX](API-UO-GetX)

Возвращает координату X объекта или мобила с указанным ObjID .

<a id="api-uo-gety"></a>
### [UO.GetY](API-UO-GetY)

Возвращает координату Y объекта или мобила с указанным ObjID .

<a id="api-uo-getyellowbar"></a>
### [UO.GetYellowBar](API-UO-GetYellowBar)

Возвращает 1, если у загруженного персонажа установлен флаг жёлтой полосы здоровья (IsYellowHits), иначе 0. Это именно клиентский флаг, а не независимое доказательство серверной неуязвимости.

<a id="api-uo-getz"></a>
### [UO.GetZ](API-UO-GetZ)

Возвращает координату Z (высоту) объекта или мобила с указанным ObjID .

<a id="api-uo-lasttargetx"></a>
### [UO.LastTargetX](API-UO-LastTargetX)

Возвращает игровую координату X загруженного объекта LastTarget.

<a id="api-uo-lasttargety"></a>
### [UO.LastTargetY](API-UO-LastTargetY)

Возвращает игровую координату Y загруженного объекта LastTarget.

<a id="api-uo-waittargetxyz"></a>
### [UO.WaitTargetXYZ](API-UO-WaitTargetXYZ)

Ставит координаты x,y,z в очередь ответа на серверный прицел с graphic/type=0. Используются координаты игровой карты, не пиксели экрана.
