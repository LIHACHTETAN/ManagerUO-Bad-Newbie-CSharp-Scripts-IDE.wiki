# Runtime API — Навыки

**Версия 51.0.1 · Символов: 13**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getskillcap"></a>
### [GetSkillCap](API-GetSkillCap)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getskillcurrentvalue"></a>
### [GetSkillCurrentValue](API-GetSkillCurrentValue)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getskilllockstate"></a>
### [GetSkillLockState](API-GetSkillLockState)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getskillvalue"></a>
### [GetSkillValue](API-GetSkillValue)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](API-UO-GetSkillCap)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](API-UO-GetSkillCurrentValue)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](API-UO-GetSkillLockState)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](API-UO-GetSkillValue)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](API-UO-SetSkillLockState)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](API-UO-SkillLockState)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](API-UO-SkillVal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](API-UO-TicksSkill)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](API-UO-UseSkill)

Отправляет запрос на применение заклинания/навыка. Строковая форма с одним аргументом возвращает 1 при принятии запроса клиентом и 0 при неизвестном имени или отказе. Это не подтверждение успешного эффекта на сервере. Форма с target сначала ставит цель в очередь, затем отправляет действие. Компактные формы с target=0/-1 ищут персонажа по фильтрам; явный serial используется напрямую. Последний флаг wait/waitTarget включает ожидание расходования очереди target до 1000 мс; при тайм-ауте возвращается 0 и очередь очищается. Флаг не является длительностью в миллисекундах.
