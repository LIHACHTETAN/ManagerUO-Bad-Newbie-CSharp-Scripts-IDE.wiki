# UO.GetQuestArrow

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーのクエスト矢印の座標を読みます。Trackのローカル矢印とは別です。

## 正確な構文

```text
UO.GetQuestArrow() -> Array
UO.GetQuestArrow(point:Any) -> Array
```

## パラメーター

- `point` — 省略可能な旧引数。UO.GetQuestArrow(point)はpointを読み書きしません。UO.GetQuestArrow()と戻り配列を使用してください。

## 戻り値

Array [exists,x,y]の整数3個。[0]は矢印あり1/true、なし0/false、[1]はX、[2]はY。なければ[0,0,0]。論理値は[0]だけで配列全体ではありません。複数あれば最初の保存済み矢印を返しID指定はありません。

## 動作

- Track(0)はサーバー矢印を消しません。画面がなくても保存され、開くと表示。画面終了では残り、切断では消去。サーバーは自分の矢印を移動・削除できます。座標は到達可能性の証明ではありません。
- 現在のマップのセル座標でピクセルではありません。Zやマップ引数なし。有効な地点を選択してください。通行・経路検査や移動目標の追尾は行いません。
- 省略可能な旧引数。UO.GetQuestArrow(point)はpointを読み書きしません。UO.GetQuestArrow()と戻り配列を使用してください。

### 内部関数：呼び出しから結果まで

SessionCharacterPanelsは完全なパケットを検査しセッションスレッドに保存。bridgeは画面なしで読みます。GetProfileは0xB8を送り25ms間隔で最大3秒待機。Trackは別マーカーを更新。ProfileGump/QuestArrowGumpは同じ記録を表示。矢印はGetGumpsCountに含めません。

#### 1. GetQuestArrow

サーバーのクエスト矢印の座標を読みます。Trackのローカル矢印とは別です。

Array [exists,x,y]の整数3個。[0]は矢印あり1/true、なし0/false、[1]はX、[2]はY。なければ[0,0,0]。論理値は[0]だけで配列全体ではありません。複数あれば最初の保存済み矢印を返しID指定はありません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `GetQuestArrow`.

#### 2. SessionCharacterPanels

Track(0)はサーバー矢印を消しません。画面がなくても保存され、開くと表示。画面終了では残り、切断では消去。サーバーは自分の矢印を移動・削除できます。座標は到達可能性の証明ではありません。

SessionCharacterPanelsは完全なパケットを検査しセッションスレッドに保存。bridgeは画面なしで読みます。GetProfileは0xB8を送り25ms間隔で最大3秒待機。Trackは別マーカーを更新。ProfileGump/QuestArrowGumpは同じ記録を表示。矢印はGetGumpsCountに含めません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; 関数 `SessionCharacterPanels`.

Array [exists,x,y]の整数3個。[0]は矢印あり1/true、なし0/false、[1]はX、[2]はY。なければ[0,0,0]。論理値は[0]だけで配列全体ではありません。複数あれば最初の保存済み矢印を返しID指定はありません。


## 使用例

### 直接使用

```vb
# 直接使用
#
# サーバーのクエスト矢印の座標を読みます。Trackのローカル矢印とは別です。
#
# Array
# [exists,x,y]の整数3個。[0]は矢印あり1/true、なし0/false、[1]はX、[2]はY。なければ[0,0,0]。論理値は[0]だけで配列全体ではありません。複数あれば最初の保存済み矢印を返しID指定はありません。

SUB Main()
    # [0]確認後に[1]/[2]をX/Yとして使います。配列はserialやBooleanではありません。

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = TRUE THEN
        UO.Print(CStr(arrow[1]) + ", " + CStr(arrow[2]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- [0]確認後に[1]/[2]をX/Yとして使います。配列はserialやBooleanではありません。

### ゲーム内条件

```vb
# ゲーム内条件
#
# サーバーのクエスト矢印の座標を読みます。Trackのローカル矢印とは別です。
#
# Array
# [exists,x,y]の整数3個。[0]は矢印あり1/true、なし0/false、[1]はX、[2]はY。なければ[0,0,0]。論理値は[0]だけで配列全体ではありません。複数あれば最初の保存済み矢印を返しID指定はありません。

SUB Main()
    # サーバー地点をTrackにコピーするだけで移動せず、その後のサーバー変更にも追従しません。

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 1 THEN
        UO.Track(1, arrow[1], arrow[2])
    END IF
END SUB
```

**パラメーターと実行の説明:**

- サーバー地点をTrackにコピーするだけで移動せず、その後のサーバー変更にも追従しません。

### 完全な補助関数

```vb
# 完全な補助関数
#
# サーバーのクエスト矢印の座標を読みます。Trackのローカル矢印とは別です。
#
# Array
# [exists,x,y]の整数3個。[0]は矢印あり1/true、なし0/false、[1]はX、[2]はY。なければ[0,0,0]。論理値は[0]だけで配列全体ではありません。複数あれば最初の保存済み矢印を返しID指定はありません。

SUB Main()
    # ArrowDistanceはGetDistance(x,y)、矢印なしなら−1。2セル以内ならローカルTrackだけを消します。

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

**パラメーターと実行の説明:**

- ArrowDistanceはGetDistance(x,y)、矢印なしなら−1。2セル以内ならローカルTrackだけを消します。

[Русский](API-UO-GetQuestArrow) · [English](API-UO-GetQuestArrow-en) · [Українська](API-UO-GetQuestArrow-uk) · [Deutsch](API-UO-GetQuestArrow-de) · [Français](API-UO-GetQuestArrow-fr) · [Italiano](API-UO-GetQuestArrow-it) · [Español](API-UO-GetQuestArrow-es) · [繁體中文](API-UO-GetQuestArrow-zh-tw) · [日本語](API-UO-GetQuestArrow-ja) · [한국어](API-UO-GetQuestArrow-ko)
