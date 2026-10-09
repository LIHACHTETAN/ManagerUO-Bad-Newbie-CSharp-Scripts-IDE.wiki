# UO.AddFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル図を ClassicUO 世界地図に追加し、その識別子を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。

## 正確な構文

```text
UO.AddFigure(Figure:Any) -> Any
```

## パラメーター

- `Figure` — 配列 Basic または `TMapFigure` に変換される互換性のある文字列。

## 戻り値

`Integer` — 追加された数値の正の ID。図データが正しくない場合、またはカードが追加を拒否した場合は、`0` が返されます。受信したIDを`UO.UpdateFigure`または`UO.RemoveFigure`に転送します。

## 動作

- `WorldMapGump` のローカル図を作成します。線、楕円、長方形、方向矢印、テキストがサポートされています。 `fcWorld` 座標はマップの変換と縮尺に従います。 `fcScreen` はマップ ウィンドウを基準にして測定されます。選択したfacetの形状が表示されます。

配列形式: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`。 `kind`: `0` 線、`1` 楕円、`2` 長方形、`3` 方向矢印、`4` テキスト。 `coord`: `0` world、`1` screen。 `color` は、Delphi `TColor` (`0x00BBGGRR`) のバイトオーダーを使用します。ワールド座標と `x2=0,y2=0` を含む矢印の場合、開始点は現在のキャラクターです。従来の `brushColor` および `brushStyle` は互換性のために受け入れられます。視覚的なシェーディングは、Delphi との完全な一致を保証するものではありません。

Figure は、削除またはパージされるか、プロセスが終了するまで、クライアント コレクションに残ります。 facet を変更すると、別の facet に属する図形のみが非表示になります。
- 少なくとも 9 フィールドが受け入れられます。 worldNum がない場合は、現在のカードが使用されます。 text がない場合は、空の文字列が取得されます。 kind は、0..4、coord ～ 0..1 に限定されます。他の値は 0 になります。負の worldNum を指定すると、任意の facet にマッピングできます。カウンタ ID は SetYokoMapFigure をチェックする前にインクリメントされるため、拒否された部分は ID にギャップを残す可能性があります。 WorldMapGump 静的コレクションが進行中です。 1 つの manager の通常のスクリプトは、共通の persistent runtime state を使用します。
- brushColor と brushStyle はエントリに保存されますが、現在の renderer はそれらを使用しません。線と長方形は輪郭として描画されます。楕円は 32 セグメントで構成されます。署名 text は、kind=4 に対してのみ描画されます。他のkindでは表示されません。 color は、COLORREF 0x00BBGGRR の形式で輪郭を指定します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ローカル図を ClassicUO 世界地図に追加し、その ID を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。この段階で、`SetMapFigure` が呼び出されます。 `NextMapFigureId`、`MapFigures`のステータスを読み取りまたは変更します。 `WorldMapGump` のローカル図を作成します。線、楕円、長方形、方向矢印、テキストがサポートされています。 `fcWorld` 座標はマップの変換と縮尺に従います。 `fcScreen` はマップ ウィンドウを基準にして測定されます。選択したfacetの形状が表示されます。

配列形式: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`。 `kind`: `0` 線、`1` 楕円、`2` 長方形、`3` 方向矢印、`4` テキスト。 `coord`: `0` world、`1` screen。 `color` は、Delphi `TColor` (`0x00BBGGRR`) のバイトオーダーを使用します。ワールド座標と `x2=0,y2=0` を含む矢印の場合、開始点は現在のキャラクターです。従来の `brushColor` および `brushStyle` は互換性のために受け入れられます。視覚的なシェーディングは、Delphi との完全な一致を保証するものではありません。

Figure は、削除またはパージされるか、プロセスが終了するまで、クライアント コレクションに残ります。 facet を変更すると、別の facet に属する図形のみが非表示になります。

```csharp
case "addfigure":
                {
                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))
                        return InjectionValue.Zero;
                    int id = state.NextMapFigureId++;
                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)
                        return InjectionValue.Zero;
                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);
                    return new InjectionValue(id);
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

`TryMapFigureArg` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
bool TryMapFigureArg(int index, out int[] fields, out string figureText)
            {
                fields = Array.Empty<int>();
                figureText = string.Empty;
                if (index >= arguments.Length)
                    return false;

                InjectionValue value = arguments[index];
                InjectionValue[] parts;
                if (value.Kind == InjectionValueKind.Array)
                {
                    parts = value.Array ?? Array.Empty<InjectionValue>();
                }
                else if (value.Kind == InjectionValueKind.String)
                {
                    string[] raw = (value.String ?? string.Empty).Split('|');
                    parts = raw.Select(part => new InjectionValue(part)).ToArray();
                }
                else
                {
                    return false;
                }

                // Basic TMapFigure adaptation:
                // [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]
                if (parts.Length < 9)
                    return false;

                fields = new int[10];
                for (int i = 0; i < 9; i++)
                {
                    if (parts[i].Kind == InjectionValueKind.String)
                    {
                        if (!NumberConversions.TryStr2Int(parts[i].String, out fields[i]))
                            return false;
                    }
                    else
                    {
                        fields[i] = NumberConversions.ToInt(parts[i]);
                    }
                }

                fields[9] = bridge.WorldNumber;
                if (parts.Length > 9)
                {
                    if (parts[9].Kind == InjectionValueKind.String)
                    {
                        if (!NumberConversions.TryStr2Int(parts[9].String, out fields[9]))
                            return false;
                    }
                    else
                    {
                        fields[9] = NumberConversions.ToInt(parts[9]);
                    }
                }

                if (parts.Length > 10)
                    figureText = parts[10].ToString();
                return true;
            }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TryMapFigureArg`.

#### 3. SerializeMapFigure

`SerializeMapFigure` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
string SerializeMapFigure(int[] fields, string figureText)
                => string.Join("|", fields.Select(value => value.ToString(CultureInfo.InvariantCulture))) + "|" + (figureText ?? string.Empty);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SerializeMapFigure`.

#### 4. SetMapFigure

`SetMapFigure` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)
            => Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetMapFigure`.

#### 5. SetYokoMapFigure

少なくとも 9 フィールドが受け入れられます。 worldNum がない場合は、現在のカードが使用されます。 text がない場合は、空の文字列が取得されます。 kind は、0..4、coord ～ 0..1 に限定されます。他の値は 0 になります。負の worldNum を指定すると、任意の facet にマッピングできます。カウンタ ID は SetYokoMapFigure をチェックする前にインクリメントされるため、拒否された部分は ID にギャップを残す可能性があります。 WorldMapGump 静的コレクションが進行中です。 1 つの manager の通常のスクリプトは、共通の persistent runtime state を使用します。

```csharp
internal static int SetYokoMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)
        {
            if (figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1)
                return 0;

            _yokoMapFigures[figureId] = new YokoMapFigure
            {
                Id = figureId,
                Kind = kind,
                Coord = coord,
                X1 = x1,
                Y1 = y1,
                X2 = x2,
                Y2 = y2,
                BrushColor = brushColor,
                BrushStyle = brushStyle,
                Color = color,
                WorldNum = worldNum,
                Text = text ?? string.Empty
            };
            return 1;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 機能 `SetYokoMapFigure`.

#### 6. DrawYokoMapFigures

brushColor と brushStyle はエントリに保存されますが、現在の renderer はそれらを使用しません。線と長方形は輪郭として描画されます。楕円は 32 セグメントで構成されます。署名 text は、kind=4 に対してのみ描画されます。他のkindでは表示されません。 color は、COLORREF 0x00BBGGRR の形式で輪郭を指定します。

```csharp
private void DrawYokoMapFigures(UltimaBatcher2D batcher, int x, int y, int width, int height, float zoom, float layerDepth)
        {
            if (_yokoMapFigures.Count == 0)
                return;

            Vector3 hueVector = ShaderHueTranslator.GetHueVector(0);
            foreach (YokoMapFigure figure in _yokoMapFigures.Values.ToArray())
            {
                if (figure.WorldNum >= 0 && figure.WorldNum != _map.Index)
                    continue;

                Vector2 ToPoint(int px, int py) => figure.Coord == 0
                    ? WorldPointToGumpPoint(px, py, x, y, width, height, zoom)
                    : new Vector2(x + px, y + py);

                Color lineColor = YokoFigureColor(figure.Color);
                Texture2D lineTexture = SolidColorTextureCache.GetTexture(lineColor);
                Vector2 p1 = ToPoint(figure.X1, figure.Y1);
                Vector2 p2 = ToPoint(figure.X2, figure.Y2);

                switch (figure.Kind)
                {
                    case 0: // fkLine
                        batcher.DrawLine(lineTexture, p1, p2, hueVector, 1, layerDepth);
                        break;
                    case 1: // fkEllipse
                    {
                        const int segments = 32;
                        double cx = (figure.X1 + figure.X2) / 2.0;
                        double cy = (figure.Y1 + figure.Y2) / 2.0;
                        double rx = Math.Abs(figure.X2 - figure.X1) / 2.0;
                        double ry = Math.Abs(figure.Y2 - figure.Y1) / 2.0;
                        Vector2 previous = ToPoint((int)Math.Round(cx + rx), (int)Math.Round(cy));
                        for (int i = 1; i <= segments; i++)
                        {
                            double a = Math.PI * 2.0 * i / segments;
                            Vector2 current = ToPoint((int)Math.Round(cx + Math.Cos(a) * rx), (int)Math.Round(cy + Math.Sin(a) * ry));
                            batcher.DrawLine(lineTexture, previous, current, hueVector, 1, layerDepth);
                            previous = current;
                        }
                        break;
                    }
                    case 2: // fkRectangle
                    {
                        Vector2 a = ToPoint(figure.X1, figure.Y1);
                        Vector2 b = ToPoint(figure.X2, figure.Y1);
                        Vector2 c = ToPoint(figure.X2, figure.Y2);
                        Vector2 d = ToPoint(figure.X1, figure.Y2);
                        batcher.DrawLine(lineTexture, a, b, hueVector, 1, layerDepth);
                        batcher.DrawLine(lineTexture, b, c, hueVector, 1, layerDepth);
                        batcher.DrawLine(lineTexture, c, d, hueVector, 1, layerDepth);
                        batcher.DrawLine(lineTexture, d, a, hueVector, 1, layerDepth);
                        break;
                    }
                    case 3: // fkDirection
                    {
                        Vector2 start;
                        Vector2 end;
                        if (figure.Coord == 0 && figure.X2 == 0 && figure.Y2 == 0 && World.Player != null)
                        {
                            start = ToPoint(World.Player.X, World.Player.Y);
                            end = p1;
                        }
                        else
                        {
                            start = p1;
                            end = p2;
                        }
                        batcher.DrawLine(lineTexture, start, end, hueVector, 1, layerDepth);
                        Vector2 delta = start - end;
                        if (delta.LengthSquared() > 0.001f)
                        {
                            delta.Normalize();
                            Vector2 normal = new Vector2(-delta.Y, delta.X);
                            const float arrow = 8f;
                            batcher.DrawLine(lineTexture, end, end + delta * arrow + normal * (arrow * 0.5f), hueVector, 1, layerDepth);
                            batcher.DrawLine(lineTexture, end, end + delta * arrow - normal * (arrow * 0.5f), hueVector, 1, layerDepth);
                        }
                        break;
                    }
                    case 4: // fkText
                        if (!string.IsNullOrEmpty(figure.Text))
                            batcher.DrawString(_markerFont, figure.Text, (int)p1.X, (int)p1.Y, hueVector, layerDepth);
                        break;
                }

                if (figure.Kind != 4 && !string.IsNullOrEmpty(figure.Text))
                    batcher.DrawString(_markerFont, figure.Text, (int)p1.X + 3, (int)p1.Y + 3, hueVector, layerDepth);
            }
        }

        private bool DrawMarker
        (
            UltimaBatcher2D batcher,
            WMapMarker marker,
            int x,
            int y,
            int width,
            int height,
            float zoom,
            float layerDepth
        )
        {
            if (marker.MapId != _map.Index)
            {
                return false;
            }

            if (_zoomIndex < marker.ZoomIndex && marker.Color == Color.Transparent)
            {
                return false;
            }

            Vector3 hueVector = ShaderHueTranslator.GetHueVector(0);

            int sx = marker.X - _center.X;
            int sy = marker.Y - _center.Y;

            Point rot = RotatePoint
            (
                sx,
                sy,
                zoom,
                1,
                _flipMap ? 45f : 0f
            );

            rot.X += x + width;
            rot.Y += y + height;

            const int DOT_SIZE = 4;
            const int DOT_SIZE_HALF = DOT_SIZE >> 1;

            if (rot.X < x || rot.X > x + Width - 8 - DOT_SIZE || rot.Y < y || rot.Y > y + Height - 8 - DOT_SIZE)
            {
                return false;
            }

            bool showMarkerName = _showMarkerNames && !string.IsNullOrEmpty(marker.Name) && _zoomIndex > 5;
            bool drawSingleName = false;

            if (_zoomIndex < marker.ZoomIndex || !_showMarkerIcons || marker.MarkerIcon == null)
            {
                batcher.Draw
                (
                    SolidColorTextureCache.GetTexture(marker.Color),
                    new Rectangle
                    (
                        rot.X - DOT_SIZE_HALF,
                        rot.Y - DOT_SIZE_HALF,
                        DOT_SIZE,
                        DOT_SIZE
                    ),
                    hueVector,
                    layerDepth
                );

                if (Mouse.Position.X >= rot.X - DOT_SIZE && Mouse.Position.X <= rot.X + DOT_SIZE_HALF &&
                    Mouse.Position.Y >= rot.Y - DOT_SIZE && Mouse.Position.Y <= rot.Y + DOT_SIZE_HALF)
                {
                    drawSingleName = true;
                }
            }
            else
            {
                batcher.Draw(marker.MarkerIcon, new Vector2(rot.X - (marker.MarkerIcon.Width >> 1), rot.Y - (marker.MarkerIcon.Height >> 1)), hueVector, layerDepth);

                if (!showMarkerName)
                {
                    if (Mouse.Position.X >= rot.X - (marker.MarkerIcon.Width >> 1) &&
                        Mouse.Position.X <= rot.X + (marker.MarkerIcon.Width >> 1) &&
                        Mouse.Position.Y >= rot.Y - (marker.MarkerIcon.Height >> 1) &&
                        Mouse.Position.Y <= rot.Y + (marker.MarkerIcon.Height >> 1))
                    {
                        drawSingleName = true;
                    }
                }
            }

            if (showMarkerName)
            {
                DrawMarkerString(batcher, marker, x, y, width, height, layerDepth);

                drawSingleName = false;
            }

            return drawSingleName;
        }

        private void DrawMarkerString(UltimaBatcher2D batcher, WMapMarker marker, int x, int y, int width, int height, float layerDepth)
        {
            int sx = marker.X - _center.X;
            int sy = marker.Y - _center.Y;

            Point rot = RotatePoint
            (
                sx,
                sy,
                Zoom,
                1,
                _flipMap ? 45f : 0f
            );

            rot.X += x + width;
            rot.Y += y + height;

            Vector2 size = _markerFont.MeasureString(marker.Name);

            if (rot.X + size.X / 2 > x + Width - 8)
            {
                rot.X = x + Width - 8 - (int)(size.X / 2);
            }
            else if (rot.X - size.X / 2 < x)
            {
                rot.X = x + (int)(size.X / 2);
            }

            if (rot.Y + size.Y > y + Height)
            {
                rot.Y = y + Height - (int)size.Y;
            }
            else if (rot.Y - size.Y < y)
            {
                rot.Y = y + (int)size.Y;
            }

            int xx = (int)(rot.X - size.X / 2);
            int yy = (int)(rot.Y - size.Y - 5);

            Vector3 hueVector = new Vector3(0f, 1f, 0.5f);

            batcher.Draw
            (
                SolidColorTextureCache.GetTexture(Color.Black),
                new Rectangle
                (
                    xx - 2,
                    yy - 2,
                    (int) (size.X + 4),
                    (int) (size.Y + 4)
                ),
                hueVector,
                layerDepth
            );

            hueVector = new Vector3(0f, 1f, 1f);

            batcher.DrawString
            (
                _markerFont,
                marker.Name,
                xx + 1,
                yy + 1,
                hueVector,
                layerDepth
            );

            hueVector = ShaderHueTranslator.GetHueVector(0);

            batcher.DrawString
            (
                _markerFont,
                marker.Name,
                xx,
                yy,
                hueVector,
                layerDepth
            );
        }

        private void DrawMulti
        (
            UltimaBatcher2D batcher,
            House house,
            int multiX,
            int multiY,
            int x,
            int y,
            int width,
            int height,
            float zoom,
            float layerDepth
        )
        {
            int sx = multiX - _center.X;
            int sy = multiY - _center.Y;
            int sW = Math.Abs(house.Bounds.Width - house.Bounds.X);
            int sH = Math.Abs(house.Bounds.Height - house.Bounds.Y);

            Point rot = RotatePoint
            (
                sx,
                sy,
                zoom,
                1,
                _flipMap ? 45f : 0f
            );


            rot.X += x + width;
            rot.Y += y + height;

            const int DOT_SIZE = 4;

            if (rot.X < x || rot.X > x + Width - 8 - DOT_SIZE || rot.Y < y || rot.Y > y + Height - 8 - DOT_SIZE)
            {
                return;
            }

            Vector3 hueVector = ShaderHueTranslator.GetHueVector(0);

            Texture2D texture = SolidColorTextureCache.GetTexture(Color.DarkGray);

            batcher.Draw
            (
                texture,
                new Rectangle
                (
                    rot.X,
                    rot.Y,
                    (int)(sW * zoom),
                    (int)(sH * zoom)
                ),
                null,
                hueVector,
                _flipMap ? Microsoft.Xna.Framework.MathHelper.ToRadians(45) : 0,
                new Vector2(0.5f, 0.5f),
                SpriteEffects.None,
                layerDepth
            );
        }

        private Vector2 WorldPointToGumpPoint(int wpx, int wpy, int x, int y, int width, int height, float zoom)
        {
            int sx = wpx - _center.X;
            int sy = wpy - _center.Y;

            Point rot = RotatePoint
            (
                sx,
                sy,
                zoom,
                1,
                _flipMap ? 45f : 0f
            );

            /* N.B. You don't want AdjustPosition() here if you want to draw rects
             * that extend beyond the gump's viewport without distoring them. */

            rot.X += x + width;
            rot.Y += y + height;

            return new Vector2(rot.X, rot.Y);
        }

        private void DrawZone
        (
            UltimaBatcher2D batcher,
            Zone zone,
            int x,
            int y,
            int width,
            int height,
            float zoom,
            float layerDepth
        )
        {
            Vector3 hueVector = ShaderHueTranslator.GetHueVector(0);
            Texture2D texture = SolidColorTextureCache.GetTexture(zone.Color);

            for (int i = 0, j = 1; i < zone.Vertices.Count; i++, j++)
            {
                if (j >= zone.Vertices.Count) j = 0;

                Vector2 start = WorldPointToGumpPoint(zone.Vertices[i].X, zone.Vertices[i].Y, x, y, width, height, zoom);
                Vector2 end = WorldPointToGumpPoint(zone.Vertices[j].X, zone.Vertices[j].Y, x, y, width, height, zoom);

                batcher.DrawLine(texture, start, end, hueVector, 1, layerDepth);
            }
        }

        private void DrawGrid
        (
            UltimaBatcher2D batcher,
            Rectangle srcRect,
            int x,
            int y,
            int width,
            int height,
            float zoom,
            float layerDepth
        )
        {
            const int GRID_SKIP = 8;
            Vector3 hueVector = ShaderHueTranslator.GetHueVector(0);
            Texture2D colorTexture = SolidColorTextureCache.GetTexture(_semiTransparentWhiteForGrid);

            batcher.SetBlendState(BlendState.Additive);

            for (int worldY = (srcRect.Y / GRID_SKIP) * GRID_SKIP; worldY < srcRect.Y + srcRect.Height; worldY += GRID_SKIP)
            {
                Vector2 start = WorldPointToGumpPoint(srcRect.X, worldY, x, y, width, height, zoom);
                Vector2 end = WorldPointToGumpPoint(srcRect.X + srcRect.Width, worldY, x, y, width, height, zoom);

                batcher.DrawLine(colorTexture, start, end, hueVector, 1, layerDepth);
            }

            for (int worldX = (srcRect.X / GRID_SKIP) * GRID_SKIP; worldX < srcRect.X + srcRect.Width; worldX += GRID_SKIP)
            {
                Vector2 start = WorldPointToGumpPoint(worldX, srcRect.Y, x, y, width, height, zoom);
                Vector2 end = WorldPointToGumpPoint(worldX, srcRect.Y + srcRect.Height, x, y, width, height, zoom);

                batcher.DrawLine(colorTexture, start, end, hueVector, 1, layerDepth);
            }

            batcher.SetBlendState(null);
        }

        private void DrawWMEntity
        (
            UltimaBatcher2D batcher,
            WMapEntity entity,
            int x,
            int y,
            int width,
            int height,
            float zoom,
            float layerDepth
        )
        {
            Vector3 hueVector = ShaderHueTranslator.GetHueVector(0);

            ushort uohue;
            Color color;

            if (entity.IsGuild)
            {
                uohue = 0x0044;
                color = Color.LimeGreen;
            }
            else
            {
                uohue = 0x0034;
                color = Color.Yellow;
            }

            if (entity.Map != _map.Index)
            {
                uohue = 992;
                color = Color.DarkGray;
            }

            int sx = entity.X - _center.X;
            int sy = entity.Y - _center.Y;

            Point rot = RotatePoint
            (
                sx,
                sy,
                zoom,
                1,
                _flipMap ? 45f : 0f
            );

            AdjustPosition
            (
                rot.X,
                rot.Y,
                width - 4,
                height - 4,
                out rot.X,
                out rot.Y
            );

            rot.X += x + width;
            rot.Y += y + height;

            const int DOT_SIZE = 4;
            const int DOT_SIZE_HALF = DOT_SIZE >> 1;

            if (rot.X < x)
            {
                rot.X = x;
            }

            if (rot.X > x + Width - 8 - DOT_SIZE)
            {
                rot.X = x + Width - 8 - DOT_SIZE;
            }

            if (rot.Y < y)
            {
                rot.Y = y;
            }

            if (rot.Y > y + Height - 8 - DOT_SIZE)
            {
                rot.Y = y + Height - 8 - DOT_SIZE;
            }

            batcher.Draw
            (
                SolidColorTextureCache.GetTexture(color),
                new Rectangle
                (
                    rot.X - DOT_SIZE_HALF,
                    rot.Y - DOT_SIZE_HALF,
                    DOT_SIZE,
                    DOT_SIZE
                ),
                hueVector,
                layerDepth
            );

            if (_showGroupName)
            {
                string name = entity.Name ?? ResGumps.OutOfRange;
                Vector2 size = Fonts.Regular.MeasureString(entity.Name ?? name);

                if (rot.X + size.X / 2 > x + Width - 8)
                {
                    rot.X = x + Width - 8 - (int) (size.X / 2);
                }
                else if (rot.X - size.X / 2 < x)
                {
                    rot.X = x + (int) (size.X / 2);
                }

                if (rot.Y + size.Y > y + Height)
                {
                    rot.Y = y + Height - (int) size.Y;
                }
                else if (rot.Y - size.Y < y)
                {
                    rot.Y = y + (int) size.Y;
                }

                int xx = (int) (rot.X - size.X / 2);
                int yy = (int) (rot.Y - size.Y);

                hueVector.X = 0;
                hueVector.Y = 1;

                batcher.DrawString
                (
                    Fonts.Regular,
                    name,
                    xx + 1,
                    yy + 1,
                    hueVector,
                    layerDepth
                );

                hueVector = new Vector3(uohue, 1f, 1f);

                batcher.DrawString
                (
                    Fonts.Regular,
                    name,
                    xx,
                    yy,
                    hueVector,
                    layerDepth
                );
            }

            if (_showGroupBar)
            {
                rot.Y += DOT_SIZE + 1;
                DrawHpBar(batcher, rot.X, rot.Y, entity.HP, layerDepth);
            }
        }

        private void DrawHpBar(UltimaBatcher2D batcher, int x, int y, int hp, float layerDepth)
        {
            Vector3 hueVector = ShaderHueTranslator.GetHueVector(0);

            const int BAR_MAX_WIDTH = 25;
            const int BAR_MAX_WIDTH_HALF = BAR_MAX_WIDTH / 2;

            const int BAR_MAX_HEIGHT = 3;
            const int BAR_MAX_HEIGHT_HALF = BAR_MAX_HEIGHT / 2;


            batcher.Draw
            (
                SolidColorTextureCache.GetTexture(Color.Black),
                new Rectangle
                (
                    x - BAR_MAX_WIDTH_HALF - 1,
                    y - BAR_MAX_HEIGHT_HALF - 1,
                    BAR_MAX_WIDTH + 2,
                    BAR_MAX_HEIGHT + 2
                ),
                hueVector,
                layerDepth
            );

            batcher.Draw
            (
                SolidColorTextureCache.GetTexture(Color.Red),
                new Rectangle
                (
                    x - BAR_MAX_WIDTH_HALF,
                    y - BAR_MAX_HEIGHT_HALF,
                    BAR_MAX_WIDTH,
                    BAR_MAX_HEIGHT
                ),
                hueVector,
                layerDepth
            );

            int max = 100;
            int current = hp;

            if (max > 0)
            {
                max = current * 100 / max;

                if (max > 100)
                {
                    max = 100;
                }

                if (max > 1)
                {
                    max = BAR_MAX_WIDTH * max / 100;
                }
            }

            batcher.Draw
            (
                SolidColorTextureCache.GetTexture(Color.CornflowerBlue),
                new Rectangle
                (
                    x - BAR_MAX_WIDTH_HALF,
                    y - BAR_MAX_HEIGHT_HALF,
                    max,
                    BAR_MAX_HEIGHT
                ),
                hueVector,
                layerDepth
            );
        }

        #endregion

        #region I/O

        protected override void OnMouseUp(int x, int y, MouseButtonType button)
        {
            var allowTarget = _allowPositionalTarget && World.TargetManager.IsTargeting && World.TargetManager.TargetingState == CursorTarget.Position;
            if (allowTarget && button == MouseButtonType.Left)
            {
                HandlePositionTarget();
            }

            if (button == MouseButtonType.Left && !Keyboard.Alt)
            {
                _isScrolling = false;
                CanMove = true;
            }

            if (button == MouseButtonType.Left || button == MouseButtonType.Middle)
            {
                _lastScroll.X = _center.X;
                _lastScroll.Y = _center.Y;
            }

            Client.Game.UO.GameCursor.IsDraggingCursorForced = false;

            base.OnMouseUp(x, y, button);
        }

        protected override void OnMouseDown(int x, int y, MouseButtonType button)
        {
            if (!Client.UO.World.ItemHold.Enabled)
            {
                if (button == MouseButtonType.Left && (Keyboard.Alt || _freeView) || button == MouseButtonType.Middle)
                {
                    if (x > 4 && x < Width - 8 && y > 4 && y < Height - 8)
                    {
                        if (button == MouseButtonType.Middle)
                        {
                            FreeView = true;
                        }

                        _lastScroll.X = _center.X;
                        _lastScroll.Y = _center.Y;
                        _isScrolling = true;
                        CanMove = false;

                        Client.Game.UO.GameCursor.IsDraggingCursorForced = true;
                    }
                }

                if (button == MouseButtonType.Left && Keyboard.Ctrl)
                {
                    CanvasToWorld(x, y, out _mouseCenter.X, out _mouseCenter.Y);

                    // Check if file is loaded and contain markers
                    var userFile = _markerFiles.Where(f => f.Name == USER_MARKERS_FILE).FirstOrDefault();

                    if (userFile == null)
                    {
                        return;
                    }

                    UserMarkersGump existingGump = UIManager.GetGump<UserMarkersGump>();

                    existingGump?.Dispose();
                    UIManager.Add(new UserMarkersGump(World, _mouseCenter.X, _mouseCenter.Y, userFile.Markers));
                }
            }

            base.OnMouseDown(x, y, button);
        }

        protected override void OnMouseOver(int x, int y)
        {
            _lastMousePosition = new Point(x, y);

            Point offset = Mouse.LButtonPressed ? Mouse.LDragOffset : Mouse.MButtonPressed ? Mouse.MDragOffset : Point.Zero;

            if (_isScrolling && offset != Point.Zero)
            {
                _scroll.X = _scroll.Y = 0;

                if (Mouse.LButtonPressed)
                {
                    _scroll.X = x - (Mouse.LClickPosition.X - X);
                    _scroll.Y = y - (Mouse.LClickPosition.Y - Y);
                }
                else if (Mouse.MButtonPressed)
                {
                    _scroll.X = x - (Mouse.MClickPosition.X - X);
                    _scroll.Y = y - (Mouse.MClickPosition.Y - Y);
                }

                if (_scroll == Point.Zero)
                {
                    return;
                }

                _scroll = RotatePoint
                (
                    _scroll.X,
                    _scroll.Y,
                    1f / Zoom,
                    -1,
                    _flipMap ? 45f : 0f
                );

                _center.X = _lastScroll.X - _scroll.X;
                _center.Y = _lastScroll.Y - _scroll.Y;

                if (_center.X < 0)
                {
                    _center.X = 0;
                }

                if (_center.Y < 0)
                {
                    _center.Y = 0;
                }

                if (_center.X > Client.UO.FileManager.Maps.MapsDefaultSize[_map.Index, 0])
                {
                    _center.X = Client.UO.FileManager.Maps.MapsDefaultSize[_map.Index, 0];
                }

                if (_center.Y > Client.UO.FileManager.Maps.MapsDefaultSize[_map.Index, 1])
                {
                    _center.Y = Client.UO.FileManager.Maps.MapsDefaultSize[_map.Index, 1];
                }
            }
            else
            {
                base.OnMouseOver(x, y);
            }
        }

        protected override void OnMouseWheel(MouseEventType delta)
        {
            if (delta == MouseEventType.WheelScrollUp)
            {
                _zoomIndex++;

                if (_zoomIndex >= _zooms.Length)
                {
                    _zoomIndex = _zooms.Length - 1;
                }
            }
            else
            {
                _zoomIndex--;

                if (_zoomIndex < 0)
                {
                    _zoomIndex = 0;
                }
            }


            base.OnMouseWheel(delta);
        }

        protected override bool OnMouseDoubleClick(int x, int y, MouseButtonType button)
        {
            if (button != MouseButtonType.Left || _isScrolling || Keyboard.Alt)
            {
                return base.OnMouseDoubleClick(x, y, button);
            }

            TopMost = !TopMost;

            return true;
        }

        protected override void OnMouseExit(int x, int y)
        {
            _lastMousePosition = null;
            base.OnMouseExit(x, y);
        }

        protected override void OnMove(int x, int y)
        {
            base.OnMove(x, y);
            _last_position.X = ScreenCoordinateX;
            _last_position.Y = ScreenCoordinateY;
        }

        #endregion

        #region Helpers


        /// <summary>
        /// Parser String to Marker
        /// </summary>
        /// <param name="splits">Array of string contain information about Marker</param>
        /// <returns>Marker</returns>
        internal static WMapMarker ParseMarker(string[] splits)
        {
            WMapMarker marker = new WMapMarker
            {
                X = int.Parse(Truncate(splits[0], 4)),
                Y = int.Parse(Truncate(splits[1], 4)),
                MapId = int.Parse(splits[2]),
                Name = Truncate(splits[3], 25),
                MarkerIconName = splits[4].ToLower(),
                Color = GetColor(Truncate(splits[5], 10)),
                ColorName = Truncate(splits[5], 10),
                ZoomIndex = splits.Length == 7 ? int.Parse(splits[6]) : 3
            };

            if (_markerIcons.TryGetValue(splits[4].ToLower(), out Texture2D value))
            {
                marker.MarkerIcon = value;
            }

            return marker;
        }

        /// <summary>
        /// Truncate string to max length
        /// </summary>
        /// <param name="s">String</param>
        /// <param name="maxLen">Max Length</param>
        /// <returns>Truncated String</returns>
        private static string Truncate(string s, int maxLen)
        {
            return s.Length > maxLen ? s.Remove(maxLen) : s;
        }

        /// <summary>
        /// Map Color name to Color in XNA
        /// </summary>
        private static readonly Dictionary<string, Color> _colorMap = new Dictionary<string, Color>
        {
            { "red", Color.Red },
            { "green", Color.Green },
            { "blue", Color.Blue },
            { "purple", Color.Purple },
            { "black", Color.Black },
            { "yellow", Color.Yellow },
            { "white", Color.White },
            { "none", Color.Transparent },
        };
```

プロジェクトソース: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 機能 `DrawYokoMapFigures`.

外部コマンドの結果: `Integer` - 追加された図の正の ID。図データが正しくない場合、またはカードが追加を拒否した場合は、`0` が返されます。受信したIDを`UO.UpdateFigure`または`UO.RemoveFigure`に転送します。


## 使用例

### ゲームマップ上の四角形の赤い輪郭

```vb
# ゲームマップ上の四角形の赤い輪郭
#
# ローカル図を ClassicUO 世界地図に追加し、その識別子を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。
#
# `Integer` — 追加された数値の正の ID。図データが正しくない場合、またはカードが追加を拒否した場合は、`0`
# が返されます。受信したIDを`UO.UpdateFigure`または`UO.RemoveFigure`に転送します。

SUB Main()
    # kind=2 は赤い輪郭を描きます。値 Area を持つフィールド text は保存されますが、この kind についてはラベルは描画されません。テキストには kind=4
    # が表示されます。

    # kind=2 は赤い輪郭を描きます。値 Area を持つフィールド text は保存されますが、この kind についてはラベルは描画されません。テキストには kind=4 が表示されます。
    DIM fig(11)
    fig[0] = 2
    fig[1] = 0
    fig[2] = UO.GetX(self)-3
    fig[3] = UO.GetY(self)-3
    fig[4] = UO.GetX(self)+3
    fig[5] = UO.GetY(self)+3
    fig[6] = 0
    fig[7] = 1
    fig[8] = 255
    fig[9] = UO.WorldNum()
    fig[10] = 'Area'
    VAR figureId = UO.AddFigure(fig)
END SUB
```

**パラメーターと実行の説明:**

- kind=2 は赤い輪郭を描きます。値 Area を持つフィールド text は保存されますが、この kind についてはラベルは描画されません。テキストには kind=4 が表示されます。

### キャラクターからゲームマップ上のポイントへの矢印

```vb
# キャラクターからゲームマップ上のポイントへの矢印
#
# ローカル図を ClassicUO 世界地図に追加し、その識別子を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。
#
# `Integer` — 追加された数値の正の ID。図データが正しくない場合、またはカードが追加を拒否した場合は、`0`
# が返されます。受信したIDを`UO.UpdateFigure`または`UO.RemoveFigure`に転送します。

SUB Main()
    # world 座標と x2=0,y2=0 の場合、矢印の始点は描画時の文字の位置から取得されます。 kind=3 の値 East を持つ text は出力されません。

    # world 座標と x2=0,y2=0 の場合、矢印の始点は描画時の文字の位置から取得されます。 kind=3 の値 East を持つ text は出力されません。
    DIM dirFig(11)
    dirFig[0] = 3
    dirFig[1] = 0
    dirFig[2] = UO.GetX(self)+10
    dirFig[3] = UO.GetY(self)
    dirFig[4] = 0
    dirFig[5] = 0
    dirFig[6] = 0
    dirFig[7] = 1
    dirFig[8] = 65280
    dirFig[9] = UO.WorldNum()
    dirFig[10] = 'East'
    VAR arrowId = UO.AddFigure(dirFig)
END SUB
```

**パラメーターと実行の説明:**

- world 座標と x2=0,y2=0 の場合、矢印の始点は描画時の文字の位置から取得されます。 kind=3 の値 East を持つ text は出力されません。

### 現在の facet の 2 点の間に青い線を作成します。

```vb
# 現在の facet の 2 点の間に青い線を作成します。
#
# ローカル図を ClassicUO 世界地図に追加し、その識別子を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。
#
# `Integer` — 追加された数値の正の ID。図データが正しくない場合、またはカードが追加を拒否した場合は、`0`
# が返されます。受信したIDを`UO.UpdateFigure`または`UO.RemoveFigure`に転送します。

SUB Main()
    # 現在の facet の 2 点の間に青い線を作成します。

    # 現在の facet の 2 点の間に青い線を作成します。
    DIM lineFig(11)
    lineFig[0] = 0
    lineFig[1] = 0
    lineFig[2] = UO.GetX(self)
    lineFig[3] = UO.GetY(self)
    lineFig[4] = UO.GetX(self) + 8
    lineFig[5] = UO.GetY(self)
    lineFig[6] = 0
    lineFig[7] = 1
    lineFig[8] = 16711680
    lineFig[9] = UO.WorldNum()
    lineFig[10] = ''
    VAR lineId = UO.AddFigure(lineFig)
END SUB
```

**パラメーターと実行の説明:**

- 現在の facet の 2 点の間に青い線を作成します。

---

[ru](API-UO-AddFigure) · [en](API-UO-AddFigure-en) · [uk](API-UO-AddFigure-uk) · [de](API-UO-AddFigure-de) · [fr](API-UO-AddFigure-fr) · [it](API-UO-AddFigure-it) · [es](API-UO-AddFigure-es) · [zh-tw](API-UO-AddFigure-zh-tw) · [ja](API-UO-AddFigure-ja) · [ko](API-UO-AddFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
