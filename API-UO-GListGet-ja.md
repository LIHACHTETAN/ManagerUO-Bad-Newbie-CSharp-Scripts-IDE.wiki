# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

名前を使って一時ルールやカウンターを読みます。

## 正確な構文

```text
UO.GListGet(nameValue:Any) -> Any
```

## パラメーター

- `nameValue` — Any は文字列になります。大小文字は区別せず bandage と BANDAGE は同じキーです。空でない名前を推奨しますが、空も有効です。

## 戻り値

Any：保存した値と型。キーがない場合は Integer 0 で、保存したゼロとは結果だけで区別できません。

## 動作

- リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。
- 新しい名前は末尾に追加します。同名の再登録は元の位置で値と表記を置き換えます。読むだけでは削除しません。安定した位置が必要な列挙中に追加やクリアをしないでください。
- ローカル操作であり、パケット送信、物品検索、待機はありません。Set/Get は線形検索です。大量のデータには Dictionary を使ってください。単一キーの削除命令はなく、Clear は全件を削除します。

### 内部関数：呼び出しから結果まで

名前を使って一時ルールやカウンターを読みます。

#### 1. GListGet

GListGet：名前検索後に Value または InjectionValue.Zero。

Any：保存した値と型。キーがない場合は Integer 0 で、保存したゼロとは結果だけで区別できません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `GListGet`.

リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。


## 使用例

### GListGet — 1

```vb
# GListGet — 1
#
# 名前を使って一時ルールやカウンターを読みます。
#
# Any：保存した値と型。キーがない場合は Integer 0 で、保存したゼロとは結果だけで区別できません。

SUB Main()
    # BANDAGE で bandage が見つかります。0x0E21 は包帯の graphic で serial ではありません。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- BANDAGE で bandage が見つかります。0x0E21 は包帯の graphic で serial ではありません。

### GListGet — 2

```vb
# GListGet — 2
#
# 名前を使って一時ルールやカウンターを読みます。
#
# Any：保存した値と型。キーがない場合は Integer 0 で、保存したゼロとは結果だけで区別できません。

SUB Main()
    # 完全な HasEntry 関数が ASCII 名を列挙し、保存したゼロとキーの不在を区別します。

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

- 完全な HasEntry 関数が ASCII 名を列挙し、保存したゼロとキーの不在を区別します。

### GListGet — 3

```vb
# GListGet — 3
#
# 名前を使って一時ルールやカウンターを読みます。
#
# Any：保存した値と型。キーがない場合は Integer 0 で、保存したゼロとは結果だけで区別できません。

SUB Main()
    # delay はミリ秒。50–5000 の範囲を確認して WAIT(350) を実行します。

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- delay はミリ秒。50–5000 の範囲を確認して WAIT(350) を実行します。

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
