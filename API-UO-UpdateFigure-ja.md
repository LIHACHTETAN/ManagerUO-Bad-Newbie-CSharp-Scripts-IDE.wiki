# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

既存のローカル マップ図の説明を置き換えます。

## 正確な構文

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## パラメーター

- `FigureID` — Integer ID から state.MapFigures、AddFigure の結果。不明な ID は 0 を与えます。
- `figure` — Array または | を含む文字列: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]。最初の最小 9 数値フィールド。 worldNum はデフォルトで現在のカードであり、text はデフォルトで空です。
- `figure[0] (kind)` — kind は 0..4、coord は 0..1、FigureID は正数が必要です。範囲外なら WorldMapGump.SetYokoMapFigure は 0 を返します。
- `figure[1] (coord)` — kind は 0..4、coord は 0..1、FigureID は正数が必要です。範囲外なら WorldMapGump.SetYokoMapFigure は 0 を返します。

## 戻り値

Integer Boolean: 1 - 解析は成功し、bridge.SetMapFigure はゼロ以外の結果を返し、その後レコードが更新されました。 0 - ID はありません。構造体/数値テキスト フィールド エラーまたは bridge が失敗しました。

## 動作

- TryMapFigureArg は、Array または |String を受け入れます。最初の 9 フィールドが変換されます。数値テキストは TryStr2Int によってチェックされます。サポートされていないビュー/短い表記 - 0、他のビュー変換エラーによりスクリプトが中断される可能性があります。
- bridge が失敗した場合、既存の runtime レコードは置き換えられません。成功すると、SerializeMapFigure が 10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。
- kind は 0 線、1 楕円（輪郭32区間）、2 長方形の輪郭、3 矢印、4 テキスト。coord=0 は世界座標を地図上へ変換し、coord=1 は描画領域からのピクセルです。x1/y1 と x2/y2 は端点・境界です。世界矢印で x2=y2=0 なら Player から x1/y1 に向かいます。color は 0x00BBGGRR（下位バイトが赤）で輪郭に使います。brushColor/brushStyle は保存だけで描画に使わず、塗りつぶしはありません。worldNum<0 は全地図、その他は指定地図だけです。文字は最初の点（他の図形では3ピクセルずらす）に地図フォントで描き、輪郭色は使いません。
- WorldMapGump はプロセス内の static 辞書に図形を保存します。同じ世界・プロファイルのスクリプト、チャット、マクロは GetPersistentState と ID カウンターを共有し、別の Manager プロセスは図形を共有しません。World.Clear/YokoScripts.Clear やプロファイル状態の読み込みは辞書を消去・復元せず、UserStatics だけを復元します。同じプロセスの世界・プロファイル切り替え後も worldNum に従って図形が残り、新状態が既存 ID を再利用する場合があります。ClearFigures は図形と現在の状態記録を消去します。成功はデータ保存・削除で、表示確認ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

既存のローカル マップ図の説明を置き換えます。

TryMapFigureArg は、Array または |String を受け入れます。最初の 9 フィールドが変換されます。数値テキストは TryStr2Int によってチェックされます。サポートされていないビュー/短い表記 - 0、他のビュー変換エラーによりスクリプトが中断される可能性があります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg は、Array または |String を受け入れます。最初の 9 フィールドが変換されます。数値テキストは TryStr2Int によってチェックされます。サポートされていないビュー/短い表記 - 0、他のビュー変換エラーによりスクリプトが中断される可能性があります。

bridge が失敗した場合、既存の runtime レコードは置き換えられません。成功すると、SerializeMapFigure が 10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TryMapFigureArg`.

#### 3. SetMapFigure

bridge が失敗した場合、既存の runtime レコードは置き換えられません。成功すると、SerializeMapFigure が 10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。

Integer Boolean: 1 - 解析は成功し、bridge.SetMapFigure はゼロ以外の結果を返し、その後レコードが更新されました。 0 - ID はありません。構造体/数値テキスト フィールド エラーまたは bridge が失敗しました。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind は 0 線、1 楕円（輪郭32区間）、2 長方形の輪郭、3 矢印、4 テキスト。coord=0 は世界座標を地図上へ変換し、coord=1 は描画領域からのピクセルです。x1/y1 と x2/y2 は端点・境界です。世界矢印で x2=y2=0 なら Player から x1/y1 に向かいます。color は 0x00BBGGRR（下位バイトが赤）で輪郭に使います。brushColor/brushStyle は保存だけで描画に使わず、塗りつぶしはありません。worldNum<0 は全地図、その他は指定地図だけです。文字は最初の点（他の図形では3ピクセルずらす）に地図フォントで描き、輪郭色は使いません。

kind は 0 線、1 楕円（輪郭32区間）、2 長方形の輪郭、3 矢印、4 テキスト。coord=0 は世界座標を地図上へ変換し、coord=1 は描画領域からのピクセルです。x1/y1 と x2/y2 は端点・境界です。世界矢印で x2=y2=0 なら Player から x1/y1 に向かいます。color は 0x00BBGGRR（下位バイトが赤）で輪郭に使います。brushColor/brushStyle は保存だけで描画に使わず、塗りつぶしはありません。worldNum<0 は全地図、その他は指定地図だけです。文字は最初の点（他の図形では3ピクセルずらす）に地図フォントで描き、輪郭色は使いません。

プロジェクトソース: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 機能 `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind は 0 線、1 楕円（輪郭32区間）、2 長方形の輪郭、3 矢印、4 テキスト。coord=0 は世界座標を地図上へ変換し、coord=1 は描画領域からのピクセルです。x1/y1 と x2/y2 は端点・境界です。世界矢印で x2=y2=0 なら Player から x1/y1 に向かいます。color は 0x00BBGGRR（下位バイトが赤）で輪郭に使います。brushColor/brushStyle は保存だけで描画に使わず、塗りつぶしはありません。worldNum<0 は全地図、その他は指定地図だけです。文字は最初の点（他の図形では3ピクセルずらす）に地図フォントで描き、輪郭色は使いません。

kind は 0 線、1 楕円（輪郭32区間）、2 長方形の輪郭、3 矢印、4 テキスト。coord=0 は世界座標を地図上へ変換し、coord=1 は描画領域からのピクセルです。x1/y1 と x2/y2 は端点・境界です。世界矢印で x2=y2=0 なら Player から x1/y1 に向かいます。color は 0x00BBGGRR（下位バイトが赤）で輪郭に使います。brushColor/brushStyle は保存だけで描画に使わず、塗りつぶしはありません。worldNum<0 は全地図、その他は指定地図だけです。文字は最初の点（他の図形では3ピクセルずらす）に地図フォントで描き、輪郭色は使いません。

プロジェクトソース: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 機能 `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump はプロセス内の static 辞書に図形を保存します。同じ世界・プロファイルのスクリプト、チャット、マクロは GetPersistentState と ID カウンターを共有し、別の Manager プロセスは図形を共有しません。World.Clear/YokoScripts.Clear やプロファイル状態の読み込みは辞書を消去・復元せず、UserStatics だけを復元します。同じプロセスの世界・プロファイル切り替え後も worldNum に従って図形が残り、新状態が既存 ID を再利用する場合があります。ClearFigures は図形と現在の状態記録を消去します。成功はデータ保存・削除で、表示確認ではありません。

WorldMapGump はプロセス内の static 辞書に図形を保存します。同じ世界・プロファイルのスクリプト、チャット、マクロは GetPersistentState と ID カウンターを共有し、別の Manager プロセスは図形を共有しません。World.Clear/YokoScripts.Clear やプロファイル状態の読み込みは辞書を消去・復元せず、UserStatics だけを復元します。同じプロセスの世界・プロファイル切り替え後も worldNum に従って図形が残り、新状態が既存 ID を再利用する場合があります。ClearFigures は図形と現在の状態記録を消去します。成功はデータ保存・削除で、表示確認ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `GetPersistentState`.

#### 7. SetYokoMapFigure

kind は 0..4、coord は 0..1、FigureID は正数が必要です。範囲外なら WorldMapGump.SetYokoMapFigure は 0 を返します。

kind は 0..4、coord は 0..1、FigureID は正数が必要です。範囲外なら WorldMapGump.SetYokoMapFigure は 0 を返します。

プロジェクトソース: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 機能 `SetYokoMapFigure`.

bridge が失敗した場合、既存の runtime レコードは置き換えられません。成功すると、SerializeMapFigure が 10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 既存のローカル マップ図の説明を置き換えます。
#
# Integer Boolean: 1 - 解析は成功し、bridge.SetMapFigure はゼロ以外の結果を返しました。
# エントリが更新された理由。 0 - ID なし、構造体/数値テキスト フィールド エラー、または bridge
# 拒否した。

Sub Main()
    # 既存のローカル マップ図の説明を置き換えます。

    # 既存のローカル マップ図の説明を置き換えます。
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**パラメーターと実行の説明:**

- 既存のローカル マップ図の説明を置き換えます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 既存のローカル マップ図の説明を置き換えます。
#
# Integer Boolean: 1 - 解析は成功し、bridge.SetMapFigure はゼロ以外の結果を返しました。
# エントリが更新された理由。 0 - ID なし、構造体/数値テキスト フィールド エラー、または bridge
# 拒否した。

Sub Main()
    # TryMapFigureArg は、Array または |String を受け入れます。最初の 9 フィールドが変換されます。数値テキスト
    # TryStr2Intにチェックが入っています。サポートされていないビュー/短いエントリ - 0、変換エラー
    # 他のタイプはスクリプトを中断する可能性があります。

    # TryMapFigureArg は、Array または |String を受け入れます。最初の 9 フィールドが変換されます。数値テキストは TryStr2Int によってチェックされます。サポートされていないビュー/短い表記 - 0、他のビュー変換エラーによりスクリプトが中断される可能性があります。
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**パラメーターと実行の説明:**

- TryMapFigureArg は、Array または |String を受け入れます。最初の 9 フィールドが変換されます。数値テキストは TryStr2Int によってチェックされます。サポートされていないビュー/短い表記 - 0、他のビュー変換エラーによりスクリプトが中断される可能性があります。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 既存のローカル マップ図の説明を置き換えます。
#
# Integer Boolean: 1 - 解析は成功し、bridge.SetMapFigure はゼロ以外の結果を返しました。
# エントリが更新された理由。 0 - ID なし、構造体/数値テキスト フィールド エラー、または bridge
# 拒否した。

Sub Main()
    # bridge が失敗した場合、既存の runtime レコードは置き換えられません。成功した場合は保存されます
    # SerializeMapFigure には 10 の数値フィールドとテキストが含まれます。この図はローカルのみであり、サーバー側ではありません
    # 主題。

    # bridge が失敗した場合、既存の runtime レコードは置き換えられません。成功すると、SerializeMapFigure が 10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**パラメーターと実行の説明:**

- bridge が失敗した場合、既存の runtime レコードは置き換えられません。成功すると、SerializeMapFigure が 10 数値フィールドとテキストとともに保存されます。この図はローカルのみであり、サーバー項目ではありません。

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
