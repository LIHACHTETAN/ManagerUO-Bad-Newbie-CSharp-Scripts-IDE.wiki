# Runtime API — Флаги состояния

**Версия 51.0.1 · Символов: 26**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-alive"></a>
### [Alive](API-Alive)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-dead"></a>
### [Dead](API-Dead)

Возвращает True , если персонаж мёртв, False в противном случае.

<a id="api-getalive"></a>
### [GetAlive](API-GetAlive)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getdead"></a>
### [GetDead](API-GetDead)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-gethidden"></a>
### [GetHidden](API-GetHidden)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getpoisoned"></a>
### [GetPoisoned](API-GetPoisoned)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-hidden"></a>
### [Hidden](API-Hidden)

мобайл is hidden, use IsHidden .

<a id="api-isalive"></a>
### [IsAlive](API-IsAlive)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-isdead"></a>
### [IsDead](API-IsDead)

мобайл is dead, False otherwise.

<a id="api-ishidden"></a>
### [IsHidden](API-IsHidden)

мобайл is hidden (invisible), False otherwise.

<a id="api-ispoisoned"></a>
### [IsPoisoned](API-IsPoisoned)

мобайл is poisoned, False otherwise.

<a id="api-poisoned"></a>
### [Poisoned](API-Poisoned)

Возвращает True , если собственный персонаж в данный момент отравлен, иначе False .

<a id="api-uo-alive"></a>
### [UO.Alive](API-UO-Alive)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-dead"></a>
### [UO.Dead](API-UO-Dead)

Возвращает True , если персонаж мёртв, False в противном случае.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](API-UO-GetAlive)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getdead"></a>
### [UO.GetDead](API-UO-GetDead)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](API-UO-GetHidden)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](API-UO-GetPoisoned)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-hidden"></a>
### [UO.Hidden](API-UO-Hidden)

мобайл is hidden, use IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](API-UO-IsAlive)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isdead"></a>
### [UO.IsDead](API-UO-IsDead)

мобайл is dead, False otherwise.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](API-UO-IsHidden)

мобайл is hidden (invisible), False otherwise.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](API-UO-IsPoisoned)

мобайл is poisoned, False otherwise.

<a id="api-uo-poison"></a>
### [UO.Poison](API-UO-Poison)

Применяет Skill Poisoning к бутылке яда и обьекту.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](API-UO-Poisoned)

Возвращает True , если собственный персонаж в данный момент отравлен, иначе False .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](API-UO-TicksDead)

При первом чтении в состоянии смерти сохраняет UO.Timer и возвращает эту метку. Это десятые доли секунды, не длительность с момента смерти; отсутствие зафиксированной смерти даёт 0.
