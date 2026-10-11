[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Runtime API — Настройки движения

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](RU-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Движение](RU-UO-Topic-movement)

The getter returns the current non-negative threshold; the setter clamps negative input to 0. MoveXY/newMoveXY/MoveXYZ check it before starting and while waiting for Pathfinder completion. If stamina is below a positive threshold, the movement request returns failure/stops instead of continuing to send steps.

<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](RU-UO-Topic-movement-Part-2#uo-moveopendoor)

[Движение](RU-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. During MoveXY/newMoveXY/MoveXYZ, true changes path construction itself: door cells are treated as traversable during A*, then the adjacent concrete door is opened just before its step. If the world changes after planning, the path look-ahead causes a bounded replan before more movement packets are sent.

<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](RU-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Движение](RU-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it when evaluating a diagonal whose two orthogonal side cells contain exactly one blocker.

<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](RU-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Движение](RU-UO-Topic-movement)

The getter returns the stored non-negative int; the setter clamps negative input to 0. MoveTo converts the current value to a bool with value>0. 0 keeps loaded living mobiles in the collision list; >0 omits their occupancy from scripted A* collision planning.

<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Движение](RU-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Движение](RU-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.
