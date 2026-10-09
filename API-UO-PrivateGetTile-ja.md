# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル セル内の指定された範囲内の最初の graphic を検索します。

## 正確な構文

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## パラメーター

- `x` — Integer 現在のマップの世界座標。
- `y` — Integer 現在のマップの世界座標。
- `unknown` — Integer の Legacy パラメータは構文内に保持されますが、bridge では使用されません。
- `minTile` — Integer は graphic の境界を含みます。順序は自動的に変更されません。 minTile>maxTile では一致しません。
- `maxTile` — Integer は graphic の境界を含みます。順序は自動的に変更されません。 minTile>maxTile では一致しません。

## 戻り値

最初の適切な graphic の String "0xXXXX"。 "0x0000" - 一致しないか、マップがロードされていません。本物のgraphic=0もこの考えを持っています。

## 動作

- PrivateGetTile バイパスする TNext-マップ順序でのすべてのセル オブジェクトのチェーンと比較 graphic>=minTile && graphic<=maxTile。フィルターだけではない Static そして考慮しない hue/身長。
- Pathfinder/サーバーリクエストはありません。正確に構造化されたジオメトリには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードの Guard は、以前の no ～ match sentinel を返します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. PrivateGetTile

ローカル セル内の指定された範囲内の最初の graphic を検索します。

PrivateGetTile バイパスする TNext-マップ順序でのすべてのセル オブジェクトのチェーンと比較 graphic>=minTile && graphic<=maxTile。フィルターだけではない Static そして考慮しない hue/身長。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile バイパスする TNext-マップ順序でのすべてのセル オブジェクトのチェーンと比較 graphic>=minTile && graphic<=maxTile。フィルターだけではない Static そして考慮しない hue/身長。

最初の適切な graphic の String "0xXXXX"。 "0x0000" - 一致しないか、マップがロードされていません。本物のgraphic=0もこの考えを持っています。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `PrivateGetTile`.

Pathfinder/サーバーリクエストはありません。正確に構造化されたジオメトリには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードの Guard は、以前の no ～ match sentinel を返します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカル セル内の指定された範囲内の最初の graphic を検索します。
#
# 最初の適切な graphic の String "0xXXXX"。 "0x0000" - 一致しないか、マップがロードされていません。
# 本物のgraphic=0もこの考えを持っています。

Sub Main()
    # ローカル セル内の指定された範囲内の最初の graphic を検索します。

    # ローカル セル内の指定された範囲内の最初の graphic を検索します。
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**パラメーターと実行の説明:**

- ローカル セル内の指定された範囲内の最初の graphic を検索します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカル セル内の指定された範囲内の最初の graphic を検索します。
#
# 最初の適切な graphic の String "0xXXXX"。 "0x0000" - 一致しないか、マップがロードされていません。
# 本物のgraphic=0もこの考えを持っています。

Sub Main()
    # PrivateGetTile は、すべてのセル オブジェクトの TNext チェーンをマップ順に走査し、比較します。
    # graphic>=minTile && graphic<=maxTile。フィルターだけではない Static そして考慮しない hue/身長。

    # PrivateGetTile バイパスする TNext-マップ順序でのすべてのセル オブジェクトのチェーンと比較 graphic>=minTile && graphic<=maxTile。フィルターだけではない Static そして考慮しない hue/身長。
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**パラメーターと実行の説明:**

- PrivateGetTile バイパスする TNext-マップ順序でのすべてのセル オブジェクトのチェーンと比較 graphic>=minTile && graphic<=maxTile。フィルターだけではない Static そして考慮しない hue/身長。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカル セル内の指定された範囲内の最初の graphic を検索します。
#
# 最初の適切な graphic の String "0xXXXX"。 "0x0000" - 一致しないか、マップがロードされていません。
# 本物のgraphic=0もこの考えを持っています。

Sub Main()
    # Pathfinder/サーバーリクエストはありません。正確な構造化ジオメトリの使用
    # GetWorldCell/ReadStaticsXY。不足しているカードの Guard は、以前の no ～ match sentinel を返します。

    # Pathfinder/サーバーリクエストはありません。正確に構造化されたジオメトリには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードの Guard は、以前の no ～ match sentinel を返します。
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**パラメーターと実行の説明:**

- Pathfinder/サーバーリクエストはありません。正確に構造化されたジオメトリには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードの Guard は、以前の no ～ match sentinel を返します。

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
