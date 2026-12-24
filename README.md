<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_LxiEvent - LXI Event Messaging & Event Logs 拡張エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Released-brightgreen.svg)]()

## 📖 概要

**TermAddIn_LxiEvent** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **LXI 拡張機能（Extended Functions）の LXI Event Messaging および LXI Event Logs 専用エクステンション（`TermAnalysis.LxiEvent`）** です。

BNC トリガケーブルなどのハードウェア配線を敷設することなく、Ethernet（LAN）上の UDP マルチキャスト（標準 `224.0.23.159:5044` / IPv6 マルチキャスト）および UDP ユニキャストを用いて、 **複数 LXI 計測器へのイベント同期トリガ送出（`LAN0`〜`LAN7`・カスタム EventID）、機器側イベントの受信待機、および LXI Event Logs（`/lxi/eventlog` 生 XML）の取得** を Excel シーケンスから実行できます。

> [!NOTE]
> **利用前提およびライセンス体系**  
> 本エクステンションは [TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) 上で動作する選択購入型の独立エクステンションとして提供しています。  
> ライセンスは **`TermAddIn_LxiEvent` 個別ライセンス（一括 ¥32,000 / 月額 ¥3,000 / 週額 ¥1,000・税別）** です（ライセンス未配置時は 10 分間の期間限定試用モードで動作します）。

---

## ✨ 主な機能・特徴

1. **LXI 標準 LAN イベントパケットの Pure C# UDP 実装**
   * LXI 規格フォーマット（マジック `"LXI"` ＋ Domain ＋ EventID 16B［`LAN0`〜`LAN7` 等］＋ SequenceNumber ＋ TimestampSeconds / Nanoseconds ＋ Flags ＋ 任意ペイロード）を `.NET` 標準の `UdpClient`（IPv4 / IPv6 対応）で完結処理します。
2. **配線レスでの複数機器イベント同期トリガ ＆ タイムアウト付き受信待機**
   * PC から複数台の LXI 計測器へ LAN イベントを一斉送出できるほか、計測器が発報した測定完了イベントやアラームイベントをタイムアウト付きで待機し、受信情報（`EventID,Timestamp,SourceEndpoint,Data`）を変数へ格納できます。
3. **LXI Event Logs の自動取得（HTTP / HTTPS）**
   * LXI Event Logs 対応機器（`http(s)://<Host>/lxi/eventlog`）からイベント履歴の生 XML 文字列を取得し、変数およびワークバッファへ格納できます。
4. **`LxiSync` 等の他 LXI 拡張とのシームレス連携**
   * [TermAddIn_LxiSync](https://github.com/Monaca-App/TermAddIn_LxiSync) で算出した未来時刻文字列をデータペイロードとして送信するなど、他 LXI 拡張と組み合わせた同期シーケンスを構築できます。
5. **`TermEmulator` 仮想スレーブ ＆ サンプル 4 点セット同梱**
   * **サンプル CSV（`*.csv`）・生成 AI プロンプト（`*_prompt.md`）・実行ボタン付き Excel サンプルブック（`*.xlsx`・ActiveX 非依存）・TermEmulator 用プロファイル（`*.temu.xml`）の 4 点セット（全 3 機種）** を標準同梱しています。 **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** の `LxiEvent` 仮想スレーブ（`TermAddIn_LxiEvent.License` 相互共用）および **[c2c](https://github.com/Monaca-App/c2c)** の UDP モニターと組み合わせて検証できます。

---

## 🖥️ GUI 画面の構成と操作方法

TermAddIn メイン画面の **[通信モード(M)]** で **LXI Event Messaging (UDP 5044)** を選択し、 **[通信ポート(C)] ➔ [プロパティ(P)]** を開くと、本エクステンション専用の **「LXI Event」タブ** が表示されます。

![TermAddIn_LxiEvent 通信設定画面](./Manual/LxiEvent/images/term_properties_lxievent.svg)

* **LAN イベント通信設定**: マルチキャストアドレス（既定 `224.0.23.159`）、UDP ポート（既定 `5044`）、IP 優先モード、イベントドメイン（既定 `0`）、およびタイムアウト（既定 `5000` ms）を設定します。
* **イベント送受信・ログ取得**: 接続後は `LxiEvent_Send` / `LxiEvent_Wait` / `LxiEvent_GetLog` コマンドで UDP マルチキャスト送受信および `/lxi/eventlog` XML 取得を実行できます。
* **詳細マニュアル**: 各設定項目の詳細および TermEmulator 仮想機器連携手順は、 **[LxiEvent アドイン取扱説明書](./Manual/LxiEvent/LxiEvent取扱説明書.Md)** を参照してください。

---

## 🔌 提供コマンド一覧（`LxiEvent_*`）

| コマンド名 | 主な役割・用途 |
| :--- | :--- |
| **`LxiEvent_Open`** | 指定アドレス・UDP ポート（既定 `224.0.23.159:5044`）・ドメイン（既定 `0`）で UDP イベントソケットを開設 |
| **`LxiEvent_Close`** | UDP イベントソケットを安全に停止し、マルチキャストグループを離脱 |
| **`LxiEvent_Send`** | 指定 `EventID`（`LAN0`〜`LAN7` やカスタム名）、任意 UTF-8 データ、フラグを送出（送信時 UTC 時刻を自動付与） |
| **`LxiEvent_Wait`** | 指定 `EventID`（空文字で任意イベント）の受信を待機し、`EventID,Timestamp,SourceEndpoint,Data` 形式で格納 |
| **`LxiEvent_GetLog`** | 指定ホストの `/lxi/eventlog` から LXI Event Log の生 XML 文字列を取得して格納 |

---

## 📦 同梱サンプル資材一覧（`Sample/LxiEvent/`）

実機なしでも `TermEmulator` の仮想スレーブと連携して動作確認できる **サンプル 4 点セット（全 3 機種）＋ AI 生成指示書（[`Sample/LxiEvent/指示書.txt`](./Sample/LxiEvent/指示書.txt)）** を同梱しています。

| 対象機器・用途 | サンプルマクロ (CSV) | Excel サンプルブック (XLSX) | AI 生成プロンプト (MD) | TermEmulator プロファイル (XML) |
| :--- | :--- | :--- | :--- | :--- |
| **Keysight N6705C** （DC パワーアナライザ / Event 同期） | [`Keysight_N6705C_Event.csv`](./Sample/LxiEvent/Keysight_N6705C_Event.csv) | [`Keysight_N6705C_Event.xlsx`](./Sample/LxiEvent/Keysight_N6705C_Event.xlsx) | [`Keysight_N6705C_Event_prompt.md`](./Sample/LxiEvent/Keysight_N6705C_Event_prompt.md) | [`Keysight_N6705C_Event.temu.xml`](./Sample/LxiEvent/Keysight_N6705C_Event.temu.xml) |
| **Pickering LXI マトリクススイッチ** （Event 連携） | [`Pickering_LxiSwitch_Event.csv`](./Sample/LxiEvent/Pickering_LxiSwitch_Event.csv) | [`Pickering_LxiSwitch_Event.xlsx`](./Sample/LxiEvent/Pickering_LxiSwitch_Event.xlsx) | [`Pickering_LxiSwitch_Event_prompt.md`](./Sample/LxiEvent/Pickering_LxiSwitch_Event_prompt.md) | [`Pickering_LxiSwitch_Event.temu.xml`](./Sample/LxiEvent/Pickering_LxiSwitch_Event.temu.xml) |
| **Rohde & Schwarz FSVA3000** （Event 同期スイープ） | [`RS_FSVA_Event.csv`](./Sample/LxiEvent/RS_FSVA_Event.csv) | [`RS_FSVA_Event.xlsx`](./Sample/LxiEvent/RS_FSVA_Event.xlsx) | [`RS_FSVA_Event_prompt.md`](./Sample/LxiEvent/RS_FSVA_Event_prompt.md) | [`RS_FSVA_Event.temu.xml`](./Sample/LxiEvent/RS_FSVA_Event.temu.xml) |

* **AI 一括生成指示書**: [`Sample/LxiEvent/指示書.txt`](./Sample/LxiEvent/指示書.txt)

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須アドイン** | [TermAddIn](https://github.com/Monaca-App/TermAddIn) (Excel VSTO アドイン) |
| **ランタイム** | .NET Framework 4.8 / Visual Studio 2010 Tools for Office Runtime（※ NI-VISA / Bonjour 不要） |
| **インターフェース** | Ethernet (UDP マルチキャスト `224.0.23.159:5044` / UDP ユニキャスト・IPv4/IPv6 対応) |
| **対応規格** | LXI Event Messaging Extended Function / LXI Event Logs Extended Function |

---

## 🔗 LAN（LXI 規格）独立エクステンション・ラインナップ

| カテゴリ | エクステンション | 主な対象プロトコル・用途 | 価格（税別・一括） | ページ |
| :---: | :--- | :--- | :---: | :---: |
| **基本通信 ①** | **`TermAddIn_LxiRaw`** | SCPI Raw Socket (`5025`) ＋ バイナリブロック転送 | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiRaw) |
| **基本通信 ②** | **`TermAddIn_LxiVxi11`** | VXI-11 (ONC RPC / `111`) ＋ 帯域外 STB・Clear・Trigger・Lock | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiVxi11) |
| **基本通信 ③** | **`TermAddIn_LxiHiSlip`** | HiSLIP (`4880` / 2ch) ＋ LXI 1.6 TLS 2.0 高速波形転送 | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) |
| **LXI 拡張 ①** | **`TermAddIn_LxiEvent`** *(本ページ)* | LXI Event Messaging (UDP `5044`) ＆ Event Logs | ¥32,000 | 本ページ |
| **LXI 拡張 ②** | **`TermAddIn_LxiSync`** | IEEE 1588 PTPv2 時刻同期監視 ＆ Wired Trigger Bus (WTB) | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiSync) |
| **運用拡張 ③** | **`TermAddIn_LxiMulti`** | 複数 LXI 計測器の同時セッション・エイリアス管理・並列クエリ | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiMulti) |

---

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/TermAddIn_LxiEvent/raw/main/Setup/TermAddIn_LxiEvent_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`TermAddIn_LxiEvent_Setup.zip`](https://github.com/Monaca-App/TermAddIn_LxiEvent/raw/main/Setup/TermAddIn_LxiEvent_Setup.zip)）が直接ダウンロードされます。展開後、`TermAnalysis.LxiEvent\setup.exe`（または `TermAnalysis.LxiEvent.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[TermAddIn 本体](https://github.com/Monaca-App/TermAddIn)** （`Term.Setup` および `TermAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/TermAddIn_LxiEvent_Setup.zip`](https://github.com/Monaca-App/TermAddIn_LxiEvent/raw/main/Setup/TermAddIn_LxiEvent_Setup.zip)（収録内容: `TermAnalysis.LxiEvent/setup.exe`, `TermAnalysis.LxiEvent/TermAnalysis.LxiEvent.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Term** をすべて終了します。
2. ダウンロードした **`TermAddIn_LxiEvent_Setup.zip`** を展開し、 **`TermAnalysis.LxiEvent/`** フォルダ内の **`setup.exe`** （または **`TermAnalysis.LxiEvent.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は共通インストール先（`C:\Program Files (x86)\Monaca_App_Store\Monaca Common\`）へ配置され、サンプル資材が `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\TermAddIn\LXI\LxiEvent\` へ導入されます。
3. インストール完了後、Excel（または `Term.exe`）を起動し、メイン画面の **`[通信モード]`** メニューから **`LXI Event`** が選択できることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」（または「コントロールパネル」の「プログラムと機能」）から **`Monaca TermAnalysis.LxiEvent`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（TermAddIn_LxiEvent）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`TermAddIn`）・`Term.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥32,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxievent) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥3,000** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxievent) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxievent) |

* ※ **ライセンスファイル名**: `TermAddIn_LxiEvent.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\TermAddIn_LxiEvent.License`（または `%USERPROFILE%\Desktop\Monaca\TermAddIn_LxiEvent.License`、`TermEmulator` 対応仮想スレーブと相互共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [TermAddIn 本体 README](https://github.com/Monaca-App/TermAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
