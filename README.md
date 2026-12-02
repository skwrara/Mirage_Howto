# Ensoniq Mirage DSK-8 How To（使い方マニュアル）

Ensoniq Mirage DSK-8 の音色の読み込み・編集・保存と、サンプリングの実践マニュアルです。
演奏まわりの機能（MIDI、シーケンサー）は扱いません。

- **機種**：Ensoniq Mirage DSK-8（フロッピードライブを **GoTek**＝USBメモリ式に交換した個体）
- **OS**：標準OS（純正の Mirage OS）。音作り用OSの MASOS は、作り込み編で扱います
- **読者**：Mirageを演奏や音作りに使う、鍵盤奏者・ミュージシャン

---

## ルート1：基本（読み込む・編集する・保存する）

| | ページ | できること |
|---|---|---|
| 1 | [Mirageのしくみ](docs/basics/01-how-it-works.md) | 音色とディスクの階層構造、Lower/Upper、パネル操作の型 |
| 2 | [GoTekとディスク](docs/basics/02-gotek-and-disks.md) | GoTekの操作、USBメモリの中身、ファイル管理とバックアップ |
| 3 | [音色を読み込む](docs/basics/03-load-sounds.md) | ライブラリの読み込み、Program切り替え、Splitなしで61鍵に鳴らす |
| 4 | [音色を編集する](docs/basics/04-edit-sounds.md) | 編集の型、よく触るパラメーター、Programの複製 |
| 5 | [保存とプリセット管理](docs/basics/05-save-and-presets.md) | 保存、自分用プリセットの作り方、管理のルール |

## ルート2：サンプリング

| | ページ | できること |
|---|---|---|
| 6 | [はじめての録音](docs/basics/06-first-recording.md) | 1つの音を録って、弾いて、保存する（印刷用） |
| 7 | [61鍵で弾く](docs/basics/07-play-61-keys.md) | 録った音を61鍵で。Lower/Upperに高低2音を録って音質を上げる |
| 8 | [困ったとき](docs/basics/08-troubleshooting.md) | 症状から原因と対処を探す |
| — | [早見表](docs/basics/quick-reference.md) | 手順と設定を1ページに（印刷用） |

**印刷するなら**：「はじめての録音」と「早見表」。

## ルート3：作り込み

どこから読んでも構いません。

| ページ | できること |
|---|---|
| [音質と音程のしくみ](docs/deep/01-sample-rate-and-pitch.md) | もっと長く録る、高音をきれいに録る。サンプリング周波数とUnityキーの関係 |
| [ループ](docs/deep/02-loops.md) | 音を伸ばす、フレーズをくり返す、録った音からシンセの音を作る |
| [音作りのアイデア](docs/deep/03-sound-design.md) | 4つの鳴らし方、コーラス、タッチ、ローファイ、半速録音、逆再生 |
| [マルチサンプリング：しくみと手順](docs/deep/04-multisampling.md) | 最大16音を鍵盤に並べる |
| [マルチサンプリングのレシピ](docs/deep/05-multisampling-recipes.md) | 61鍵に4音、ドラムキットなど |
| [MASOS](docs/deep/06-masos.md) | 音作り用のOSとは何か。GoTekでの切り替え方 |
| [MASOSで波形を編集する](docs/deep/07-masos-editing.md) | 逆再生、フェード、コピー、2つの波形を混ぜる |

## 調べるとき

| ページ | 内容 |
|---|---|
| [パラメーター一覧](docs/reference/01-parameters.md) | すべての番号の意味。どんなときに使うか、どうなるか、関係する番号 |
| [用語集](docs/reference/02-glossary.md) | マニュアルに出てくる言葉 |
| [ワークシート](docs/reference/03-worksheets.md) | 録音メモ、マルチサンプリング計画シート、鍵盤番号表、ページと時間の換算表 |

---

## やりたいことから探す

| やりたいこと | ページ |
|---|---|
| ライブラリの音色を読み込みたい | [音色を読み込む](docs/basics/03-load-sounds.md) |
| 自分用のプリセットを作りたい | [保存とプリセット管理](docs/basics/05-save-and-presets.md) |
| とにかく1音録って弾きたい | [はじめての録音](docs/basics/06-first-recording.md) |
| 61鍵ぜんぶで弾きたい | [61鍵で弾く](docs/basics/07-play-61-keys.md) |
| 音が鳴らない、変な音になる | [困ったとき](docs/basics/08-troubleshooting.md) |
| もっと長く録りたい・音質を上げたい | [音質と音程のしくみ](docs/deep/01-sample-rate-and-pitch.md) |
| 音を伸ばしたい | [ループ](docs/deep/02-loops.md) |
| 音を厚く・表情豊かにしたい | [音作りのアイデア](docs/deep/03-sound-design.md) |
| 逆再生したい | [音作りのアイデア](docs/deep/03-sound-design.md#reverse) |
| ドラムキットを作りたい | [マルチサンプリングのレシピ](docs/deep/05-multisampling-recipes.md#drums) |
| MASOSに切り替えたい | [MASOS](docs/deep/06-masos.md#switch) |
| 番号の意味を知りたい | [パラメーター一覧](docs/reference/01-parameters.md) |

---

## このマニュアルの状態

- サンプリングの基本（6・7）は実機で確認済みです。作り込み（ルート3）は資料をもとにした草稿で、実機での確認はこれからです
- Ensoniqの資料（Musician's Manual、Advanced Sampler's Guide）と GoTekキットの説明書をもとに書き起こしています。資料どうしで食い違う箇所は Advanced Sampler's Guide に合わせています
- 誤りや、実機で動きが違った点があれば、Issue でお知らせください
