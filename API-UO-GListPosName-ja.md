# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

位置から項目名を読み、ルールを列挙します。

## 正確な構文

```text
UO.GListPosName(index:Integer) -> String
```

## パラメーター

- `index` — 0 から GListSize()-1 までの Integer。serial、graphic、スタック数量ではありません。

## 戻り値

String：最後に保存した表記の名前。無効な位置または空のキーでは ""。

## 動作

- リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。
- 新しい名前は末尾に追加します。同名の再登録は元の位置で値と表記を置き換えます。読むだけでは削除しません。安定した位置が必要な列挙中に追加やクリアをしないでください。
- ローカル操作であり、パケット送信、物品検索、待機はありません。Set/Get は線形検索です。大量のデータには Dictionary を使ってください。単一キーの削除命令はなく、Clear は全件を削除します。

### 内部関数：呼び出しから結果まで

位置から項目名を読み、ルールを列挙します。

#### 1. GListPosName

GListPosName は 0 <= index < Count を確認し Key、範囲外は String.Empty。

String：最後に保存した表記の名前。無効な位置または空のキーでは ""。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `GListPosName`.

リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。


## 使用例

### GListPosName — 1

```vb
# GListPosName — 1
#
# 位置から項目名を読み、ルールを列挙します。
#
# String：最後に保存した表記の名前。無効な位置または空のキーでは ""。

SUB Main()
    # 位置 0 は最初のルールです。先に空でないことを確認します。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 位置 0 は最初のルールです。先に空でないことを確認します。

### GListPosName — 2

```vb
# GListPosName — 2
#
# 位置から項目名を読み、ルールを列挙します。
#
# String：最後に保存した表記の名前。無効な位置または空のキーでは ""。

SUB Main()
    # HasEntry は保存したゼロに TRUE、不在の名前に FALSE を返します。

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**パラメーターと実行の説明:**

- HasEntry は保存したゼロに TRUE、不在の名前に FALSE を返します。

### GListPosName — 3

```vb
# GListPosName — 3
#
# 位置から項目名を読み、ルールを列挙します。
#
# String：最後に保存した表記の名前。無効な位置または空のキーでは ""。

SUB Main()
    # 最初の表記が BANDAGE に変わり、gold は二番目のままです。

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

- 最初の表記が BANDAGE に変わり、gold は二番目のままです。

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
