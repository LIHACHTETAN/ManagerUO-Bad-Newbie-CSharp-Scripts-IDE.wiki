# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

位置から値を読みます。保存済み graphic などに使えます。

## 正確な構文

```text
UO.GListPosValue(index:Integer) -> Any
```

## パラメーター

- `index` — 0 から GListSize()-1 までの Integer。serial、graphic、スタック数量ではありません。

## 戻り値

Any：保存した型付き値。無効な位置では Integer 0。本来のゼロも有効なので範囲を確認します。

## 動作

- リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。
- 新しい名前は末尾に追加します。同名の再登録は元の位置で値と表記を置き換えます。読むだけでは削除しません。安定した位置が必要な列挙中に追加やクリアをしないでください。
- ローカル操作であり、パケット送信、物品検索、待機はありません。Set/Get は線形検索です。大量のデータには Dictionary を使ってください。単一キーの削除命令はなく、Clear は全件を削除します。

### 内部関数：呼び出しから結果まで

位置から値を読みます。保存済み graphic などに使えます。

#### 1. GListPosValue

GListPosValue は同じ範囲を確認し Value、範囲外は InjectionValue.Zero。

Any：保存した型付き値。無効な位置では Integer 0。本来のゼロも有効なので範囲を確認します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `GListPosValue`.

リストは一つの runtime インスタンスに属します。別のスクリプト実行は別のリストを使います。ファイルやプロファイル状態には保存せず、新しい runtime は空で始まります。VAR/Dim や UO.SetGlobal とは別です。


## 使用例

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# 位置から値を読みます。保存済み graphic などに使えます。
#
# Any：保存した型付き値。無効な位置では Integer 0。本来のゼロも有効なので範囲を確認します。

SUB Main()
    # 位置 1 は二番目の gold。先に範囲を確認します。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 位置 1 は二番目の gold。先に範囲を確認します。

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# 位置から値を読みます。保存済み graphic などに使えます。
#
# Any：保存した型付き値。無効な位置では Integer 0。本来のゼロも有効なので範囲を確認します。

SUB Main()
    # ループはルール内の graphic を探します。ワールド検索やゲーム要求はしません。

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- ループはルール内の graphic を探します。ワールド検索やゲーム要求はしません。

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# 位置から値を読みます。保存済み graphic などに使えます。
#
# Any：保存した型付き値。無効な位置では Integer 0。本来のゼロも有効なので範囲を確認します。

SUB Main()
    # 位置 0 は存在するのでゼロは有効な数です。不在とは判定できません。

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 位置 0 は存在するのでゼロは有効な数です。不在とは判定できません。

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
