[中文](README.md) · [English](README.en.md) · **日本語**

# eraDSH

DeepSeek Harness 上の AI が Emuera / Era のゲームを **きちんと読み取り、実際に操作できる**ようにします。

スクリーンショットから座標を推測したり、キーボード入力を模擬したりはしません。ブリッジはエンジンの表示バッファ・実際のボタン・入力要求を直接読み取り、操作をエンジン自身に実行させます。

プラグインのタイトルと説明は DSH の表示言語に追従します（简体中文 / English / 日本語）。このリポジトリには [中文](README.md)、[English](README.en.md)、[日本語](README.ja.md) の 3 つの README があります。

## できること

| 機能 | 内容 |
| --- | --- |
| 観測 | 本文、現在押せるボタン、入力の種類（数値 / 文字列 / Enter）、クライアント領域のスクリーンショット |
| 操作 | ボタンを押す、値を入力する、Enter を押す。各ステップに観測 ID が付き、古い画面に対する操作は拒否されます |
| 自動進行 | `advance` は Enter を連続して送って地の文を進め、判断が必要な箇所では理由を示してすぐ止まります |
| コンテキスト節約 | 読み込みログの除外、装飾行と重複行の折りたたみ、差分観測、行カーソル。数十 KB の 1 画面が数 KB になり、実際のデュエル画面ではさらに半分になります |
| 複数エンジン | .NET Framework の Emuera、および Emuera.NET / Lazyloading EE のような .NET 8 単一ファイル配布 |
| 2 つの実行方式 | その場で実行（アセットの多いゲームを複製しない）か、隔離コピー（実際のセーブに触れない） |
| どこからでも使える | `era_bridge` と 2 つのスキルは Host レベルで登録されるため、標準モード・Era モード・自作プリセットのどれからでも、プリセットを切り替えずに呼び出せます |
| 同梱スキル | `era-bridge`（プレイとツールの手引き）と `era-dev`（このリポジトリの開発手引き）。必要になったときだけ読み込まれ、カタログでは 1 行だけ占めます |
| プリセット | **Era モード**：プレイ手引き＋自律プレイ規約。**Era 開発モード**：標準モードの全ツール＋開発手引き |

## プリセット

| プリセット | 向いている用途 | ツール構成 |
| --- | --- | --- |
| Era モード（`era`） | 1 回プレイする：観測、クリック、自律プレイ | persona に完全なプレイ手引きを内蔵し、ツールは絞り込み（Web 検索・サブエージェント・プラグインマーケットなし） |
| Era 開発モード（`era-dev`） | このプラグインの開発とデバッグ：スクリプト変更、ブリッジのビルド、回帰テスト | 標準モードと同じプラグイン一覧に、開発用 persona を追加 |

どちらのプリセットも `era_bridge` をマウントしません。ツールとスキルは Host レベルのプラグインが登録し、すべてのプリセットが同じ 1 つを共有します。プリセットが決めるのは persona とツール一覧の広さだけです。

## 動作要件

| 項目 | 要件 |
| --- | --- |
| OS | Windows（Emuera もブリッジも Windows x86 / x64） |
| ランタイム | .NET Framework 4（Windows 10/11 に同梱） |
| スクリプト | Windows PowerShell 5.1 |
| .NET 8 Desktop Runtime | ゲームが .NET 8 版エンジンを使う場合のみ |
| .NET SDK | .NET 8 アダプターを最初にビルドするときのみ。以降はビルド済み DLL を再利用 |
| DSH | プラグインとして使う場合のみ |

ネットワーク接続も npm 依存も不要で、SDK がなくても .NET Framework エンジンは動きます。

## インストール

> `dsh plugin` には `--profile <名前>` が必須です。付けないと `required option '--profile <name>' not specified` で失敗します。以下では `web` を使います。名前は環境変数 `DSH_PROFILE` の値です（DSH セッションで `$env:DSH_PROFILE` を実行すると確認できます）。

### DSH プラグインとして（GitHub から）

```powershell
dsh plugin --profile web add github:ChaosKo/eraDSH
```

インストール後に `dsh web` を再起動してください。起動時に DSH は `dsh.bundle` を宣言した新しい依存をプロファイルの bundle として登録します（Web UI のプラグイン管理で有効になっていることも確認できます）。

新しいバージョンへの更新:

```powershell
dsh plugin --profile web remove dsh-era-bridge
dsh plugin --profile web add github:ChaosKo/eraDSH
```

### ローカル開発

```powershell
dsh plugin --profile web add C:\path\to\eraDSH
```

リンクインストールでは、スクリプトの変更は次回の呼び出しで反映されます。[ツールエントリ](<index.js>) のような Host モジュールは再読み込みが必要です（インストール済みモジュールを差し替える場合は通常 `dsh web` の再起動が必要です。判断はインストール結果に従ってください）。[Core フックのソース](<bridge/net8/EraBridgeHook/StartupHook.cs>) を変更した場合は、次のビルドがソースのマーカーを検証して自動で再コンパイルします。古い DLL を読み込んだまま起動しているゲームインスタンスを再利用しないでください。Era プリセットの新しいリビジョンは新しいセッションで検証してください。既存のセッションは自動では切り替わりません。

### プラグインを使わない場合

`scripts/` の PowerShell クライアントは単体でも使えます。手作業のデバッグやスクリプト化したテストに向いています。

## クイックスタート

まずゲームの場所を伝えます（1 回だけ。以降は省略できます）:

```text
era_bridge({ action: "build", gameRoot: "D:/Games/SomeEraGame" })
era_bridge({ action: "open" })                 # 起動の受領だけを返し、IPC や最初の画面は待たない
era_bridge({ action: "observe" })              # pending=true の間は上限付きで観測を続ける
era_bridge({ action: "observe" })              # canAct=true になるまで待ち、本文とボタンを読む
era_bridge({ action: "act", kind: "choose", choiceId: "<ボタン id>", observationId: "<操作可能な観測の observationId>" })
era_bridge({ action: "advance", maxSteps: 20 })   # 地の文を Enter で進め、判断が必要な箇所で止まる
era_bridge({ action: "close" })
```

`build` の後は `sessionFile` を省略できます。ツールが直近のセッションを覚えています。コンテキスト消費を抑えた読み方は次のとおりです:

```text
era_bridge({ action: "observe", sinceObservationId: "<前回の observationId>" })  # 差分だけ
era_bridge({ action: "observe", sinceCursor: 120 })                             # 120 行目以降を読む
```

`ok=true` や `attached=true` は入力可能を意味しません。`canAct=true` を待ってください。通常の再描画では判断用の資格情報は失効しませんが、消費済み・世代交代済みの入力要求は拒否されます。タイムアウトで結果が不明なときは、actionId を変えて盲目的に再送しないでください。詳しくは [0.3.1 ブリッジプロトコル](<docs/bridge-protocol.md>) を参照してください。

ツールの既定は `render="compact"` です。レイアウトだけの行は `▦(幅)`、連続する重複行は `行 ×N`、長い同一文字の連続は `文字×N` に畳まれ、診断フィールドは省かれます（実際のデュエル画面で 55.8% 削減、カード名と構造は保持）。原文が必要なら `render="full"` を渡してください。`scripts/Invoke-Bridge.ps1` を直接使う場合の既定は今も `full` で、`-Render compact` を付けたときだけ圧縮されます。

## 設定

通常は設定不要です。ゲームフォルダは現在の作業ディレクトリ、エンジンはその中から自動検出、実行方式はその場で実行です。

| 値 | 解決順 |
| --- | --- |
| ゲームフォルダ | `-GameRoot` → `ERADSH_GAME_ROOT` → `erabridge.config.json` の `gameRoot` → 現在の作業ディレクトリ |
| エンジン | `-EngineExecutable` → `ERADSH_ENGINE_EXE` → 設定値 → フォルダ内の自動検出 |
| 実行方式 | `-RuntimeMode` → `ERADSH_RUNTIME_MODE` → 設定値 → `inplace`（その場） / `copy`（隔離コピー） |

`inplace` は実際の `Sav` に書き込みます。そのため inplace のビルドはこのゲームの `Sav` のスナップショットを残します。内容が変わらなければ再利用し、変わったときだけコピーし直します。場所は `~/.dsh/era-bridge/sav-snapshots/<ゲーム名>-<パスハッシュ>/sav` です（ビルド結果の `savBackupPath` / `savBackupFiles` / `savBackupReused` がこれを指します）。強制的に撮り直すには `-RefreshSavBackup`、省略するには `-NoSavBackup` を渡します。

`erabridge.config.example.json` はテンプレートです。`erabridge.config.json` にコピーして記入してください（このファイルは git の管理外です）。検出ルールと対応範囲は [docs/engine-detection.md](docs/engine-detection.md) にあります。

> `inplace` はブリッジのセッションが実際のセーブに書き込むという意味です。実験の前に `Sav/` をバックアップするか、明示的に `-RuntimeMode copy` に切り替えてください。

## ドキュメント

| ファイル | 内容 |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | コンポーネント、2 種類のホスト、プロトコルフィールド、エラーコード、上限 |
| [docs/engine-detection.md](docs/engine-detection.md) | エンジンの分類と選択順、実行時の要件 |
| [docs/engine-compatibility.md](docs/engine-compatibility.md) | エンジンごとの実測マトリクス、今後の計画 |
| [docs/observation-cost.md](docs/observation-cost.md) | 観測コストの実測：バッファ増加、返却サイズ、フィルタと差分の効果 |
| [TEST-REPORT.md](TEST-REPORT.md) | 実測レポートと失敗記録 |
| [PLAN.md](PLAN.md) | 設計と段階ごとの受け入れ条件 |
| [tests/README.md](tests/README.md) | テストスクリプトの説明 |

## 既知の制限

- Windows 専用です。DSH を Linux で動かす場合は別のバックエンドが必要です。
- 数値選択の実測が最も充実しています。文字列・単一キー・制限時間付き入力の検証は薄めです。
- 長い 1 行には行内の文字カーソルがまだありません。切り詰めた行を完全に復元できるとは主張できません。
- グラフィックパネル、手動引き継ぎ UI、DSH の権限とキャンセルの連携は未実装です。
- Era の各分岐ごとにメンバー表を保守していません。エンジンを変える場合は再検証が必要です。

## ライセンス

[MIT](LICENSE)。ゲーム・エンジン・素材はこのリポジトリには含まれません。
