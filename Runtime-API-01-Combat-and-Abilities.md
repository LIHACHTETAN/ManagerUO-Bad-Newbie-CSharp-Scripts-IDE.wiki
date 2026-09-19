# Runtime API — Бой и способности

**Символов: 8**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-lastattack"></a>
### [lastattack](API-lastattack)

Именованный объект, разрешаемый из текущего состояния клиента. Используйте как аргумент serial/object; наличие такого имени не гарантирует, что соответствующий объект сейчас существует.

<a id="api-uo-attack"></a>
### [UO.Attack](API-UO-Attack)

[Combat](UO-Topic-combat)

Атакует мобайла с указанным ObjID .

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](API-UO-AttackNearest)

[Combat](UO-Topic-combat)

Выбирает персонажа по notoriety и дополнительным фильтрам distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly, затем посылает запрос атаки. classMask сопоставляется с загруженным текстом имени, титула и экипировки, а не со скрытым серверным классом. Возвращаемое ненулевое значение — выбранный serial; 0 — подходящей цели нет. Поддерживается 1–9 аргументов.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](API-UO-IsWarMode)

[Combat](UO-Topic-combat)

мобайл is in war mode (combat stance), False otherwise.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](API-UO-LastAttack)

[Combat](UO-Topic-combat)

Возвращает серийный номер (ID) последнего мобайла, которого атаковал персонаж.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](API-UO-SetWarMode)

[Combat](UO-Topic-combat)

Включает или отключает режим войны (боевую стойку) персонажа.

<a id="api-uo-warmode"></a>
### [UO.WarMode](API-UO-WarMode)

[Combat](UO-Topic-combat)

Включает 1, выключает 0 или переключает flip боевой режим.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](API-UO-WarTargetID)

[Combat](UO-Topic-combat)

Возвращает serial (ID) текущей боевой цели (мобайла, который сейчас атакуется).
