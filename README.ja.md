# VESPERFALL

[English](README.md) | [ภาษาไทย](README.th.md)

Unity 6(URP)で制作した、Windows向けのダークファンタジー系ソウルライクです。古いテレビにカートリッジを差し込むと、飾り気のない刀を一本だけ持った猿として目を覚まします。桜の下に続く千本鳥居を歩き、社の灯籠に火をともし、大桜の根を守る女剣士シラハと一対一で戦います。

**Windows版をダウンロード: [queyyz.github.io/vesperfall](https://queyyz.github.io/vesperfall/?lang=ja)**<br>zipを展開して `VESPERFALL.exe` を実行してください。インストールは不要です。

![彼岸花の中に立つシラハ](docs/boss.jpg)

| | |
|---|---|
| ![テレビとカートリッジのタイトル画面](docs/title.jpg) | ![桜の下の千本鳥居](docs/walk.jpg) |
| ![洞の前の社](docs/shrine.jpg) | ![桜の根の下の洞](docs/hollow.jpg) |

## ゲームの内容

- ボスは一人だけ。長い参道、セーブ地点が一つ、そして30分ほどかかることもある決闘
- シラハは最後まで刀一本で戦います。早い回避を誘うように太刀筋を遅らせ、斬りかかれば返してくる構えも使います。第二形態では刃が白く輝き、宙に残った太刀筋が時間をおいて再び開き、斬撃の線が洞全体を走り、姿を消しては花びらの中から現れます
- 第二形態のシラハは最大5回まで傷を癒します。その間に最大まで溜めた強攻撃を当てると、回復量が大きく減ります
- 刀一本の戦闘:連続斬り、溜め強攻撃、回避、致命の一撃、地上と空中の二つの技。構え続けて防ぐことはできず、攻撃に合わせて弾き、反撃します
- モーションキャプチャーをもとにした剣の動き
- シラハの声は日本語。文字と字幕はタイ語、英語、日本語に対応
- 出会い、第二形態、結末のカットシーン(すべてスキップできます)
- 古い日本の音楽をイメージしたオリジナル楽曲
- Low、Medium、High と、細かく調整できるグラフィック設定
- キーボードとマウス、またはゲームパッドに対応

![第二形態のシラハ](docs/boss2.jpg)

| 溜め強攻撃 | 弾き |
|---|---|
| ![溜め強攻撃](docs/heavy.jpg) | ![弾き](docs/parry.jpg) |
| **月断ち(空中の技)** | **第二形態で傷を癒すシラハ** |
| ![月断ち](docs/moons.jpg) | ![傷を癒すシラハ](docs/heal.jpg) |

左が Low、右が High です。

![LowとHighの千本鳥居](docs/quality.jpg)

## 遊ぶ前に

- DirectX 11 または 12 に対応したグラフィックカードと、64ビット版の Windows が必要です。動作確認は今のところノートPC一台だけです(RTX 4050、i5-13420H)。
- 初回は Windows の言語に合わせて始まります(日本語、タイ語、その他は英語)。言語は「設定」→「プレイ」で変更できます。
- ノートPCや古いグラフィックカードでは、始める前に同じ設定画面で **Low** を選んでください。
- コード署名をしていないため、Windows の SmartScreen が警告を出すことがあります。

## 操作

| 動作 | キーボードとマウス | ゲームパッド |
|---|---|---|
| 移動 / カメラ | WASD / マウス | 左 / 右スティック |
| 回避 | Space を短く押す | B を短く押す |
| 走る | Space 長押し | B 長押し |
| ジャンプ | F | A |
| 攻撃 | 左クリック | RB |
| 強攻撃(長押しで溜め) | Shift + 左クリック | RT |
| 弾き(攻撃が当たる瞬間に) | 右クリック | LB |
| 技(花摘み / 空中では月断ち) | Shift + 右クリック | LT |
| ロックオン | Q | R3 |
| 回復 / 調べる | R / E | X / Y |
| メニュー | Esc | Start |

「設定」→「操作方法」でキー配置を変更できます。

## 不具合の報告

[Issues](https://github.com/queyyz/vesperfall/issues) に、場所、起きたこと、使っていたグラフィック設定を書いてください。

## ソースコード

ソースコードは非公開です。このリポジトリにあるのは、ダウンロードページ、画像、クレジットだけです。ゲーム本体は [Releases](https://github.com/queyyz/vesperfall/releases/latest) からダウンロードできます。技術的な概要は [英語版の README](README.md#how-it-is-built) にあります。

## クレジット

制作:[queyyz](https://github.com/queyyz)

**担当(My Role):** クリエイティブディレクション、シーンデザイン、テストプレイ、不具合の発見、ゲームプレイへのフィードバック

**AIを活用した開発(AI-Assisted Development):** コードは Claude Code が書き、OpenAI Codex がレビューしました。

ボスのモデルは [6](https://sketchfab.com/Atahan3D) さんの ["SHIROVANA // The Pale Ronin"](https://sketchfab.com/3d-models/shirovana-the-pale-ronin-666bc975a87644fab6e2feb9b2d5cc88)([CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/))をもとにしています。公開版の剣の動きは Adobe Mixamo をもとにしています。シラハの声は COEIROINK:アンジーさん です。狐面の絵は、私のデザインをもとにAIで生成しました。その他の外部のモデル、テクスチャ、アニメーションは CC0、フォントは SIL Open Font License です。詳しくは [CREDITS.md](CREDITS.md) をご覧ください。

VESPERFALL はソウルライクというジャンルに影響を受けたオリジナルのゲームです。
