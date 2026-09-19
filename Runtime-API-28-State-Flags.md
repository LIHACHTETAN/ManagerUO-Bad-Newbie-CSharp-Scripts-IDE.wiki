# Runtime API — Флаги состояния

**Символов: 14**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-alive"></a>
### [UO.Alive](API-UO-Alive)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-dead"></a>
### [UO.Dead](API-UO-Dead)

[Character](UO-Topic-character)

Возвращает True , если персонаж мёртв, False в противном случае.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](API-UO-GetAlive)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getdead"></a>
### [UO.GetDead](API-UO-GetDead)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](API-UO-GetHidden)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](API-UO-GetPoisoned)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-hidden"></a>
### [UO.Hidden](API-UO-Hidden)

[Character](UO-Topic-character)

мобайл is hidden, use IsHidden .

<a id="api-uo-isalive"></a>
### [UO.IsAlive](API-UO-IsAlive)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isdead"></a>
### [UO.IsDead](API-UO-IsDead)

[Character](UO-Topic-character)

мобайл is dead, False otherwise.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](API-UO-IsHidden)

[Character](UO-Topic-character)

мобайл is hidden (invisible), False otherwise.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](API-UO-IsPoisoned)

[Character](UO-Topic-character)

мобайл is poisoned, False otherwise.

<a id="api-uo-poison"></a>
### [UO.Poison](API-UO-Poison)

[Character](UO-Topic-character)

Применяет Skill Poisoning к бутылке яда и обьекту.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](API-UO-Poisoned)

[Character](UO-Topic-character)

Возвращает True , если собственный персонаж в данный момент отравлен, иначе False .

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](API-UO-TicksDead)

[Character](UO-Topic-character)

При первом чтении в состоянии смерти сохраняет UO.Timer и возвращает эту метку. Это десятые доли секунды, не длительность с момента смерти; отсутствие зафиксированной смерти даёт 0.
