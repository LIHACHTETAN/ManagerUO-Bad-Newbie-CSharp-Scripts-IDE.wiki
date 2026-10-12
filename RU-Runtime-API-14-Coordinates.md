[Українська](Runtime-API-14-Coordinates) · [Русский](RU-Runtime-API-14-Coordinates) · [English](EN-Runtime-API-14-Coordinates) · [Deutsch](DE-Runtime-API-14-Coordinates) · [Français](FR-Runtime-API-14-Coordinates) · [Italiano](IT-Runtime-API-14-Coordinates) · [Español](ES-Runtime-API-14-Coordinates) · [繁體中文](ZH-TW-Runtime-API-14-Coordinates) · [日本語](JA-Runtime-API-14-Coordinates) · [한국어](KO-Runtime-API-14-Coordinates)

# Runtime API — Координаты

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-getx"></a>
### [UO.GetX](RU-UO-Topic-world-geometry#uo-getx)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает координату X объекта или мобила с указанным ObjID .

<a id="api-uo-gety"></a>
### [UO.GetY](RU-UO-Topic-world-geometry#uo-gety)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает координату Y объекта или мобила с указанным ObjID .

<a id="api-uo-getyellowbar"></a>
### [UO.GetYellowBar](RU-UO-Topic-character-Part-3#uo-getyellowbar)

[Персонаж](RU-UO-Topic-character)

Возвращает 1, если у загруженного персонажа установлен флаг жёлтой полосы здоровья (IsYellowHits), иначе 0. Это именно клиентский флаг, а не независимое доказательство серверной неуязвимости.

<a id="api-uo-getz"></a>
### [UO.GetZ](RU-UO-Topic-world-geometry-Part-2#uo-getz)

[Мир и геометрия](RU-UO-Topic-world-geometry)

Возвращает координату Z (высоту) объекта или мобила с указанным ObjID .

<a id="api-uo-lasttargetx"></a>
### [UO.LastTargetX](RU-UO-Topic-targeting#uo-lasttargetx)

[Targeting](RU-UO-Topic-targeting)

Возвращает игровую координату X загруженного объекта LastTarget.

<a id="api-uo-lasttargety"></a>
### [UO.LastTargetY](RU-UO-Topic-targeting#uo-lasttargety)

[Targeting](RU-UO-Topic-targeting)

Возвращает игровую координату Y загруженного объекта LastTarget.

<a id="api-uo-waittargetxyz"></a>
### [UO.WaitTargetXYZ](RU-UO-Topic-targeting#uo-waittargetxyz)

[Targeting](RU-UO-Topic-targeting)

Ставит координаты x,y,z в очередь ответа на серверный прицел с graphic/type=0. Используются координаты игровой карты, не пиксели экрана.
