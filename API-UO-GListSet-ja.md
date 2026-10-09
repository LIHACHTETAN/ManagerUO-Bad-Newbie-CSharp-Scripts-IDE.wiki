# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

一時リストに名前付きの値を保存します。戦利品ルールの graphic や処理数に使えます。

## 正確な構文

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## パラメーター

- `nameValue` — Any は文字列になります。大小文字は区別せず bandage と BANDAGE は同じキーです。空でない名前を推奨しますが、空も有効です。
- `value` — Any は BASIC の値と型を保持します。graphic/カウンターは Integer、モードは String などです。ゲームの物品は作りません。

## 戻り値

Unit：戻り値はありません。

## 動作

- リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。
- 新しい名前は末尾に追加します。同名の再登録は元の位置で値と表記を置き換えます。読むだけでは削除しません。安定した位置が必要な列挙中に追加やクリアをしないでください。
- ローカル操作であり、パケット送信、物品検索、待機はありません。Set/Get は線形検索です。大量のデータには Dictionary を使ってください。単一キーの削除命令はなく、Clear は全件を削除します。

### 内部関数：呼び出しから結果まで

一時リストに名前付きの値を保存します。戦利品ルールの graphic や処理数に使えます。

#### 1. GListSet

GListSet：名前の ToString、FindIndex/OrdinalIgnoreCase、組の置換または Add。

Unit：戻り値はありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `GListSet`.

リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。


## 使用例

### GListSet — 1

```vb
# GListSet — 1
#
# 一時リストに名前付きの値を保存します。戦利品ルールの graphic や処理数に使えます。
#
# Unit：戻り値はありません。

SUB Main()
    # bandage/gold はルール名、数は graphic。BANDAGE は最初の項目を置き換え、三件目を作りません。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- bandage/gold はルール名、数は graphic。BANDAGE は最初の項目を置き換え、三件目を作りません。

### GListSet — 2

```vb
# GListSet — 2
#
# 一時リストに名前付きの値を保存します。戦利品ルールの graphic や処理数に使えます。
#
# Unit：戻り値はありません。

SUB Main()
    # processed は三回で 0 から 3 へ増えます。物品は移動しません。

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**パラメーターと実行の説明:**

- processed は三回で 0 から 3 へ増えます。物品は移動しません。

### GListSet — 3

```vb
# GListSet — 3
#
# 一時リストに名前付きの値を保存します。戦利品ルールの graphic や処理数に使えます。
#
# Unit：戻り値はありません。

SUB Main()
    # mode は文字列、limit は数値 2。条件で分岐し、二回に制限します。

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**パラメーターと実行の説明:**

- mode は文字列、limit は数値 2。条件で分岐し、二回に制限します。

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
