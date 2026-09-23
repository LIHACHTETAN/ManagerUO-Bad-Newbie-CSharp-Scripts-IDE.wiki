# UO.GetQuestArrow

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the position of a server quest arrow. It reports where the server marker points, not the local Track marker.

## Exact syntax

```text
UO.GetQuestArrow() -> Array
UO.GetQuestArrow(point:Any) -> Array
```

## Parameters

- `point` — Optional legacy placeholder. UO.GetQuestArrow(point) remains compatible but neither reads nor modifies point. Prefer UO.GetQuestArrow() and its returned array.

## Returns

Array [exists, x, y], exactly three integers. [0] is 1 (true) for an active server arrow or 0 (false); [1] is X and [2] is Y. No arrow returns [0, 0, 0]. Only [0] is a logical flag; the array is not Boolean. Multiple arrows return the first retained one; no ID selector is accepted.

## Behavior

- Server arrows and the local marker are separate. Track(0) does not remove a server arrow. Without graphics the marker is retained and displayed when the view opens. Closing graphics retains markers; disconnect clears them. The server can move or remove its arrow. Coordinates do not prove reachability.
- Tile coordinates on the current map, not window pixels. No Z or map argument. Choose a valid point on your map; the command does not validate passability, plan a path or follow a moving target.
- Optional legacy placeholder. UO.GetQuestArrow(point) remains compatible but neither reads nor modifies point. Prefer UO.GetQuestArrow() and its returned array.

### Internal functions: from call to result

SessionCharacterPanels validates complete profile/arrow packets and stores records on the session thread. The bridge reads them without graphics. GetProfile sends 0xB8 and waits up to 3 seconds in 25 ms intervals for available text. Track updates its separate local marker. ProfileGump and QuestArrowGump display the same records. Arrows are excluded from GetGumpsCount server dialogs.

#### 1. GetQuestArrow

Reads the position of a server quest arrow. It reports where the server marker points, not the local Track marker.

Array [exists, x, y], exactly three integers. [0] is 1 (true) for an active server arrow or 0 (false); [1] is X and [2] is Y. No arrow returns [0, 0, 0]. Only [0] is a logical flag; the array is not Boolean. Multiple arrows return the first retained one; no ID selector is accepted.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetQuestArrow`.

#### 2. SessionCharacterPanels

Server arrows and the local marker are separate. Track(0) does not remove a server arrow. Without graphics the marker is retained and displayed when the view opens. Closing graphics retains markers; disconnect clears them. The server can move or remove its arrow. Coordinates do not prove reachability.

SessionCharacterPanels validates complete profile/arrow packets and stores records on the session thread. The bridge reads them without graphics. GetProfile sends 0xB8 and waits up to 3 seconds in 25 ms intervals for available text. Track updates its separate local marker. ProfileGump and QuestArrowGump display the same records. Arrows are excluded from GetGumpsCount server dialogs.

Project source: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; function `SessionCharacterPanels`.

Array [exists, x, y], exactly three integers. [0] is 1 (true) for an active server arrow or 0 (false); [1] is X and [2] is Y. No arrow returns [0, 0, 0]. Only [0] is a logical flag; the array is not Boolean. Multiple arrows return the first retained one; no ID selector is accepted.


## Examples

### Direct use

```vb
# Direct use
#
# Reads the position of a server quest arrow. It reports where the server marker points, not the
# local Track marker.
#
# Array [exists, x, y], exactly three integers. [0] is 1 (true) for an active server arrow or 0
# (false); [1] is X and [2] is Y. No arrow returns [0, 0, 0]. Only [0] is a logical flag; the
# array is not Boolean. Multiple arrows return the first retained one; no ID selector is
# accepted.

SUB Main()
    # Check [0] before using [1]/[2] as X/Y. Do not pass the array as an object serial or Boolean.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = TRUE THEN
        UO.Print(CStr(arrow[1]) + ", " + CStr(arrow[2]))
    END IF
END SUB
```

**Parameter and execution notes:**

- Check [0] before using [1]/[2] as X/Y. Do not pass the array as an object serial or Boolean.

### Game condition

```vb
# Game condition
#
# Reads the position of a server quest arrow. It reports where the server marker points, not the
# local Track marker.
#
# Array [exists, x, y], exactly three integers. [0] is 1 (true) for an active server arrow or 0
# (false); [1] is X and [2] is Y. No arrow returns [0, 0, 0]. Only [0] is a logical flag; the
# array is not Boolean. Multiple arrows return the first retained one; no ID selector is
# accepted.

SUB Main()
    # Copies the server arrow coordinates into a local Track marker. No movement occurs. Later
    # server changes do not automatically update the copy.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 1 THEN
        UO.Track(1, arrow[1], arrow[2])
    END IF
END SUB
```

**Parameter and execution notes:**

- Copies the server arrow coordinates into a local Track marker. No movement occurs. Later server changes do not automatically update the copy.

### Complete helper function

```vb
# Complete helper function
#
# Reads the position of a server quest arrow. It reports where the server marker points, not the
# local Track marker.
#
# Array [exists, x, y], exactly three integers. [0] is 1 (true) for an active server arrow or 0
# (false); [1] is X and [2] is Y. No arrow returns [0, 0, 0]. Only [0] is a logical flag; the
# array is not Boolean. Multiple arrows return the first retained one; no ID selector is
# accepted.

SUB Main()
    # ArrowDistance returns UO.GetDistance(x,y) to the server point, or −1 without an arrow. Within
    # two tiles it removes only local Track, leaving the server arrow.

    VAR distance = ArrowDistance()
    IF distance >= 0 AND distance <= 2 THEN
        UO.Track(0)
    END IF
END SUB

FUNCTION ArrowDistance()
    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(arrow[1], arrow[2])
END FUNCTION
```

**Parameter and execution notes:**

- ArrowDistance returns UO.GetDistance(x,y) to the server point, or −1 without an arrow. Within two tiles it removes only local Track, leaving the server arrow.

[Русский](API-UO-GetQuestArrow) · [English](API-UO-GetQuestArrow-en) · [Українська](API-UO-GetQuestArrow-uk) · [Deutsch](API-UO-GetQuestArrow-de) · [Français](API-UO-GetQuestArrow-fr) · [Italiano](API-UO-GetQuestArrow-it) · [Español](API-UO-GetQuestArrow-es) · [繁體中文](API-UO-GetQuestArrow-zh-tw) · [日本語](API-UO-GetQuestArrow-ja) · [한국어](API-UO-GetQuestArrow-ko)
