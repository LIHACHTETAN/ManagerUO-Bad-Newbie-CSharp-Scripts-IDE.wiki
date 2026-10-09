# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

空の判定や列挙の上限に使う項目数を読みます。

## 正確な構文

```text
UO.GListSize() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer >= 0：一意な名前の数。物品数やスタック単位数ではありません。

## 動作

- リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。
- 新しい名前は末尾に追加します。同名の再登録は元の位置で値と表記を置き換えます。読むだけでは削除しません。安定した位置が必要な列挙中に追加やクリアをしないでください。
- ローカル操作であり、パケット送信、物品検索、待機はありません。Set/Get は線形検索です。大量のデータには Dictionary を使ってください。単一キーの削除命令はなく、Clear は全件を削除します。

### 内部関数：呼び出しから結果まで

空の判定や列挙の上限に使う項目数を読みます。

#### 1. GListSize

GListSize は globalList.Count を読みます。

Integer >= 0：一意な名前の数。物品数やスタック単位数ではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `GListSize`.

リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。


## 使用例

### GListSize — 1

```vb
# GListSize — 1
#
# 空の判定や列挙の上限に使う項目数を読みます。
#
# Integer >= 0：一意な名前の数。物品数やスタック単位数ではありません。

SUB Main()
    # 空リストではルール処理前にプロシージャを終了します。

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空リストではルール処理前にプロシージャを終了します。

### GListSize — 2

```vb
# GListSize — 2
#
# 空の判定や列挙の上限に使う項目数を読みます。
#
# Integer >= 0：一意な名前の数。物品数やスタック単位数ではありません。

SUB Main()
    # 位置 0、1 が有効で、i < Size により 2 は読みません。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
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

- 位置 0、1 が有効で、i < Size により 2 は読みません。

### GListSize — 3

```vb
# GListSize — 3
#
# 空の判定や列挙の上限に使う項目数を読みます。
#
# Integer >= 0：一意な名前の数。物品数やスタック単位数ではありません。

SUB Main()
    # BANDAGE の置換後も Size は 2 です。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- BANDAGE の置換後も Size は 2 です。

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
