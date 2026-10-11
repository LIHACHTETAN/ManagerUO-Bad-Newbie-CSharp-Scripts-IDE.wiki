[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Runtime API — Paramètres de mouvement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](FR-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Mouvement](FR-UO-Topic-movement)

The getter returns the current non-negative threshold; the setter clamps negative input to 0. MoveXY/newMoveXY/MoveXYZ check it before starting and while waiting for Pathfinder completion. If stamina is below a positive threshold, the movement request returns failure/stops instead of continuing to send steps.

<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](FR-UO-Topic-movement-Part-2#uo-moveopendoor)

[Mouvement](FR-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. During MoveXY/newMoveXY/MoveXYZ, true changes path construction itself: door cells are treated as traversable during A*, then the adjacent concrete door is opened just before its step. If the world changes after planning, the path look-ahead causes a bounded replan before more movement packets are sent.

<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](FR-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Mouvement](FR-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it when evaluating a diagonal whose two orthogonal side cells contain exactly one blocker.

<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](FR-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Mouvement](FR-UO-Topic-movement)

The getter returns the stored non-negative int; the setter clamps negative input to 0. MoveTo converts the current value to a bool with value>0. 0 keeps loaded living mobiles in the collision list; >0 omits their occupancy from scripted A* collision planning.

<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Mouvement](FR-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Mouvement](FR-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **walking on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.
