# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

SetBadLocation によって保存されたすべてのペアを削除します。

## 正確な構文

```text
UO.ClearBadLocationList() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

## 動作

- サーバー上のマップ、キャラクター、障害物は変更されません。アプリケーションリスト runtime のみがクリアされます。
- すでに受信したパス配列および走行ルートの禁止スナップショットは変更されない。新しい結果を得るには、パス要求を繰り返すか、移動を再度開始します。リスト SetBadObject は個別にクリアされます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

SetBadLocation によって保存されたすべてのペアを削除します。 `BadLocations` のステータスが読み取られるか変更されます。サーバー上のマップ、キャラクター、障害物は変更されません。アプリケーションリスト runtime のみがクリアされます。すでに受信したパス配列および走行ルートの禁止スナップショットは変更されない。新しい結果を得るには、パス要求を繰り返すか、移動を再度開始します。 SetBadObject リストは個別にクリアされます。

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンドの結果: Unit - 戻り値なし。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。


## 使用例

### リストをクリアする

```vb
# リストをクリアする
#
# SetBadLocation によって保存されたすべてのペアを削除します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

SUB Main()
    # パラメータはありません。
    # 戻り値はありません。

    # パラメータはありません。
    UO.ClearBadLocationList()
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。
- 戻り値はありません。

### 新たな禁止事項を開始する

```vb
# 新たな禁止事項を開始する
#
# SetBadLocation によって保存されたすべてのペアを削除します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

SUB Main()
    # まず、前のペアが削除され、次に新しいペアが追加されます。
    # これは物理的な障害やクライアント カードの変更ではありません。

    # まず、前のペアが削除され、次に新しいペアが追加されます。
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**パラメーターと実行の説明:**

- まず、前のペアが削除され、次に新しいペアが追加されます。
- これは物理的な障害やクライアント カードの変更ではありません。

### 洗浄後に計算を繰り返す

```vb
# 洗浄後に計算を繰り返す
#
# SetBadLocation によって保存されたすべてのペアを削除します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

SUB Main()
    # 目標は東の 4 セル、Optimized=TRUE、Accuracy=0 です。
    # クリア後の空の配列は、一般的な障害または検索制限が原因である可能性があります。

    # 目標は東の 4 セル、Optimized=TRUE、Accuracy=0 です。
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 目標は東の 4 セル、Optimized=TRUE、Accuracy=0 です。
- クリア後の空の配列は、一般的な障害または検索制限が原因である可能性があります。

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
