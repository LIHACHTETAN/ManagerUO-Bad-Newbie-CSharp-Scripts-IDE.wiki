# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

次の処理の前に一時リスト全体を空にします。

## 正確な構文

```text
UO.GListClear() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit：戻り値なし。その後 Size は 0 です。

## 動作

- リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。
- 新しい名前は末尾に追加します。同名の再登録は元の位置で値と表記を置き換えます。読むだけでは削除しません。安定した位置が必要な列挙中に追加やクリアをしないでください。
- ローカル操作であり、パケット送信、物品検索、待機はありません。Set/Get は線形検索です。大量のデータには Dictionary を使ってください。単一キーの削除命令はなく、Clear は全件を削除します。

### 内部関数：呼び出しから結果まで

次の処理の前に一時リスト全体を空にします。

#### 1. GListClear

GListClear は private globalList の Clear を呼びます。

Unit：戻り値なし。その後 Size は 0 です。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `GListClear`.

リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。


## 使用例

### GListClear — 1

```vb
# GListClear — 1
#
# 次の処理の前に一時リスト全体を空にします。
#
# Unit：戻り値なし。その後 Size は 0 です。

SUB Main()
    # Clear が二件とも削除し、Size が空を確認します。物品は変わりません。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Clear が二件とも削除し、Size が空を確認します。物品は変わりません。

### GListClear — 2

```vb
# GListClear — 2
#
# 次の処理の前に一時リスト全体を空にします。
#
# Unit：戻り値なし。その後 Size は 0 です。

SUB Main()
    # クリア後は graphic 0x19B9 の ore だけを追加します。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- クリア後は graphic 0x19B9 の ore だけを追加します。

### GListClear — 3

```vb
# GListClear — 3
#
# 次の処理の前に一時リスト全体を空にします。
#
# Unit：戻り値なし。その後 Size は 0 です。

SUB Main()
    # retained にコピーした整数はクリア後も残り、リストは 0 件になります。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**パラメーターと実行の説明:**

- retained にコピーした整数はクリア後も残り、リストは 0 件になります。

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
