# はじめての録音

[README](../../README.md)　›　ルート2：サンプリング　›　6. はじめての録音

> **このページでできること**
> 1つの音をLowerに録り、鍵盤で弾けるようにして保存する。印刷用（[早見表](quick-reference.md)と一緒に）。

---

## 準備
- 音源：**出力レベルを調整できるもの**（ミキサー、シンセ、オーディオインターフェイス、スマホなど）
- ケーブル：音源の出力 → Mirage背面の **AUDIO IN**（モノラルのフォーンプラグ）
- MirageBlankDisk.hfe と、保存先の自分用プリセット（→ [保存とプリセット管理](05-save-and-presets.md#preset)）

Mirageには入力レベルのツマミがありません。**レベル調整は必ず音源側**で行います。

## 手順

### 1. つなぐ
音源の出力 → **AUDIO IN**、Mirageの **LEFT/MONO** 出力 → アンプかミキサー。音源のレベルは最初は小さめに。

<a id="load-blank"></a>

### 2. 空ディスクを読み込む（Programをリセットする）
```
GoTekで User Library / MirageBlankDisk.hfe を挿入
→ LOAD LOWER ＋ LOAD UPPER → 1 → ENTER
```
サンプリングしても Program は前の音色のものが残るため、録る前にクセのない Program にしておきます。

### 3. 録音の設定
`0/PROG` で `L` を確認してから：

| パラメーター | 値 | 意味 |
|---|---|---|
| [[26]](../reference/01-parameters.md#p26) Wavesample Select | **1** | Wavesample 1に録る |
| [[73]](../reference/01-parameters.md#p73) Sample Time Adjust | **34** | 29.4kHz、約2.2秒（標準） |
| [[74]](../reference/01-parameters.md#p74) Input Filter Freq | **90** | ザラつくなら80などに下げる |
| [[75]](../reference/01-parameters.md#p75) Line Level Input | **on** | off（Mic）は内蔵コンプがかかり、外せない |
| [[76]](../reference/01-parameters.md#p76) Sampling Threshold | **10** | このレベルを超えたら録音開始 |
| [[77]](../reference/01-parameters.md#p77) User Multisampling | **oF** | 録音時に各設定を標準に戻す |

### 4. レベルを合わせる
`SAMPLE LOWER` → 表示 `SL`（点滅）→ 数秒後にレベルメーターになる。音源を鳴らしながら、音源側のレベルを調整します。

```
  ─  上のバー  ：ピーク（点きっぱなしは音割れ）  … 一番大きいところで「たまに」点く程度に
  ─  中央のバー：Threshold（録音開始のライン）
  ─  下のバー  ：低いレベル
  .  ドットのみ：信号なし
```

### 5. 録音する
`ENTER` → 表示が消える（信号待ち）→ 音を出す → 中央のバーが点灯（約2秒録音）→ **`SF`** で完了。
やり直すときは4から。前の録音は上書きされます。

### 6. 弾いてみる
左側17番目の **E** がUnityキー（元の高さ・長さで鳴る鍵盤）です。右側はまだLowerの音になりません（→ [61鍵で弾く](07-play-61-keys.md)）。

<a id="tuning"></a>

### 7. 音程を合わせる
Mirageは録った音の音程を知らないので、鍵盤の音名に合わせます（音程のない音は不要）。

1. 合わせたい鍵盤を決める（録った音が「ド」ならCの鍵盤）
2. [[67]](../reference/01-parameters.md#p67) Relative Tuning Coarse でオクターブを合わせる（1つで1オクターブ）
3. [[68]](../reference/01-parameters.md#p68) Relative Tuning Fine で合わせ込む（1目盛り＝1/256オクターブ、約1/21半音。上下にそれぞれ半オクターブほど動く）
4. 値を変えるたびに鍵盤を弾き直し、チューナーか基準の楽器と比べる

### 8. 保存する
```
GoTekで自分用プリセットを挿入 → PARAM → 11 → 1〜3 → ENTER
```

## よくある事故

| 事故 | 原因と対策 |
|---|---|
| 音程を合わせたのに、録り直したら戻った | [77]=oF で録ると [67]・[68] も標準に戻る。音程合わせは最後に |
| 録った音がすぐ消える・こもる | 手順2を飛ばして、前の音色のProgramで鳴っている |
| MirageBlankDisk.hfe に保存してしまった | 空ディスクでなくなる。保存は自分用プリセットへ |

その他の症状 → [困ったとき](08-troubleshooting.md)

---

[← 前：保存とプリセット管理](05-save-and-presets.md)　｜　[README](../../README.md)　｜　[次：61鍵で弾く →](07-play-61-keys.md)
