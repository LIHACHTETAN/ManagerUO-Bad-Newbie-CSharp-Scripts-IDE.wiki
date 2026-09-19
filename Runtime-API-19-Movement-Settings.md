# Runtime API — Настройки движения

**Символов: 6**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](API-UO-moveCheckStamina)

[Movement](UO-Topic-movement)

The getter returns the current non-negative threshold; the setter clamps negative input to 0. MoveXY/newMoveXY/MoveXYZ check it before starting and while waiting for Pathfinder completion. If stamina is below a positive threshold, the movement request returns failure/stops instead of continuing to send steps.

<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](API-UO-moveOpenDoor)

[Movement](UO-Topic-movement)

The getter returns the current flag; the setter stores TRUE/FALSE. During MoveXY/newMoveXY/MoveXYZ, TRUE changes path construction itself: door cells are treated as traversable during A*, then the adjacent concrete door is opened just before its step. If the world changes after planning, the path look-ahead causes a bounded replan before more movement packets are sent.

<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](API-UO-moveThroughCorner)

[Movement](UO-Topic-movement)

The getter returns the current flag; the setter stores TRUE/FALSE. The Pathfinder applies it when evaluating a diagonal whose two orthogonal side cells contain exactly one blocker.

<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](API-UO-moveThroughNPC)

[Movement](UO-Topic-movement)

The getter returns the stored non-negative Integer; the setter clamps negative input to 0. MoveTo converts the current value to a Boolean with value>0. 0 keeps loaded living mobiles in the collision list; >0 omits their occupancy from scripted A* collision planning.

<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer)

[Movement](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking while mounted**. The value is propagated from Basic runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer)

[Movement](UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking on foot**. The value is propagated from Basic runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.
