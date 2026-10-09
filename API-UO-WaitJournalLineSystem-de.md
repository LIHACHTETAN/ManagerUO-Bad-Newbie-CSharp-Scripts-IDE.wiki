# UO.WaitJournalLineSystem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Warten auf eine passende Nachricht mit dem Autorennamen System.

## Genaue Syntax

```text
UO.WaitJournalLineSystem(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## Parameter

- `StartTime` — Erforderliches Startlabel: Integer Now() in Millisekunden, 0 ist der Start der Ausführung. Decimal OLE date von LineTime (moderne Daten 20000...100000 Tage) wird ebenfalls akzeptiert. Ganzzahlen 20000...100000 sind immer Millisekunden, kein Datum. Geben Sie nicht das Alter des Eintrags an.
- `Str` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage. Suche ohne Berücksichtigung der Groß-/Kleinschreibung.
- `MaxWaitTimeMS` — Obligatorisches Integer-Timeout in Millisekunden; Ein positiver Wert begrenzt das Warten, 0 bedeutet unbegrenztes Warten. Negative Werte sind auf 0 beschränkt. Das Anhalten des Skripts unterbricht die Wartezeit.

## Rückgabewert

Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Dies ist kein Index oder eine Größe. Boolesche Werte können im Skript auch als 1/0 erscheinen.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Die anfängliche Grenze ist beim Aufruf festgelegt, die Abfrage erfolgt etwa alle 25 ms. Die Vorfreude selbst löst die Fertigkeit oder den Gegenstand nicht aus. LineCount nach dem Warten bezieht sich auf die letzte Suche.
- In dieser Anpassung wird System durch den Namen des Autors identifiziert, ohne Berücksichtigung der Groß- und Kleinschreibung; Das Team arbeitet mit der allgemeinen Zeitschrift ClassicUO.
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Warten auf eine passende Nachricht mit dem Namen des Autors System.

Eingetragene Formulare:
```text
UO.WaitJournalLineSystem(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
            }

            throw new NativeSubrutineException($"UO.{name} is registered, but this operation is not implemented by the ClassicUO runtime.");
        }

        private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)
        {
            if (fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue
                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue
                || map < 0 || map > byte.MaxValue)
                return false;
            int x = fromX;
            int y = fromY;
            int z = fromZ;
            int dx = Math.Abs(toX - fromX);
            int dy = Math.Abs(toY - fromY);
            int sx = fromX < toX ? 1 : -1;
            int sy = fromY < toY ? 1 : -1;
            int error = dx - dy;
            for (int guard = 0; guard < 4096 && (x != toX || y != toY); guard++)
            {
                int oldX = x;
                int oldY = y;
                int twice = error * 2;
                if (twice > -dy) { error -= dy; x += sx; }
                if (twice < dx) { error += dx; y += sy; }
                if (state.BadLocations.Contains(x + "," + y)) return false;
                int[] step = bridge.CheckWorldStep(oldX, oldY, z, x, y, map);
                if (step.Length == 0 || step[0] == 0) return false;
                if (step.Length > 1) z = step[1];

                int losOptions = state.LosOptions;
                if (losOptions != 0)
                {
                    if (bridge.CheckLosCell(x, y, z, map, losOptions) == 0)
                        return false;

                    // Sphere corner-check compatibility: for diagonal ray steps,
                    // optionally require both adjacent cardinal cells to remain clear.
                    if ((losOptions & 0x100) != 0 && x != oldX && y != oldY)
                    {
                        if (bridge.CheckLosCell(x, oldY, z, map, losOptions) == 0
                            || bridge.CheckLosCell(oldX, y, z, map, losOptions) == 0)
                            return false;
                    }
                }
            }
            return x == toX && y == toY && Math.Abs((long)z - toZ) <= 20;
        }

        private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,
            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,
            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)
        {
            if (!PortablePathSearch.ValidPoint(x, y, z)) return 0;
            if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                return 0;
            if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                return 0;

            int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
            int safeAccuracyZ = Math.Max(0, Math.Min(255, accuracyZ));
            int currentX = bridge.GetX(bridge.Self);
            int currentY = bridge.GetY(bridge.Self);
            int currentZ = bridge.GetZ(bridge.Self);
            if (!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)) return 0;
            int startX = currentX;
            int startY = currentY;
            int requestedDistance = Math.Max(Math.Abs(x - startX), Math.Abs(y - startY));
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return 0;
            if (requestedDistance <= safeAccuracy && Math.Abs(z - currentZ) <= safeAccuracyZ)
                return 1;

            bool openDoors = openDoorsOverride ?? (state.MoveOpenDoor != 0);
            bool throughNpcs = avoidMobiles.HasValue ? !avoidMobiles.Value : state.MoveThroughNpc > 0;
            int started = bridge.MoveTo(
                x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors,
                state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier),
                Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ,
                optimized, state.MoveBetweenTwoCorners != 0);
            if (started == 0)
                return 0;

            DateTime startedAt = timeSource.Now;
            DateTime lastProgressAt = startedAt;
            int lastX = currentX;
            int lastY = currentY;
            int lastZ = currentZ;
            int observedSteps = 0;
            while (bridge.Move() != 0)
            {
                if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                {
                    bridge.StopMoving();
                    return 0;
                }
                if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                {
                    bridge.StopMoving();
                    return 0;
                }
                if (timeoutMs > 0 && (timeSource.Now - startedAt).TotalMilliseconds >= timeoutMs)
                {
                    bridge.StopMoving();
                    return 0;
                }

                currentX = bridge.GetX(bridge.Self);
                currentY = bridge.GetY(bridge.Self);
                currentZ = bridge.GetZ(bridge.Self);
                bool moved = currentX != lastX || currentY != lastY || currentZ != lastZ;
                if (moved)
                {
                    observedSteps++;
                    lastProgressAt = timeSource.Now;
                    if (!string.IsNullOrWhiteSpace(stepCallback)
                        && bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ) == 0)
                    {
                        bridge.StopMoving();
                        return 0;
                    }
                    if (maxSteps > 0 && observedSteps >= maxSteps
                        && (Math.Max(Math.Abs(x - currentX), Math.Abs(y - currentY)) > safeAccuracy
                            || Math.Abs(z - currentZ) > safeAccuracyZ))
                    {
                        bridge.StopMoving();
                        return 0;
                    }
                }
                else if (stopOnStuck && bridge is IApiPathPlanningState planning && planning.IsPathPlanning())
                {
                    // A bounded A* search can span frames without moving. Its
                    // explicit timeout still applies, but it is not a blocked step.
                    lastProgressAt = timeSource.Now;
                }
                else if (stopOnStuck && (timeSource.Now - lastProgressAt).TotalMilliseconds >= 1000d)
                {
                    bridge.StopMoving();
                    return 0;
                }
                lastX = currentX;
                lastY = currentY;
                lastZ = currentZ;
                bridge.Wait(5);
            }

            currentX = bridge.GetX(bridge.Self);
            currentY = bridge.GetY(bridge.Self);
            currentZ = bridge.GetZ(bridge.Self);
            if ((currentX != lastX || currentY != lastY || currentZ != lastZ)
                && !string.IsNullOrWhiteSpace(stepCallback)
                && bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ) == 0)
                return 0;

            return Math.Max(Math.Abs(x - currentX), Math.Abs(y - currentY)) <= safeAccuracy
                && Math.Abs(z - currentZ) <= safeAccuracyZ ? 1 : 0;
        }

        private int CompactNewMoveXY(InjectionValue[] values)
        {
            if (values == null || values.Length < 5 || values.Length > 13)
                throw new NativeSubrutineException("UO.NewMoveXY expects x,y,optimized,accuracy,running[,callback[,timeout[,maxSteps[,maxDistance[,accuracyZ[,avoidMobiles[,openDoors[,stopOnStuck]]]]]]]].");
            string callback = null;
            if (values.Length > 5)
            {
                if (values[5].Kind == InjectionValueKind.String)
                    callback = values[5].String;
                else if (NumberConversions.ToInt(values[5]) != 0)
                    throw new NativeSubrutineException("UO.NewMoveXY callback must be 0/nil or a procedure/function name string.");
            }
            int timeout = values.Length > 6 ? Math.Max(0, NumberConversions.ToInt(values[6])) : 0;
            int maxSteps = values.Length > 7 ? Math.Max(0, NumberConversions.ToInt(values[7])) : 0;
            int maxDistance = values.Length > 8 ? Math.Max(0, NumberConversions.ToInt(values[8])) : 0;
            int accuracyZ = values.Length > 9 ? NumberConversions.ToInt(values[9]) : 255;
            bool? avoidMobiles = values.Length > 10 ? ToBoolean(values[10]) : (bool?)null;
            bool? openDoors = values.Length > 11 ? ToBoolean(values[11]) : (bool?)null;
            bool stopOnStuck = values.Length > 12 && ToBoolean(values[12]);
            return MoveToCanonical(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),
                bridge.GetZ(bridge.Self), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), accuracyZ,
                ToBoolean(values[2]), callback, timeout, maxSteps, maxDistance, avoidMobiles, openDoors, stopOnStuck);
        }

        private int CompactMoveXYZ(InjectionValue[] values)
        {
            if (values == null || values.Length < 6 || values.Length > 10)
                throw new NativeSubrutineException("UO.MoveXYZ expects x,y,z,accuracyXY,accuracyZ,running[,timeout[,maxSteps[,avoidMobiles[,openDoors]]]].");
            int timeout = values.Length > 6 ? Math.Max(0, NumberConversions.ToInt(values[6])) : 0;
            int maxSteps = values.Length > 7 ? Math.Max(0, NumberConversions.ToInt(values[7])) : 0;
            bool? avoidMobiles = values.Length > 8 ? ToBoolean(values[8]) : (bool?)null;
            bool? openDoors = values.Length > 9 ? ToBoolean(values[9]) : (bool?)null;
            return MoveToCanonical(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                NumberConversions.ToInt(values[3]), ToBoolean(values[5]), NumberConversions.ToInt(values[4]), true, null,
                timeout, maxSteps, 0, avoidMobiles, openDoors, false);
        }

        private InjectionValue CompactGetPathArray3D(InjectionValue[] values)
        {
            if (values == null || values.Length < 10 || values.Length > 16)
                throw new NativeSubrutineException("UO.GetPathArray3D expects 10..16 arguments.");
            return BuildPortablePath(
                NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]),
                NumberConversions.ToInt(values[6]), NumberConversions.ToInt(values[7]), NumberConversions.ToInt(values[8]),
                true, ToBoolean(values[9]),
                values.Length > 10 ? Math.Max(0, NumberConversions.ToInt(values[10])) : 0,
                values.Length > 11 ? Math.Max(0, NumberConversions.ToInt(values[11])) : 0,
                values.Length > 12 && ToBoolean(values[12]),
                values.Length > 13 && ToBoolean(values[13]),
                values.Length > 14 && ToBoolean(values[14]),
                values.Length <= 15 || ToBoolean(values[15]));
        }

        private int CompactStepQ(InjectionValue[] values)
        {
            if (values == null || values.Length < 2 || values.Length > 5)
                throw new NativeSubrutineException("UO.StepQ expects direction,run[,timeout[,queue[,waitForAck]]].");
            if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                return -1;
            if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                return -1;

            int direction = NumberConversions.ToInt(values[0]) & 7;
            bool running = ToBoolean(values[1]);
            int timeout = values.Length > 2 ? Math.Max(0, NumberConversions.ToInt(values[2])) : 0;
            bool queue = values.Length <= 3 || ToBoolean(values[3]);
            bool waitForAck = values.Length > 4 && ToBoolean(values[4]);

            state.LastStepUsedDoor = 0;
            if (state.MoveOpenDoor != 0)
            {
                state.LastStepUsedDoor = bridge.TryOpenDoorForStep(direction);
                if (state.LastStepUsedDoor == 0)
                    bridge.OpenDoor();
            }
            if (values.Length <= 2)
                return bridge.StepQueued(direction, running);
            return bridge.StepControlled(direction, running, timeout, queue, waitForAck);
        }

        private InjectionValue BuildPortablePath(int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int map, int accuracy, int accuracyZ = 255, bool optimized = true, bool run = false,
            int maxSteps = 0, int maxDistance = 0, bool avoidMobiles = false, bool avoidStatics = false,
            bool allowDoors = false, bool allowDiagonal = true)
        {
            if (!PortablePathSearch.ValidPoint(startX, startY, startZ)
                || !PortablePathSearch.ValidPoint(finishX, finishY, finishZ) || map < 0 || map > byte.MaxValue)
                return new InjectionValue(Array.Empty<InjectionValue>());
            if (map != bridge.WorldNumber) return new InjectionValue(Array.Empty<InjectionValue>());
            int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
            int safeAccuracyZ = Math.Max(0, Math.Min(255, accuracyZ));
            int requestedDistance = Math.Max(Math.Abs(finishX - startX), Math.Abs(finishY - startY));
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return new InjectionValue(Array.Empty<InjectionValue>());

            HashSet<(int, int)> occupiedByMobiles = avoidMobiles
                ? new HashSet<(int, int)>(bridge.GetMobiles()
                    .Where(id => id != bridge.Self)
                    .Select(id => (bridge.GetX(id), bridge.GetY(id))))
                : null;
            var staticCells = new Dictionary<(int, int), bool>();
            var doorCells = new Dictionary<(int, int, int), bool>();
            Func<int, int, bool> forbidden = null;
            if (state.BadLocations.Count != 0 || state.BadObjects.Count != 0)
            {
                if (bridge is IApiPathQueryScheduler snapshotScheduler)
                    snapshotScheduler.ExecutePathQuerySlice(() => forbidden = ScriptPathObstacles.Create(state, bridge));
                else forbidden = ScriptPathObstacles.Create(state, bridge);
            }

            int? CheckStep(int x, int y, int z, int nextX, int nextY)
            {
                if (forbidden?.Invoke(nextX, nextY) == true
                    || occupiedByMobiles != null && occupiedByMobiles.Contains((nextX, nextY))) return null;
                if (forbidden != null && x != nextX && y != nextY)
                {
                    int blockedSides = (forbidden(x, nextY) ? 1 : 0) + (forbidden(nextX, y) ? 1 : 0);
                    if (blockedSides == 1 && state.MoveThroughCorner == 0
                        || blockedSides == 2 && state.MoveBetweenTwoCorners == 0) return null;
                }
                bool doorAtCell = false;
                if (allowDoors && !doorCells.TryGetValue((nextX, nextY, z), out doorAtCell))
                {
                    doorAtCell = bridge.HasDoorAt(nextX, nextY, z, map) != 0;
                    doorCells[(nextX, nextY, z)] = doorAtCell;
                }
                if (avoidStatics)
                {
                    if (!staticCells.TryGetValue((nextX, nextY), out bool hasStatics))
                    {
                        hasStatics = bridge.GetStaticTiles(nextX, nextY, map).Length > 0;
                        staticCells[(nextX, nextY)] = hasStatics;
                    }
                    if (hasStatics && !doorAtCell) return null;
                }

                int[] step = bridge.CheckWorldStep(x, y, z, nextX, nextY, map);
                if (step.Length == 0 || step[0] == 0)
                {
                    // Preserve the explicit closed-door planning option. This is a
                    // tentative route; the movement command opens and rechecks doors.
                    return doorAtCell ? z : (int?)null;
                }
                return step.Length > 1 ? step[1] : z;
            }

            var points = PortablePathSearch.Find(startX, startY, startZ, finishX, finishY, finishZ,
                safeAccuracy, safeAccuracyZ, maxSteps, allowDiagonal && (optimized || run),
                CheckStep, () => bridge.Wait(0), slice =>
                {
                    if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(slice);
                    else slice();
                });
            return new InjectionValue(points.Select(point => new InjectionValue(new[] {
                new InjectionValue(point.X), new InjectionValue(point.Y), new InjectionValue(point.Z) })).ToArray());
        }

        private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }

        private InjectionValue FindPortableTiles(int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics)
        {
            if ((uint)minX > ushort.MaxValue || (uint)minY > ushort.MaxValue
                || (uint)maxX > ushort.MaxValue || (uint)maxY > ushort.MaxValue
                || (uint)map > byte.MaxValue)
                throw new NativeSubrutineException("Tile coordinates must be 0..65535 and map 0..255.");

            var result = new List<InjectionValue>();
            var wanted = new HashSet<int>(tileTypes ?? Array.Empty<int>());
            int firstX = Math.Min(minX, maxX);
            int lastX = Math.Max(minX, maxX);
            int firstY = Math.Min(minY, maxY);
            int lastY = Math.Max(minY, maxY);
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("Tile search area is limited to 1,000,000 cells per call.");
            if (map != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            int x = firstX, y = firstY;
            bool mapChanged = false;
            void ScanSlice()
            {
                // Read each cell on the game thread, but rendezvous once per
                // bounded group. A map change must never mix facets in one result.
                if (map != bridge.WorldNumber) { mapChanged = true; return; }
                long started = Stopwatch.GetTimestamp();
                for (int cells = 0; x <= lastX && cells < 32; cells++)
                {
                    if (cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000) break;
                    if (!statics)
                    {
                        int[] tile = bridge.GetLandscapeTile(x, y, map);
                        if (tile.Length >= 2 && (wanted.Count == 0 || wanted.Contains(tile[0])))
                            result.Add(new InjectionValue(new[] { new InjectionValue(tile[0]), new InjectionValue(x), new InjectionValue(y), new InjectionValue(tile[1]) }));
                    }
                    else
                    {
                        int[] records = bridge.GetStaticTiles(x, y, map);
                        for (int i = 0; i + 2 < records.Length; i += 3)
                            if (wanted.Count == 0 || wanted.Contains(records[i]))
                                result.Add(new InjectionValue(new[] { new InjectionValue(records[i]), new InjectionValue(x), new InjectionValue(y), new InjectionValue(records[i + 1]), new InjectionValue(records[i + 2]) }));
                    }
                    if (++y > lastY) { y = firstY; x++; }
                }
            }
            while (x <= lastX)
            {
                bridge.Wait(0);
                if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(ScanSlice);
                else ScanSlice();
                if (mapChanged) return new InjectionValue(Array.Empty<InjectionValue>());
            }
            bridge.Wait(0);
            return new InjectionValue(result.ToArray());
        }

        private static int ClampMoveTimer(int value, int standardMinimum) => Math.Max(standardMinimum, Math.Min(2000, value));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die anfängliche Grenze ist beim Aufruf festgelegt, die Abfrage erfolgt etwa alle 25 ms. Die Vorfreude selbst löst die Fertigkeit oder den Gegenstand nicht aus. LineCount nach dem Warten bezieht sich auf die letzte Suche.

Getestetes Fragment C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitJournalLine`.

#### 3. CheckWorldStep

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

In dieser Adaption wird System ohne Berücksichtigung der Groß- und Kleinschreibung durch den Namen des Autors identifiziert. Das Team arbeitet mit der allgemeinen Zeitschrift ClassicUO.

Getestetes Fragment C#:
```csharp
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>
        {
            if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex)
            {
                return new[] { 0, currentZ };
            }

            // Validate before the identity shortcut and before coordinate arithmetic.
            // Otherwise an absent map cell can report success without touching terrain.
            int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize;
            if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue
                || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue
                || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue
                || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2
                || blocks[map, 0] <= 0 || blocks[map, 1] <= 0
                || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1]
                || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1])
                return new[] { 0, currentZ };

            int deltaX = destinationX - currentX;
            int deltaY = destinationY - currentY;
            if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1)
                return new[] { 0, currentZ };

            int dx = Math.Sign(deltaX);
            int dy = Math.Sign(deltaY);
            int direction = dx == 0
                ? (dy < 0 ? 0 : dy > 0 ? 4 : -1)
                : dy == 0
                    ? (dx > 0 ? 2 : 6)
                    : dx > 0
                        ? (dy < 0 ? 1 : 3)
                        : (dy > 0 ? 5 : 7);
            if (direction < 0) return new[] { 1, currentZ };

            Direction actualDirection = (Direction)direction;
            int x = currentX;
            int y = currentY;
            sbyte z = (sbyte)currentZ;
            bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z)
                && x == destinationX && y == destinationY;
            return new[] { passable ? 1 : 0, (int)z };
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CheckWorldStep`.

#### 4. CheckLosCell

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int CheckLosCell(int x, int y, int z, int map, int options) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;

            int algorithm = options & 0xFF;
            if (algorithm < 1 || algorithm > 4)
                algorithm = 3;
            bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0);
            bool allowWindow = algorithm == 4 && (options & 0x400) != 0;

            bool Blocks(StaticTiles data, int tileZ)
            {
                int height = Math.Max(1, (int)data.Height);
                bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2;
                if (!overlapsRay)
                    return false;
                if (data.IsWindow && allowWindow)
                    return false;
                return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot;
            }

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                {
                    if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20)
                        return 0;
                    continue;
                }

                if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z))
                    return 0;
                if (tile is Multi multi && Blocks(multi.ItemData, multi.Z))
                    return 0;
                if (tile is Item item && Blocks(item.ItemData, item.Z))
                    return 0;
            }

            return 1;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CheckLosCell`.

#### 5. IsOnline

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsOnline`.

#### 6. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

#### 7. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

#### 8. GetZ

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetZ`.

#### 9. MoveTo

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int MoveTo(int x, int y, int z, int accuracy, bool running, int staminaThreshold,
            bool openDoor, bool throughCorner, bool throughNpcs, int heuristicMultiplier,
            int turnCost, bool exitOnDisconnect, int accuracyZ = 255, bool optimized = true,
            bool betweenTwoCorners = false) => Invoke(() =>
        {
            if (_world.Player == null) return 0;
            _manager.StopFollowing();
            Pathfinder pathfinder = _world.Player.Pathfinder;
            bool started = pathfinder.WalkTo(
                x,
                y,
                z,
                Math.Clamp(accuracy, 0, 20),
                running,
                Math.Max(0, staminaThreshold),
                openDoor,
                throughCorner,
                throughNpcs,
                Math.Max(1, heuristicMultiplier),
                Math.Max(0, turnCost),
                exitOnDisconnect,
                Math.Clamp(accuracyZ, 0, 255),
                optimized,
                betweenTwoCorners,
                ScriptPathObstacles.Create(_runtime?.State, this), incremental: true);
            if (started)
            {
                _pathCancellation.Unregister();
                long generation = pathfinder.AutoWalkGeneration;
                if (pathfinder.AutoWalking)
                    _pathCancellation = _cancellationToken.Register(() => _manager.ReleaseScriptMovement(pathfinder, generation));
            }
            return started ? 1 : 0;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MoveTo`.

#### 10. Move

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int Move() => IsMoving();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Move`.

#### 11. StopMoving

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StopMoving`.

#### 12. InvokeStepCallback

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int InvokeStepCallback(string callbackName, int x, int y, int z)
        {
            if (string.IsNullOrWhiteSpace(callbackName) || _runtime == null)
                return 1;

            InjectionValue result = _runtime.CallSubrutineValues(
                callbackName.Trim(),
                new InjectionValue(x),
                new InjectionValue(y),
                new InjectionValue(z));
            return result.Kind == InjectionValueKind.Unit || NumberConversions.ToInt(result) != 0 ? 1 : 0;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `InvokeStepCallback`.

#### 13. Wait

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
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

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Wait`.

#### 14. TryOpenDoorForStep

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int TryOpenDoorForStep(int direction) => Invoke(() =>
        {
            if (_world.Player == null || direction < 0 || direction > 7)
                return 0;
            return _world.Player.TryOpenDoor((Direction)direction, true) ? 1 : 0;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `TryOpenDoorForStep`.

#### 15. OpenDoor

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `OpenDoor`.

#### 16. StepQueued

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int StepQueued(int direction, bool running)
        {
            int result = QueueStep(direction, running, false);
            return result == STEP_QUEUE_OVERFLOW ? STEP_QUEUE_GENERAL_ERROR : result;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StepQueued`.

#### 17. StepControlled

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int StepControlled(int direction, bool running, int timeoutMs, bool queue, bool waitForAck)
        {
            int timeout = Math.Max(0, timeoutMs);
            long deadline = Environment.TickCount64 + timeout;
            int result;
            do
            {
                result = QueueStep(direction, running, !queue);
                if (result != STEP_QUEUE_OVERFLOW || timeout <= 0 || Environment.TickCount64 >= deadline)
                    break;
                Wait(5);
            }
            while (true);

            if (result == STEP_QUEUE_OVERFLOW)
                return STEP_QUEUE_GENERAL_ERROR;
            if (!waitForAck || result < 0 || result == STEP_QUEUE_TURN_ONLY)
                return result;

            int sequence = result & 0xFF;
            WalkerManager walker = Invoke(() => _world.Player?.Walker);
            if (walker == null)
                return STEP_QUEUE_GENERAL_ERROR;
            long ackDeadline = timeout > 0 ? Environment.TickCount64 + timeout : Environment.TickCount64 + STEP_ACK_TIMEOUT_MS;
            while (Environment.TickCount64 < ackDeadline)
            {
                if (!NetClient.Socket.IsConnected)
                    return STEP_QUEUE_GENERAL_ERROR;
                if (walker.GetDenyGeneration((byte)sequence) != _queuedStepDenyGeneration)
                    return 5;
                if (walker.GetConfirmGeneration((byte)sequence) != _queuedStepConfirmGeneration)
                    return 7;
                Wait(5);
            }
            return 4;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StepControlled`.

#### 18. GetMobiles

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMobiles`.

#### 19. HasDoorAt

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int HasDoorAt(int x, int y, int z, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (Math.Abs(tile.Z - z) > 20)
                    continue;

                bool isDoor = false;
                if (tile is Static staticTile)
                    isDoor = staticTile.ItemData.IsDoor;
                else if (tile is Multi multiTile)
                    isDoor = multiTile.ItemData.IsDoor;
                else if (tile is Item itemTile)
                    isDoor = itemTile.ItemData.IsDoor;

                if (isDoor)
                    return 1;
            }
            return 0;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `HasDoorAt`.

#### 20. GetStaticTiles

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetStaticTiles`.

#### 21. GetTileFlags

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileFlags`.

#### 22. GetTileDataName

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileDataName`.

#### 23. GetTileDataProperties

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTileDataProperties`.

#### 24. GetLandscapeTile

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLandscapeTile`.

#### 25. InJournalSystemBetweenTimes

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `InJournalSystemBetweenTimes`.

#### 26. InJournalBetweenTimes

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `InJournalBetweenTimes`.

Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Dies ist kein Index oder eine Größe. Boolesche Werte können im Skript auch als 1/0 erscheinen.


## Beispiele

### Warten auf gespeichertes Tag

```vb
# Warten auf gespeichertes Tag
#
# Warten auf eine passende Nachricht mit dem Autorennamen System.
#
# Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Das ist nicht der Fall
# Index und nicht Menge. Boolesche Werte können im Skript auch als 1/0 erscheinen.

SUB Main()
    # started – Grenze vor dem Warten. 3000 – maximale Wartezeit in Millisekunden. Die Vorlage enthält zwei
    # Ergebnis.
    # FALSE – Text in diesem Zeitraum nicht gefunden; Der Server hätte eine andere Formulierung verwenden können.

    VAR started = Now()
    VAR found = UO.WaitJournalLineSystem(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- started – Grenze vor dem Warten. 3000 – maximale Wartezeit in Millisekunden. Das Muster enthält zwei Ergebnisse.
- FALSE – Text in diesem Zeitraum nicht gefunden; Der Server hätte eine andere Formulierung verwenden können.

### Ein kurzer Check vom Beginn der Ausführung an

```vb
# Ein kurzer Check vom Beginn der Ausführung an
#
# Warten auf eine passende Nachricht mit dem Autorennamen System.
#
# Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Das ist nicht der Fall
# Index und nicht Menge. Boolesche Werte können im Skript auch als 1/0 erscheinen.

SUB Main()
    # 0 ist der Beginn von runtime, nicht das Timeout. 100 – Zeitüberschreitung.
    # Die gefundene Zeile befindet sich möglicherweise bereits vor dem Anruf im Protokoll.

    IF UO.WaitJournalLineSystem(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist der Beginn von runtime, nicht das Timeout. 100 – Zeitüberschreitung.
- Die gefundene Zeile befindet sich möglicherweise bereits vor dem Anruf im Protokoll.

### Kalendergrenze der ausgewählten Zeile

```vb
# Kalendergrenze der ausgewählten Zeile
#
# Warten auf eine passende Nachricht mit dem Autorennamen System.
#
# Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Das ist nicht der Fall
# Index und nicht Menge. Boolesche Werte können im Skript auch als 1/0 erscheinen.

SUB Main()
    # stamp speichert Decimal LineTime ohne CInt/STR: Dies ist ein Kalenderdatum, nicht Now(). 1500 —
    # Millisekunden Wartezeit.
    # Der Rand ist aktiviert. Die ausgewählte Zeichenfolge selbst kann geeignet sein, wenn sie response enthält.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLineSystem(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- stamp speichert Decimal LineTime ohne CInt/STR: Dies ist ein Kalenderdatum, nicht Now(). 1500 – Millisekunden warten.
- Der Rand ist aktiviert. Die ausgewählte Zeichenfolge selbst kann geeignet sein, wenn sie response enthält.

---

[ru](API-UO-WaitJournalLineSystem) · [en](API-UO-WaitJournalLineSystem-en) · [uk](API-UO-WaitJournalLineSystem-uk) · [de](API-UO-WaitJournalLineSystem-de) · [fr](API-UO-WaitJournalLineSystem-fr) · [it](API-UO-WaitJournalLineSystem-it) · [es](API-UO-WaitJournalLineSystem-es) · [zh-tw](API-UO-WaitJournalLineSystem-zh-tw) · [ja](API-UO-WaitJournalLineSystem-ja) · [ko](API-UO-WaitJournalLineSystem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
