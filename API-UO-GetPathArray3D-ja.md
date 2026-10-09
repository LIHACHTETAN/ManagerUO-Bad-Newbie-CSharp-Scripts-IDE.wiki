# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。

## 正確な構文

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## パラメーター

- `startX` — 初期ワールド X、0..65535。
- `startY` — 初期ワールド Y、0..65535。
- `startZ` — 初期高さ -128..127。
- `finishX` — ターゲットワールド X、0..65535。
- `finishY` — ターゲットワールド Y、0..65535。
- `finishZ` — 目標高さ -128..127。
- `map` — 現在ロードされているマップの番号 (例: UO.WorldNum())。もう 1 つのマップは、一致する X/Y/Z を含む空の配列を提供します。
- `accuracyXY` — セル内の X および Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。
- `accuracyZ` — 高さの許容差: abs (実際の Z - 必須 Z)、0..255 によって制限されます。ゼロには正確な高度が必要です。 255 は、実質的に Z の制限を無効にします。
- `run` — 必須の互換性のある実行フラグ。リクエストは何も動きません。この形式では、Optimized は常に TRUE であるため、run はセルの順序やステップ数を変更しません。
- `maxSteps` — 開始点のない、パス エッジの数に対するオプションの制限。 0/負/なしは、一般制限値 4096 を使用します。 NewMoveXY で観察された変化とは対照的に、ここでは細胞がカウントされます。
- `maxDistance` — ターゲットまでの初期距離 max(abs(dx),abs(dy)) のオプションの制限。 0/absence はそれを無効にします。これは、トラバース中に許容される偏差ではなく、見つかったパスの長さでもありません。
- `avoidMobiles` — TRUE は、呼び出し開始時のスナップショットによって、self を除く X/Y ロードされた文字を除外します。このフィルターの高さは考慮されません。デフォルトはFALSE。通常のクライアント許可チェックは引き続き適用されます。
- `avoidStatics` — TRUE は、static エントリを持つセルを、たとえ通行可能または異なる高度にあるセルであっても除外します。デフォルトはFALSE。これは厳密なフィルターであり、単に通行できない壁を禁止するものではありません。
- `allowDoors` — TRUE は、閉じたドアが通常のチェックに失敗した場合でも、見つかったドア タイルを通過する暫定的なパスを許可します。デフォルトはFALSEです。ドアは開きません。実行中のアクセス、Z、および開存性を再度チェックする必要があります。
- `allowDiagonal` — TRUE/なしでは、角度チェックで 8 方向が可能になります。 FALSE - 順方向は 4 つだけです。

## 戻り値

`[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]` が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]` 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0 になります。部分パスは返されません。

## 動作

- チームはルートを計算するだけです。動き始めたり、ドアが開いたりすることはありません。実行にはNewMoveXY/MoveXYZを使用し、自身の結果を確認してください。
- 探索では、隣接する移動が等しいコストであるとみなして障害物を回避します。一定のマップ上で、ステップ数が最小のパスが検索されます。クライアントの対角線の高さと制限を含め、各肋骨の実際の開通性がチェックされます。
- 開いたノードは 4096 を超えず、ステップも 4096 を超えてはなりません。長く複雑なパスがある場合でも、作業制限により空の配列が作成される可能性があります。長いルートをセクションに分割します。
- クライアントでは、計算は最大 32 ノードの部分に分割され、ノード間で約 1 ミリ秒のバジェット チェックが行われます。キャンセルはサービングの間にチェックされます。カードの読み取りはゲーム スレッドに残ります。個々のディスクの固定読み取り時間を保証するものではありません。
- 検証後にマップが変更される場合があります。キャラクターが移動したり、ドアが閉まり、サーバーが状況を修正したりします。結果として得られる配列は、使用可能なローカル データの計画であり、サーバーの確認ではありません。
- SetBadLocation はセルを除外し、SetBadObject は適切なロードされたワールド オブジェクトの周囲の領域を除外します。リクエスト時の runtime リストのスナップショットが使用されます。別の起動からの禁止は継承されません。開始セルが立っているかどうかはチェックされません。開始セルは呼び出しコードによって指定されます。壁内の任意の Z を有効な開始位置として使用することはできません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Register

高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。チームはルートを計算するだけです。動き始めたり、ドアが開いたりすることはありません。実行にはNewMoveXY/MoveXYZを使用し、自身の結果を確認してください。探索では、隣接する移動が等しいコストであるとみなして障害物を回避します。一定のマップ上で、ステップ数が最小のパスが検索されます。クライアントの対角線の高さと制限を含め、各肋骨の実際の開通性がチェックされます。開いたノードは 4096 を超えず、ステップも 4096 を超えません。長く複雑なパスがある場合でも、作業制限により空の配列が作成される可能性があります。長いルートをセクションに分割します。クライアントでは、計算は最大 32 ノードの部分に分割され、ノード間で約 1 ミリ秒のバジェット チェックが行われます。キャンセルはサービングの間にチェックされます。カードの読み取りはゲーム スレッドに残ります。個々のディスクの固定読み取り時間を保証するものではありません。検証後にマップが変更される場合があります。キャラクターが移動したり、ドアが閉まり、サーバーが状況を修正したりします。結果として得られる配列は、使用可能なローカル データの計画であり、サーバーの確認ではありません。 SetBadLocation はセルを除外し、SetBadObject は適切なロードされたワールド オブジェクトの周囲の領域を除外します。リクエスト時の runtime リストのスナップショットが使用されます。別の起動からの禁止は継承されません。開始セルが立っているかどうかはチェックされません。開始セルは呼び出しコードによって指定されます。壁内の任意の Z を有効な開始位置として使用することはできません。

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

外部コマンドの結果は、レコード `[x,y,z]` からの Array で、各フィールドは Integer です。外側の配列の `[0]` が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]` 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0 になります。部分パスは返されません。


## 使用例

### 正確な許容差を備えた同じ高さのパス

```vb
# 正確な許容差を備えた同じ高さのパス
#
# 高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。
#
# `[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]`
# が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]`
# 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0
# になります。部分パスは返されません。

SUB Main()
    # 最初の 3 つの値は、元の X/Y/Z です。次の 3 つが目的です。
    # map=WorldNum()、accuracyXY=0、accuracyZ=0 には正確な位置が必要です。 run=FALSE は歩行をトリガーしません。

    # 最初の 3 つの値は、元の X/Y/Z です。次の 3 つが目的です。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初の 3 つの値は、元の X/Y/Z です。次の 3 つが目的です。
- map=WorldNum()、accuracyXY=0、accuracyZ=0 には正確な位置が必要です。 run=FALSE は歩行をトリガーしません。

### フィルター付きのすべてのパラメーター

```vb
# フィルター付きのすべてのパラメーター
#
# 高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。
#
# `[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]`
# が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]`
# 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0
# になります。部分パスは返されません。

SUB Main()
    # 1445/1690/20をターゲットにします。 accuracyXY=1、accuracyZ=2; run=TRUE は互換性フラグのままです。
    # maxSteps=80、maxDistance=30;
    # avoidMobiles=TRUE、avoidStatics=FALSE、allowDoors=TRUE、allowDiagonal=FALSE。配列は空である可能性があります。
    # ドアの隙間は計画上の前提条件です。開いて通過できるという保証はありません。

    # 1445/1690/20をターゲットにします。 accuracyXY=1、accuracyZ=2; run=TRUE は互換性フラグのままです。
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**パラメーターと実行の説明:**

- 1445/1690/20をターゲットにします。 accuracyXY=1、accuracyZ=2; run=TRUE は互換性フラグのままです。
- maxSteps=80、maxDistance=30; avoidMobiles=TRUE、avoidStatics=FALSE、allowDoors=TRUE、allowDiagonal=FALSE。配列は空である可能性があります。
- ドアの隙間は計画上の前提条件です。開いて通過できるという保証はありません。

### 最後に到達したポイントを読み取る

```vb
# 最後に到達したポイントを読み取る
#
# 高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。
#
# `[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]`
# が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]`
# 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0
# になります。部分パスは返されません。

SUB Main()
    # accuracyXY=2/accuracyZ=5 最も近い適切なポイントを解決します。 maxSteps=100。
    # last は、キャラクターの現在の位置ではなく、プランの最後のエントリです。チームは彼を動かさない。

    # accuracyXY=2/accuracyZ=5 最も近い適切なポイントを解決します。 maxSteps=100。
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- accuracyXY=2/accuracyZ=5 最も近い適切なポイントを解決します。 maxSteps=100。
- last は、キャラクターの現在の位置ではなく、プランの最後のエントリです。チームは彼を動かさない。

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
