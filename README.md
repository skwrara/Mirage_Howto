# Ensoniq Mirage DSK-8 サンプリング・マニュアル

Ensoniq Mirage DSK-8 で、自分で録った音を鍵盤で弾くためのマニュアルです。
理屈は後回しにして、手を動かす順番で書いています。

- **機種**：Ensoniq Mirage DSK-8（フロッピードライブを **GoTek**＝USBメモリ式に交換した個体）
- **OS**：標準OS（純正の Mirage OS）。音作り用OSの MASOS は、作り込み編で扱います
- **読者**：鍵盤奏者・ミュージシャン。サンプラーを初めて触る人でも読めます

---

## ルートA：録って弾く（まずはここから）

上から順に読めば、録った音を61鍵で弾いて保存できるようになります。

| | ページ | できること |
|---|---|---|
| 1 | [しくみ](docs/basics/01-how-it-works.md) | UPPERとLOWER、GoTek、パネル操作など、最初に知っておく5つのこと |
| 2 | [はじめての録音](docs/basics/02-first-recording.md) | 1つの音を録って、鍵盤で弾いて、保存する（印刷用） |
| 3 | [61鍵で弾く](docs/basics/03-play-61-keys.md) | 録った音を鍵盤全体で弾く。左右に2音録って、いい音で鳴らす |
| 4 | [保存とファイル管理](docs/basics/04-save-and-files.md) | 保存・呼び出し、GoTek、パソコンでのファイル管理とバックアップ |
| 5 | [困ったとき](docs/basics/05-troubleshooting.md) | 症状から原因と対処を探す |
| — | [早見表](docs/basics/quick-reference.md) | 1ページにまとめた手順と設定（印刷用） |

**印刷するなら**：「はじめての録音」と「早見表」の2ページ。

## ルートB：もっと作り込む

ルートAを一度やってから読んでください。どこから読んでも構いません。

| ページ | できること |
|---|---|
| [音質と音程のしくみ](docs/deep/01-sample-rate-and-pitch.md) | もっと長く録る、高音をきれいに録る。サンプリング周波数と元音キーの関係 |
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
| とにかく1音録って弾きたい | [はじめての録音](docs/basics/02-first-recording.md) |
| 61鍵ぜんぶで弾きたい | [61鍵で弾く](docs/basics/03-play-61-keys.md) |
| 録った音を保存したい・呼び出したい | [保存とファイル管理](docs/basics/04-save-and-files.md) |
| 音が鳴らない、変な音になる | [困ったとき](docs/basics/05-troubleshooting.md) |
| もっと長く録りたい・音質を上げたい | [音質と音程のしくみ](docs/deep/01-sample-rate-and-pitch.md) |
| 音を伸ばしたい | [ループ](docs/deep/02-loops.md) |
| 音を厚く・表情豊かにしたい | [音作りのアイデア](docs/deep/03-sound-design.md) |
| 逆再生したい | [音作りのアイデア](docs/deep/03-sound-design.md#reverse) |
| ドラムキットを作りたい | [マルチサンプリングのレシピ](docs/deep/05-multisampling-recipes.md#drums) |
| MASOSに切り替えたい | [MASOS](docs/deep/06-masos.md#switch) |
| 番号の意味を知りたい | [パラメーター一覧](docs/reference/01-parameters.md) |

---

## このマニュアルの状態

- ルートA（録って弾く）の内容は実機で確認済みです。ルートBは資料をもとにした草稿で、実機での確認はこれからです
- Ensoniqの資料（Musician's Manual、Advanced Sampler's Guide）と GoTekキットの説明書をもとに書き起こしています。資料どうしで食い違う箇所は Advanced Sampler's Guide に合わせています
- 誤りや、実機で動きが違った点があれば、Issue でお知らせください
