[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# 런타임 API — 모션 설정

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

[이동](KO-UO-Topic-movement)

The getter returns the current non-negative threshold; the setter clamps negative input to 0. MoveXY/newMoveXY/MoveXYZ check it before starting and while waiting for Pathfinder completion. If stamina is below a positive threshold, the movement request returns failure/stops instead of continuing to send steps.

<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

[이동](KO-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. During MoveXY/newMoveXY/MoveXYZ, true changes path construction itself: door cells are treated as traversable during A*, then the adjacent concrete door is opened just before its step. If the world changes after planning, the path look-ahead causes a bounded replan before more movement packets are sent.

<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

[이동](KO-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it when evaluating a diagonal whose two orthogonal side cells contain exactly one blocker.

<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

[이동](KO-UO-Topic-movement)

The getter returns the stored non-negative int; the setter clamps negative input to 0. MoveTo converts the current value to a bool with value>0. 0 keeps loaded living mobiles in the collision list; >0 omits their occupancy from scripted A* collision planning.

<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[이동](KO-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[이동](KO-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.
