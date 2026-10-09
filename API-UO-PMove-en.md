# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Compatible move command to X/Y via separate key steps with a limit of 30 seconds.

## Exact syntax

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## Parameters

- `targetX` — Target world X.
- `x` — Target world X.
- `targetY` — Target world Y.
- `y` — Target world Y.
- `z` — The third compatible argument is accepted but ignored. For height control use MoveXYZ.

## Returns

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.

## Behavior

- This is a simple movement towards the target with a 75 ms pause between attempts, without a full search for a detour. For new scenarios with obstacles, use NewMoveXY.
- If the exact X/Y is not reached within 30 seconds, a message is displayed. Success cannot be derived from the result Unit; compare coordinates.
- MoveOff disables the key steps of this command, MoveOn enables it again. PMove with the movement turned off can still wait to the limit.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. PMove

Compatible move command to X/Y via separate key steps with a limit of 30 seconds.

Registered forms:
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

This is a simple movement towards the target with a pause of 75 ms between attempts, without a full-fledged search for a detour. For new scenarios with obstacles, use NewMoveXY.

Tested fragment C#:
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `PMove`.

#### 2. PMove

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

If the exact X/Y is not reached within 30 seconds, a message is displayed. Success cannot be derived from the result Unit; compare coordinates.

Tested fragment C#:
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `PMove`.

#### 3. MakeStepByKey

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

MoveOff disables the key steps of this command, MoveOn enables it again. PMove with the movement turned off can still wait to the limit.

Tested fragment C#:
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MakeStepByKey`.

#### 4. Wait

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

MoveOff disables the key steps of this command, MoveOn enables it again. PMove with the movement turned off can still wait to the limit.

Tested fragment C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Wait`.

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.


## Examples

### Pass the next square

```vb
# Pass the next square
#
# Compatible move command to X/Y via separate key steps with a limit of 30 seconds.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # x/y set the destination. MoveOn enables keyboard steps.
    # PMove does not return a number: the position is read separately.

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**Parameter and execution notes:**

- x/y set the destination. MoveOn enables keyboard steps.
- PMove does not return a number: the position is read separately.

### Check the result by coordinates

```vb
# Check the result by coordinates
#
# Compatible move command to X/Y via separate key steps with a limit of 30 seconds.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # Replace 1445/1690 with your accessible point.
    # The check compares both coordinates; Unit does not fit IF UO.PMove(...).

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**Parameter and execution notes:**

- Replace 1445/1690 with your accessible point.
- The check compares both coordinates; Unit does not fit IF UO.PMove(...).

### Compatible form with third argument

```vb
# Compatible form with third argument
#
# Compatible move command to X/Y via separate key steps with a limit of 30 seconds.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # X/Y coincide with the current ones, so there is no need to go.
    # z=20 is ignored and does not raise to the top floor. For this you need MoveXYZ with a real point
    # stairs.

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**Parameter and execution notes:**

- X/Y coincide with the current ones, so there is no need to go.
- z=20 is ignored and does not raise to the top floor. For this you need MoveXYZ with a real ladder point.

## Standard movement speed

Minimum step interval: on foot — walk 400 ms, run 200 ms; mounted — walk 200 ms, run 100 ms.

These are client defaults, not automatically detected shard settings. Server speed modes and flight are handled separately. Script timers can slow movement but cannot reduce these limits.

Steps, routes, Follow, mouse/keyboard control and the map share the player queue. Replacing a route, turning or receiving a server position correction does not erase the remaining delay after a step request. A stalled frame does not cause a catch-up burst. Acknowledgements, obstacles and poor connectivity can slow movement.

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
