<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:〜)」と書く。
  - ボード独自の内容は、第9章以降に追加章として書く。
  - このコメントはプレビューには表示されない。消さずに残してよい。
-->

# Shrike-lite 開発手順書

| 項目 | 内容 |
|---|---|
| 対象ボード | Shrike-lite |
| 開発言語 | Python (MicroPython) |
| IDE・ツール | Thonny 5.0.1 |
| | Go Configure Software Hub  v6.56.002 |
| | Icarus Verilog v12-20220611 |
| SDK・ライブラリ | Shrike MicroPython v1.26.0-preview |
| 開発PCのOS | Windows 11 26H2 |
| 最終検証日 | 2026/12/08 |

## 改版履歴

| 版 | 日付 | 担当者 | 内容 |
|---|---|---|---|
| 0.1 | 2026/11/24 | 藤井 健 | 新規作成 |
| 0.2 | 2026/12/01 | 藤井 健 | 第 0 章、第 1 章、第 2 章作成 |
| 0.3 | 2026/12/01 | 藤井 健 | 第 3 章作成 |
| 0.4 | 2026/12/01 | 藤井 健 | 第 4 章作成 |
| 0.5 | 2026/12/04 | 藤井 健 | 第 0 章他チーム指摘反映修正 |
| 0.6 | 2026/12/07 | 藤井 健 | 第 7 章、第 8 章作成 |
| 0.7 | 2026/12/07 | 尾崎 圭祐 | 第 9 章作成 |
| 0.8 | 2026/12/07 | 尾崎 圭祐 | 第 5 章、第 6 章、第 11 章作成 |
| 0.9 | 2026/12/08 | 尾崎 圭祐 | 第 10 章作成 |
| 0.10 | 2026/12/09 | 尾崎 圭祐 | 内部レビュー指摘修正 |
| 0.11 | 2026/12/14 | 藤井 健 | 新卒レビュー指摘修正 |
---

## 0. 概要
本章では、この手順書でできること、手順書を進めるうえで必要な機材や前提知識、事前準備について記述する。  
### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->
本手順書は、初めて Shrike-lite を扱う人でも、記載された手順に従って開発環境を構築し、プログラムの作成・実行および基本的な動作確認を行うことができる手順書である。  
なお、手順の途中で不明点や問題が発生した場合は、[7. トラブルシューティング](#7-トラブルシューティング)を参照すること。  

### 0.2 必要な機材
本節では、手順書を進めるうえで必要な機材について記述する。  
| 品名 | 数量 | 備考 |
|---|---|---|
| Vicharak Shrike-lite | 1台 | 開発対象ボード |
| USB ケーブル (Type-C 、データ通信対応) | 1本 | 給電およびPCとのデータ通信に使用 |
| ブレッドボード・ジャンパワイヤ | 1式 | タクトスイッチの接続に使用 |
| タクトスイッチ | 1個 | ボタン入力の動作確認に使用 |

### 0.3 前提知識・事前準備
<!-- 既存の Git/GitHub 運用・Redmine 運用を参考に、前提とする知識と準備を書く -->
本節では、手順書を進めるうえで必要な前提知識の単語と必要な事前準備について記述する。  

#### 前提知識
- マイコン  
CPUやメモリ、入出力機能などを1つにまとめた小型コンピュータ。  
- FPGA (エフピージーエー)  
内部のデジタル回路をユーザーが自由に設計・変更できる集積回路。  
- Shrike-lite (シュライクライト)  
RP2040マイコンとFPGAを搭載した小型の開発ボード。  
マイコンによるソフトウェア制御とFPGAによるハードウェア制御の両方を利用できることが特徴。  
- MicroPython（マイクロパイソン）  
Python の文法をもとに、マイコンなどの組み込み機器でも動作するように作られたプログラミング環境。  
- REPL (レプル)  
Read-Eval-Print Loop の略称。入力したコマンドを読み込み、実行し、その結果を表示する処理を繰り返す対話型の実行環境。  
- Verilog (ベリログ)  
FPGAなどのデジタル回路を設計するために使用するハードウェア記述言語。  
- RTOS (アールティーオーエス)  
決められた時間内に処理を確実に終えることを重視して設計された OS

#### 事前準備
[0.2 必要な機材](#02-必要な機材)に記述されている機材を準備すること。  

## 1. 開発環境構築
本章では、 Shrike-lite を使用した開発を行うために必要なツール、ドライバのインストール、インストールできたことの確認について説明する。  
### 1.1 ツールのインストール
本節では、 Shrike-lite で MicroPython のプログラムを作成・編集・実行するための開発環境として、 Thonny のインストール手順を説明する。  
なお、本手順で記載するツールは 2026/12/04 のバージョン v6.56.002 のものを記載する。  
1. 下記リンクより、Thonny の公式サイトにアクセスし、 Thonny のインストーラーの最新版をダウンロードする。  
[Thonny 公式サイト](https://thonny.org/)   
1. ダウンロードしたインストーラーをダブルクリックする。  
![インストーラー画面](../images/S1_Install.png)  
1. Install for me only (recommended) をクリックする。  
![インストール設定画面](../images/S1_InstallSet.png)  
1. Next をクリックする。  
![セットアップネクストクリック画面](../images/S1_Setup-Thonny.png)  
1. I accept the agreement をクリックする。  
![ライセンス許諾画面](../images/S1_LicenseAgreement.png)  
1. Next をクリックする。  
![ライセンスネクストクリック画面](../images/S1_LicenseAgreementNext.png)  
1. Next をクリックする。  
![フォルダ場所ネクストクリック画面](../images/S1_SelectDestinationLocation.png)  
1. Next をクリックする。  
![スタートアップネクストクリック画面](../images/S1_SelectStartupMenuFolder.png)  
1. Create a desktop icon をクリックする。  
![ショートカット作成画面](../images/S1_SelectAdditionalTasks.png)  
1. Next をクリックする。  
![ショートカットネクストクリック画面](../images/S1_SelectAdditionalTasksNext.png)  
1. Install をクリックする。  
![インストールクリック画面](../images/S1_ReadytoInstall.png)  
    >確認：Great success! が表示されると、Thonny のインストールは成功。  
    ![インストール完了画面](../images/S1_ThonnyFinish.png)　　
1. Finish を押下して閉じる。  
![フィニッシュ押下画面](../images/S1_Finish.png)  

### 1.2 ドライバのインストール
本ボードでは、USB CDC による通信に Windows 標準ドライバが使用されるため、専用ドライバのインストールは不要とする。  

### 1.3 インストールできたことの確認
本節では、 Thonny のインストールの確認と初期設定、 Shrike-lite の接続確認、 MicroPython ファームウェアの書き込みを行い、開発環境が正常に動作することを確認する。  

#### 1.3.1 Thonny のインストール確認と初期設定
コントロールパネルを使用して、 Thonny が正常にインストールされているか確認する方法と Thonny 起動時の初期設定について説明する。
1. コントロールパネルを開く。  
![コントロールパネル画面](../images/S1_ControlPanel.png)  
1. 表示方法をクリックする。  
![表示方法クリック画面](../images/S1_ControlPanelDisplayClick.png)  
1. カテゴリをクリックする。  
![表示方法カテゴリ画面](../images/S1_ControlPanelCategory.png)  
1. プログラムをクリックする。  
![プログラムクリック画面](../images/S1_ControlPanelProgram.png)  
1. プログラムと機能をクリックする。  
![プログラムと機能クリック画面](../images/S1_ControlPanelFunc.png)  
1. 一覧から **Thonny 5.0.1** を探す。  
    >確認：一覧に Thonny 5.0.1 が表示されていれば、インストールは成功。  
    ![インストール確認画面](../images/S1_ControlPanelInstallCheck.png)  
1. Windows のデスクトップアイコンから Thonny を起動する。  
1. Language: を日本語にする。  
![初期言語設定画面](../images/S1_ThonnyLanguage.png)  
1. InitialSetting: を Standard にする。  
![初期設定画面](../images/S1_ThonnyInitialSetting.png)  
1. Let's go! をクリックする。  
![Let'sgo!クリック画面](../images/S1_ThonnyLetsGo.png)  
    >確認：Thonny の上部メニューが日本語で表示されていれば、言語設定は成功。  
    ![設定確認画面](../images/S1_LanguageSetting.png)  

#### 1.3.2 ボードの接続確認
デバイスマネージャーを使用して、 PC が USB 接続された Shrike-lite を正常に認識しているか確認する方法について説明する。  
1. Shrike-lite を PC に USB 接続する。  
1. PC が Shrike-lite を認識しているか、デバイスマネージャーを開いて確認する。  
![デバイスマネージャー検索画面](../images/S1_DeviceManager.png)  
1. USB 接続前には表示されていなかったデバイスマネージャーのポート（COM と LPT）を開き、Shrike-lite に対応する COM ポートが表示されていることを確認する。  
接続前  
![接続前画面](../images/S1_COMLPTBefore.png)  
接続後  
![接続後画面](../images/S1_COMLPT.png)  
    > 確認：Shrike-lite に対応する COM ポートが表示されていれば、PC によるボードの認識は成功。  

#### 1.3.3 Shrike 専用 MicroPython の書き込み
Shrike-lite で MicroPython のプログラムを実行するために必要な MicroPython のファームウェアを書き込む。  
なお、本手順で記載する MicroPython のファームウェアは 2026/12/04 のバージョン v1.0.0 のものを記載する。  
1. Shrike_lite の **BOOTボタン** を押しながら PC に USB 接続を行う。  
    > 注意： すでに PC と USB 接続されている場合は、一度 USB を外してから再接続すること。  
![BOOTボタン画像](../images/S1_BOOTButton.png)  
1. PC に RPI-RP2 のドライブが表示される。  
![RPI-RP2ドライブ画面](../images/S1_ExplorerRPIRP2.png)  
1. ドライブを開き、 INDEX.HTM と INFO_UF2.TXT の二つのファイルがあることを確認する。
![BOOTSELモード確認画面](../images/S1_BOOTSELMODE.png)
    >確認： INDEX.HTM と INFO_UF2.TXT が存在する場合、BOOT ボタンを押しながらの接続は成功。  
1. 次のリンクから Shrike 公式 GitHub の Releases ページ にアクセスする。  
[Shrike 公式 GitHub](https://github.com/vicharak-in/shrike/releases)  
1. Assets から **Shrike-lite-micropython.uf2** をダウンロードする。  
![ShrkeMicroPythonダウンロード画面](../images/S1_ShrikeMicroPythonDownLoad.png)  
1. ダウンロードした Shrike-lite-micropython.uf2 を RPI-RP2 にコピーする。  
![RPI-RP2コピー画面](../images/S1_MicroPythonCoppy.png)  
    >注意：コピーが完了すると、RPI-RP2 のドライブが自動的に切断され、エクスプローラーが閉じられるのは正常な動作のため、再接続する必要はなし。
1. Thonny を起動する。  
1. 上部のタブからツールをクリックする。  
![ツールクリック画面](../images/S1_ThonnyTool.png)  
1. 開かれた項目からオプションをクリックする。  
![オプションクリック画面](../images/S1_ThonnyOption.png)  
1. Thonny オプションのインタプリタをクリックする。  
![インタプリタクリック画面](../images/S1_ThonnyInterpreter.png)  
1. どのインタプリタを使用してコードを実行しますか？の項目で MicroPython(RP2040) を選択する。  
![インタプリタ選択画面](../images/S1_OptionSelectCode.png)  
1. ポートまたは WebREPL の項目で Shrike-lite に割り当てられた COM ポートを選択する。  
![ポート選択画面](../images/S1_PortSelect.png)  
1. OK をクリックする。  
![オプションOKクリック画面](../images/S1_OptionOK.png)  
    >確認：Thonny の右下に MicroPython (RP2040) と選択した COM ポート番号が表示されていれば、インタプリタの設定は成功。  
    ![インタプリタ設定確認画面](../images/S1_interpreterSetCheck.png)  
1. 上部のタブからファイルをクリックする。  
![ファイルクリック画面](../images/S1_FileSelect.png)  
1. 新規ファイルをクリックする。  
![新規ファイル作成画面](../images/S1_NewFileCraft.png)  
1. 作成したファイルに次のコードを記載する。  
    ```python
    import shrike
    print(shrike)
    ```
1. 画面上部のツールバーから緑色の再生ボタンの現在のスクリプトを実行をクリック。または F5 キーを押下して実行する。  
![実行押下箇所画面](../images/S1_ThonnyRun.png)  
    >確認：シェルに <module 'shrike' from 'shrike.py'> と表示されれば、Shrike モジュールが正常に読み込まれ、Thonny と Shrike-lite 間の通信ができているため、成功。  
    ![書き込み確認画面](../images/S1_ShrikeOK.png)  

## 2. シリアルターミナルの使い方
本章では、PC とマイコン間でシリアル通信を行い、コマンドの送信や実行結果の確認を行う方法について説明する。  
本ボードでは、一般的なシリアルターミナルの代わりに Thonny のシェルを使用し、REPL（対話型実行環境）を通じてマイコンとの通信を行う。  
### 2.1 使用するツールと接続方法
本節では、 REPL を使用するために必要なツールと、 Shrike-lite と PC の接続方法について説明する。  

#### 2.1.1 必要なツール  
| 必要なツール |
| ------ |
| Thonny |

#### 2.1.2 接続方法
1. Shrike-lite を PC を USB 接続する。  
1. Thonny を起動する。  
1. 上部のタブからツールをクリックする。  
![ツールクリック画面](../images/S1_ThonnyTool.png)  
1. 開かれた項目からオプションをクリックする。  
![オプションクリック画面](../images/S1_ThonnyOption.png)  
1. Thonny オプションのインタプリタをクリックする。  
![インタプリタクリック画面](../images/S1_ThonnyInterpreter.png)  
1. Thonny のインタプリタが「 MicroPython (RP2040) 」に設定されていることを確認する。  
![インタプリタ選択画面](../images/S1_OptionSelectCode.png)  
1. 接続先のポートが　Shrike-lite　に対応する COM ポートになっていることを確認する。  
対応する COM ポートの確認は[1.3 インストールできたことの確認](#13-インストールできたことの確認)の「ボードの接続確認」を参照。  
![ポート選択画面](../images/S1_PortSelect.png)  
  >確認：Thonny のシェルに「>>>」が表示されていれば、Shrike-lite との接続は成功。  
  ![接続確認画面](../images/S1_ConnectCheck.png)  


### 2.2 通信設定(ポート、ボーレートなど)
本節では、 Shrike-lite と PC 間の通信に使用する設定項目について説明する。  
| 設定項目 | 設定内容 |
| ------- | ------- |
| インタプリタ | MicroPython（RP2040）|
| ポート | Shrike-lite に割り当てられた COM ポート |
| ボーレート | 設定不要(※) |
| 通信方式 | USB CDC (仮想シリアルポート) |

※ USB CDC による通信では、ボーレートを手動で設定する必要はない。  

### 2.3 動作確認
本節では、 REPL を使用して Shrike-lite に Python コマンドを送信し、正常に実行されることを確認する。  
Thonny のシェルに以下のコマンドを入力する。  
```python
print("Hello Shrike-lite")
```
> 確認：Enter キーを押下した後、シェルに「Hello Shrike-lite」と表示されれば、REPL によるマイコンとの通信は成功。  
![REPL確認画面](../images/S1_REPLCheck.png)  

## 3. プロジェクト作成
本章では、 Thonny を使用して Shrike-lite 向けの Python プログラムを作成し、 PC 上に保存したプログラムをボードへ転送して実行するまでの手順について説明する。  
また、ボード起動時にプログラムを自動実行するためのファイル構成についても説明する。  
### 3.1 新規プロジェクトの作成
本節では、 Thonny を使用して Shrike-lite で実行する Python プログラムを作成し、 PC 上に保存した後、ボードへ転送する手順について説明する。  
#### 3.1.1 新規ファイルの作成と PC への保存
1.  Thonny を起動する。  
1. 上部のタブからファイルをクリックする。  
![ファイルクリック画面](../images/S1_FileSelect.png)  
1. 新規ファイルをクリックして新しいファイルを作成する。  
![新規ファイル作成画面](../images/S1_NewFileCraft.png)  
1. 上部のタブからファイルをクリックする。  
![ファイルクリック画面](../images/S1_FileSelect2.png)  
1. 名前を付けて保存をクリックする。  
![名前を付けて保存画面](../images/S1_NewFileSave.png)  
    >注意：マイコンをつないだままだと「どこに保存しますか？」が表示されるため、このコンピュータを選択する。  
![コンピュータ保存画面](../images/S1_ComputerSave.png)  
1. 任意の保存場所を指定する。  
![ファイル保存先画面](../images/S1_FileLocate.png)  
1. 任意のファイル名を入力する。  
![ファイル名入力画面](../images/S1_FileName.png)  
    >注意：ファイル名に日本語を使用すると、正常に動作しない場合があるため、半角英数字での入力を推奨する。
1. 保存をクリックする。  
![ファイル保存画面](../images/S1_FileSave.png)  

#### 3.1.2 ボードへのファイル転送
1. Shrike-lite を PC を USB 接続する。  
1. Thonny を起動する。  
1. 上部のタブから表示をクリックする。  
![表示クリック画面](../images/S1_ThonnyDisplay.png)  
1. 開かれた項目からファイルをクリックする  
![ファイルクリック画面](../images/S1_ThonnyFile.png)  
    >確認：Thonny の左側に「ファイル」パネルが表示されていれば成功。  
    ![ファイル設定確認画面](../images/S1_ThonnyFileSetting.png)  
1. 接続先のポートが Shrike-lite に対応する COM ポートになっていることを確認する。  
   接続方法は [2.1 使用するツールと接続方法](#21-使用するツールと接続方法)の「接続方法」を参照  
1. PC 側のファイル一覧から、ボードに保存する Python ファイルを右クリックする。  
![作成ファイルクリック画面](../images/S1_CraftFileClick.png)  
1. 「/にアップロード」をクリックする。  
![ファイルアップロードクリック画面](../images/S1_FileUpload.png)  
    >注意：ファイルをアップロード前に必ずマイコン上で実行中のプログラムが止まっていることを確認すること。  
    
    >確認：Thonny 左側のボード側ファイル一覧に、アップロードしたファイル名が表示されていれば、転送は成功。  
    アップロード前  
    ![アップロード前画面](../images/S1_FileUploadBefore.png)  
    アップロード後  
    ![アップロード後画面](../images/S1_FileUploadAfter.png)  

### 3.2 プロジェクトの構成(フォルダ・ファイルの役割)
本節では、Python プロジェクトを構成するフォルダやファイルの役割について説明する。  
プログラムを機能ごとにファイルへ分割することで、処理の見通しをよくし、管理しやすい構成にすることができる。  
各ファイルの役割を次に示す。  
| ファイル | 役割 |
| ------- | ---- |
| boot.py | ボード起動時に実行される初期設定や初期化処理を記述するファイル。 |
| main.py | boot.py の実行後に自動実行されるメインとなる処理を記述するファイル。 |
| その他の .py ファイル | 機能ごとに分割した処理を記述するファイル。他の Python ファイルから読み込んで使用する。 |

## 4. コーディング・ビルド・書込み(RTOSなし)
<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->
本章では、 Shrike-lite を使用して4つの題材を通じ、 MicroPython による GPIO 制御、ボタン入力、 REPL を利用したシリアル出力、タイマ割込みなど、マイコン制御の基本的な使い方を学習する。  
### 4.1 題材1:LED点滅
本節では、Shrike-lite 基板上の LED を使用して、一定間隔で点灯と消灯を繰り返すプログラムを作成する。  
なお、 Shrike-lite 基板上にある LED を使用するため、配線は不要とする。  
1. Shrike-lite を PC に USB 接続する。  
1. Thonny を起動する。  
1. ファイル名を main.py として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
   >注意： すでに main.py が作成されている場合は、新たに作成する必要はない。
1. main.py に、次に記載するプログラムのみを記述する。
    ```python
    from machine import Pin
    import time

    # GPIO4 を出力モードに設定
    led = Pin(4, Pin.OUT)

    # LEDの点滅を繰り返す
    while True:
        led.value(1)       # GPIO を HIGH にして LED 点灯
        time.sleep(0.5)    # 0.5 秒待機
        led.value(0)       # GPIO を LOW にして LED 消灯
        time.sleep(0.5)    # 0.5 秒待機
    ```
1. 記述した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
    >確認：Shrike-lite 基板上の LED が 0.5 秒間隔で点灯・消灯を繰り返していれば成功。  
    ![LED箇所画像](../images/S1_LED.png)  
    >注意：プログラムを停止する場合は、 Thonny 下部のシェルをクリックし、Ctrl キー + C キーを押下する。 

### 4.2 題材2:ボタン入力
本節では、Shrike-lite にボタンを接続し、ボタンを押している間だけ基板上の LED が点灯するプログラムを作成する。  
1. タクトスイッチとマイコンを接続するためにジャンパワイヤを次の図のように配線する。  
![タクトスイッチ配線図](../images/S1_ButtonLine.png)  
1. Shrike-lite を PC に USB 接続する。  
1. Thonny を起動する。  
1. ファイル名を main.py として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
   >注意： すでに main.py が作成されている場合は、新たに作成する必要はない。
1. main.py に、次に記載するプログラムのみを記述する。
    ```python
    from machine import Pin
    import time

    # GPIO6 を入力、内部プルアップに設定
    button = Pin(6, Pin.IN, Pin.PULL_UP)

    # GPIO4 を出力モードに設定
    led = Pin(4, Pin.OUT)

    while True:
        # ボタンの現在の状態を取得
        current = button.value()

        # ボタンが押されている場合は LED を点灯
        if current == 0:
            led.value(1)
        # ボタンが押されていない場合は LED を消灯
        else:
            led.value(0)

        # チャタリングによる誤検出を抑えるため 50ms 待機
        time.sleep(0.05)
    ```
1. 記述した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
    >確認：ボタンを押下している間、 Shrike-lite 基板上の LED が点灯していれば成功。  
    ![LED箇所画像](../images/S1_LED.png)  
    >注意：プログラムを停止する場合は、 Thonny 下部のシェルをクリックし、Ctrlキー + C キーを押下する。  

### 4.3 題材3:UART出力
本節では、タクトスイッチの押下回数をカウントし、 MicroPython の print() を使用して Thonny のシェルに表示するプログラムを作成する。  
1. タクトスイッチとマイコンを接続するためにジャンパワイヤを次の図のように配線する。  
![タクトスイッチ配線図](../images/S1_ButtonLine.png)  
1. Shrike-lite を PC に USB 接続する。  
1. Thonny を起動する。  
1. ファイル名を main.py として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
   >注意： すでに main.py が作成されている場合は、新たに作成する必要はない。
1. main.py に、次に記載するプログラムのみを記述する。
    ```python
    from machine import Pin
    import time

    # GPIO6 を入力、内部プルアップに設定
    button = Pin(6, Pin.IN, Pin.PULL_UP)
    # ボタンの押下回数を初期化
    count = 0
    # 前回のボタンの状態を初期化（最初は未押下）
    before = 1

    while True:
        # 現在のボタンの状態を取得
        current = button.value()

        # 前回は未押下、今回は押下状態の場合に処理する
        if before == 1 and current == 0:
            count += 1
            print("押下回数:", count)

        # チャタリングによる誤検出を抑えるため 50ms 待機
        time.sleep(0.05)
        
        # 今回の状態を次回の判定用に保存
        before = current
    ```
1. 記述した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
    >確認： Thonny のシェルにボタンを押下した回数が表示されれば成功。  
    ![押下回数確認画面](../images/S1_Theme3.png)  
    >注意：プログラムを停止する場合は、 Thonny 下部のシェルをクリックし、Ctrl キー + C キーを押下する。  

### 4.4 題材4:タイマ割込み
本節では、 MicroPython のタイマ割込み機能を使用して、 1 秒間隔で LED の点灯と消灯を切り替えるプログラムを作成する。  
Shrike-lite 基板上にある LED を使用するため、配線は不要。  
1. Shrike-lite を PC に USB 接続する。  
1. Thonny を起動する。  
1. ファイル名を main.py として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
   >注意： すでに main.py が作成されている場合は、新たに作成する必要はない。
1. main.py に、次に記載するプログラムのみを記述する。  
    ```python
    from machine import Pin, Timer

    # GPIO4 を出力モードに設定
    led = Pin(4, Pin.OUT)

    # タイマ割り込み時に実行する関数
    def timer_callback(timer):
        led.toggle() # LED の点灯・消灯を切り替える

    # タイマを作成
    tim = Timer()

    # 1 秒間隔で割り込みを発生させる
    tim.init(period=1000,               # 割り込み間隔を1000msに設定
            mode=Timer.PERIODIC,        # 周期的に割り込みを発生させる
            callback=timer_callback)    # 割り込み時に実行する関数を指定
    ```
1. 記述した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
    >確認：プログラムを実行し、 Shrike-lite 基板上の LED が 1 秒間隔で点灯・消灯を繰り返していれば成功。  
    ![LED箇所画像](../images/S1_LED.png)  
    >注意：本プログラムは、タイマ割込みによって LED の点滅を制御するため、プログラムの実行終了後もタイマ割込みが継続する。そのため、通常のプログラムのように Ctrl キー + C キーで停止することはできない。停止する場合は、タイマ割り込み自体を止める必要がある。 

## 5. コーディング・ビルド・書込み(FreeRTOS)
本ボードでは、標準の Shrike MicroPython 環境を使用するため、FreeRTOS を利用した開発は行わない。  
そのため、本章に記載する FreeRTOS の導入・設定および題材の実施は対象外とする。  
### 5.1 FreeRTOSの導入・設定  
本ボードでは、FreeRTOS を使用せず、MicroPython の実行環境を使用するため、本節では実施しない。  
### 5.2 題材5:複数タスク  
本ボードでは、FreeRTOS のタスク機能を使用したプログラム開発を行わないため、本節では実施しない。  
### 5.3 題材6:タスク間通信  
本ボードでは、FreeRTOS のタスク間通信機能を使用しないため、本節では実施しない。  

## 6. デバッグ
本章では Shrike-lite でのデバッグ手順について説明する。  
なお、 Shrike-lite では標準的な IDE に搭載されているブレークポイントやステップ実行によるコード上でのデバッグを行うことは出来ない。  
ただし、 Shrike-lite の機能を使用しない Python 単体の実行確認は可能である。  
また、マイコン側と FPGA 側ではデバッグ手法が異なるので分けて説明する。  
### 6.1 デバッガの接続(配線図・写真)
Shrike-lite では ICE などのデバッグ用の機器は使用せず、それぞれのツールを用いてデバッグを行うため、デバッガの接続は不要である。  
#### 6.1.1 マイコン側
Shrike-lite を PC に USB 接続し、 Thonny を用いたスクリプト実行や値確認を行う。   
#### 6.1.2 FPGA側
Go Configure Software Hub を使用し、テストベンチによるシミュレーションの実行結果を確認する。  
なお、Go Configure Software Hub のインストール手順や詳しい使用方法、テストベンチについては[9. FPGAの開発環境とプロジェクト作成](#9-FPGAの開発環境とプロジェクト作成)以降に記載する。  
### 6.2 デバッグの開始
本節では、マイコン側と FPGA 側それぞれのデバッグの開始方法について説明する。  
マイコン側では Thonny と Thonny の REPL から Python スクリプトを実行し、FPGA 側では Go Configure Software Hub を使用してシミュレーションを実行する。  
#### 6.2.1 マイコン側 Thonny から実行
Thonny を使用して Python スクリプトを実行する方法について説明する。  
1. Thonny を起動し Shrike-lite を PC に USB 接続する。  
1. Shrike-lite または PC 内のファイルから実行したい Python スクリプトのファイルをダブルクリックしコードを開く。  
![実行スクリプト選択](../images/S3_SelectScript.png)  
1. 画面左上のツールバーから緑色の再生ボタン 現在のスクリプトを実行 または F5 キーを押下するとスクリプトが実行される。  
![実行開始](../images/S3_ScriptRunGUI.png)   
1. 実行中のスクリプトを停止する場合は Ctrl キー + C キーを押下で停止する。  
停止した際、シェル画面に中断位置の情報が表示される。  
![実行停止](../images/S3_ScriptStop.png)  
    >注意1： Ctrl キー + C キーでスクリプトを中断した場合、停止した位置から処理を再開することはできない。再実行する場合は、スクリプトを最初から実行する。  
    >注意2：ツールバーの赤い STOP ボタン「バックエンドをストップ/リスタート」の押下で停止させると実行中の内部変数の状態も消去されるため停止はCtrl キー + C キーを押下する。  
    ![実行停止](../images/S3_ScriptStopNG.png)  

1. スクリプト実行の際にコードが正しくない場合はスクリプトは停止しエラーが見つかった箇所の行番号が表示される。  
![実行停止](../images/S3_ScriptError.png)  
>注意：エラーの行番号はあくまで目安の位置となる。エラー個所を探す際には前後の行も含めて確認する。

#### 6.2.2 マイコン側 REPL から実行
Thonny の REPL にコマンドを入力し、Shrike-lite 上に保存されている Python スクリプトを実行する方法について説明する。  
1. REPL から実行したいスクリプトを以下のように入力する。(対象ファイルが”test1.py”の場合)  
    ```python
    import test1
    ```  
    ![REPL実行](../images/S3_ScriptRunREPL.png)  
    >注意：ファイル拡張子(.py)は付けない。
1. Enter キーを押下すると実行される。
1. 停止する場合は Ctrl キー + C キーを押下する。  
#### 6.2.3 FPGA側 シミュレーション実行
Go Configure Software Hub の ForgeFPGA Workshop を使用して、Verilog コードとテストベンチによるシミュレーションを実行し、GTKWave で信号の波形を確認する。  
なお、本節での詳細な説明については[10. FPGAの設計とシミュレーション](#10-FPGAの設計とシミュレーション)に記載している。  


### 6.3 ブレークポイント・ステップ実行
本節ではブレークポイントとステップ実行の方法について記載する。
MicroPython および Go Configure Software Hub では、通常の IDE のようなブレークポイントの設定やステップ実行を行うことができない。  
そのため、マイコン側では関数を使用した疑似的な処理の一時停止方法、FPGA 側ではシミュレーション波形を用いた信号の確認方法について記載する。  
#### 6.3.1 マイコン側
コードの特定の位置で処理を一時停止し、変数の値などを確認したい場合は、Python の print() 関数と input() 関数を使用することで、疑似的に処理を一時停止できる。  
1. スクリプトのコードの中で停止したい箇所に print() → input() の順に処理を追加する。 print() の引数には表示したいコメントや変数を入れる。  
![疑似ブレーク埋め込み](../images/S3_PrintInput1.png)  

1. スクリプトを実行し処理を追加した箇所に来るとプログラムは print() での表示を行い input() の入力待ちの状態となる。処理を続行させる場合はシェル画面で Enterキー を押下する。  
![疑似ブレーク確認](../images/S3_PrintInput2.png)  

#### 6.3.2 FPGA側
FPGA 側でも Go Configure Software Hub では、ブレークポイントの設定やステップ実行を行うことができない。  
そのため、GTKWave で表示されるシミュレーション波形を確認し、コードの行単位ではなく、時間経過に伴う信号の変化を追うことで回路の動作を確認する。  
詳細な説明については[10. FPGAの設計とシミュレーション](#10-FPGAの設計とシミュレーション)に記載している。  

### 6.4 変数・メモリ・レジスタの確認
本節では、マイコン側と FPGA 側で使用される変数や信号の状態を確認する方法について説明する。  
マイコン側では REPL や Thonny を使用して変数や GPIO の状態を確認し、FPGA 側ではシミュレーション波形を使用して信号の状態を確認する。
#### 6.4.1 マイコン側
Python コード内で使用する変数やポートの確認方法について説明する。  
- REPL に変数名を入力して変数値を確認する方法。  
スクリプトの実行が終了した後(または Ctrl キー + C キーを押下で中断した後)、 REPL から変数名を入力し、 Enter キーを押下するとスクリプト終了時点での値が表示される。  
![値の確認](../images/S3_CheckNum.png)  

- REPL に文字列の変数名を入力し、 Enter キーを押下して文字列を確認する方法。  
変数に文字列が入っている場合は文字コードの値が表示されるため、文字列を確認したい場合は print() 関数を用いる。  
![文字列の確認](../images/S3_CheckWord.png)  

- REPL にピン番号を入力し、 Enter キーを押下して Pin の入出力設定を確認する方法。  
Pin の入出力設定の確認は以下のコマンドを一行ずつ入力する。(コマンド例は Pin4 の場合)  
    ```python
    from machine import Pin
    Pin(4)
    ```    
    出力の "mode=" に Pin が IN/OUT のどちらに使われているか表示される。  
    ![Pin設定の確認](../images/S3_CheckPin.png) 　
- REPL にピン番号の .value() メソッドを入力し、 Enter キーを押下して Pin の 現在の状態 (High / Low) を確認する方法。  
Pin の現在の状態 (High / Low) の確認は以下のコマンドを一行ずつ入力する。(コマンド例は Pin4 の場合)   
    ```python
    from machine import Pin
    Pin(4).value()
    ``` 
    ![Pin状態の確認](../images/S3_CheckPin2.png) 　
- Thonny の変数表示機能を使用して変数値を確認する方法。  
Thonny でスクリプトを実行させ、停止したあと、Thonny 上から変数の値を確認できる。  
1. メニューバーから 表示 を選択する。  
![メニュー表示](../images/S3_Menu_hyoji.png) 　
1. 一覧から 変数にチェックを入れる。  
![表示一覧](../images/S3_Menu_hyoji_1ran.png)  
1. 右側に現在使われている変数の一覧が表示される。  
![変数表示](../images/S3_hyoji_hensu.png)  

- REPL にメモリのアドレスまたはレジスタのアドレスを入力し、 Enter キーを押下して、メモリ・レジスタ値を確認する方法。  
RP2040 では machine モジュールの mem8/mem16/mem32 を使用することで、指定したメモリアドレスに格納されている値を読み取ることができる。  
メモリアドレスやレジスタのアドレスは[8. 参考資料](#8-参考資料)に記載の **RP2040 のデータシート**から確認する。  
mem8 は 8ビット、mem16 は 16ビット、mem32 は 32ビットのデータ幅で読み取るため、アクセスするメモリ・レジスタの仕様に合わせて使い分ける。  
以下のコマンドを REPL に入力し、 Enter キーを押下することで、指定したアドレスの値を確認できる。(コマンド例は GPIO_IN レジスタの場合) 
    ```python
    import machine
    machine.mem32[0xD0000004]  # 32ビットメモリ・レジスタ読み取り
    ```
    ![メモリアドレス確認](../images/S3_MemoryAddress.png)  

#### 6.4.2 FPGA側
FPGA 内で使用される変数や PIN の状態を調べる場合、シミュレーション実行結果の波形から指定した Maker (画像内のピンクの縦線)の位置での各状態を Signals から確認できる。  
![変数表示](../images/S3_GTKW2.png)  
![変数表示](../images/S3_GTKW3.png)  

## 7. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| Thonny のインストール時に、セキュリティに関する警告が表示され、インストールできない | セキュリティ設定によって、インストーラーの実行がブロックされている可能性がある | 講師に確認し、必要に応じてセキュリティ設定を一時的に変更してもらう |
| Icarus Verilog for Windows のインストール時に、セキュリティに関する警告が表示され、インストールできない | セキュリティ設定によって、インストーラーの実行がブロックされている可能性がある | 講師に確認し、必要に応じてセキュリティ設定を一時的に変更してもらう |
| Go Configure Software Hub のインストーラーを展開するときにセキュリティに関する警告が表示され、一部ファイルがブロックされる。 | セキュリティ設定により、展開した一部ファイルが PUA (望ましくない可能性のあるアプリケーション)と認識される可能性がある。 | 存在しなくてもインストールは問題なくできるが、講師に確認し、そのまま進めてもよいか判断をしてもらう |
| BOOT ボタンを押しながら USB 接続しても、USB ドライブとして認識されない | セキュリティ設定によって、USB デバイスへのアクセスが制限されている可能性がある | 講師に確認し、セキュリティ設定や USB デバイスの使用制限を確認してもらう |
| Shrike-lite を PC に USB 接続すると、「USB ドライブをスキャンして修復しますか？」と表示される | Windows が USB ドライブの FAT ファイルシステムに問題があると検出している可能性がある | そのまま使用する場合は「スキャンしないで続行」を選択する。警告が繰り返し表示される場合は、USB ドライブ内のファイルをバックアップしたうえで、エラーチェックを実施する。 |
| 誤って Raspberry Pi Pico 用の MicroPython ファームウェアを書き込んでしまった | Shrike-lite 用ではなく、Raspberry Pi Pico 用のファームウェアを書き込んでいる | [1.3.3 Shrike-専用 Micropython の書き込み ](#133-shrike-専用-micropython-の書き込み)を確認し、Shrike-lite 用の MicroPython ファームウェアを改めて書き込む |
| マイコンを USB 接続して Thonnyを実行すると「Unable to connect to COM: could not open port 'COM': PermissionError(アクセスが拒否されました)」と表示される | Thonny 以外のアプリケーションが COM ポートに接続している可能性がある | COM ポートが接続されているアプリケーションを終了し、 Thonny を再起動する。 |
| マイコンにアップロードしたファイルが Thonny で表示されない | マイコンと Thonny でファイル一覧の同期不良が起きている可能性がある | Thonny の上部にある赤のバックエンドをストップリスタートをクリックすることで表示される |

## 8. 参考資料
- [Shrike-lite 編 手順書づくりの進め方](https://docs.google.com/presentation/d/1sjD2kLxCynaxqGSeEuPb-ZoHnahc0-ii_meBPRApkbs/edit?usp=drive_link)
- [手順書テンプレートの使い方](https://docs.google.com/presentation/d/1Bl2NqJz9W8lAkm-M4A8aKznSpVRzpFoKyBHCuVhZBM0/edit?usp=drive_link)
- [Shrike 公式ドキュメント](https://vicharak-in.github.io/shrike/)
- [Shrike-lite 公式回路図](https://github.com/vicharak-in/shrike/blob/main/hardware/shrike-lite/kicad/v1_r0.5/Shrike-lite_Schematics.pdf)
- [RP2040 データシート](https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-2-rp2040-datasheet.pdf)  

<!-- ボード独自の追加章がある場合は、ここから「## 9. 〜」として追加する -->

## 9. FPGAの開発環境とプロジェクト作成
本章では、 Shrike-lite に内蔵されている FPGA に関する基礎知識や FPGA の開発環境の構築手順、Shrike-lite のピン割り当てについて説明する。

### 9.1 FPGAの基礎
本節では、FPGA の基本的な仕組みや内部構造、Shrike-lite に搭載されている FPGA の仕様について説明する。
また、後述する回路設計やシミュレーションの手順を理解するために必要な LUT 、フリップフロップ、クロックなどの基本的な構成要素について説明する。
#### 9.1.1 概要
FPGA (Field Programmable Gate Array) はユーザーが目的に応じて内部の論理回路を自由に設計・変更できる半導体デバイスである。一般的な CPU やマイコンは製造時点で内部の回路構成や機能が決まっている。しかし FPGA はユーザーが設計した論理回路を書きこむことで、用途に合わせた専用のハードウェアを構成できる。  

#### 9.1.2 特徴
FPGA の主な特徴を次に示す。
- 用途に合わせて論理回路を構成できる
- 並列処理能力に長けており複数の回路を同時に動作させられる
- 回路構成を編集することで機能を変更できる
- Verilog や VHDL などのハードウェア記述言語を用いて開発する

#### 9.1.3 内部構造  
FPGA の内部には、論理回路を構成するためのロジックブロックや、それらを接続する配線、外部との信号のやり取りを行う入出力ブロックなどが配置されている。  
下図は FPGA の基本的な内部構造を簡略化したものである。外部から入力された信号をロジックブロックで処理し、その結果を出力するまでの流れを示している。  
![FPGA内部構造](../images/S2_FPGA内部構造.png)  
- 配線  
ロジックブロックやその他の回路を接続して必要な信号をやり取りできるようにする。FPGA 内部の配線を変更することで、目的に応じた回路を構成できる。  
- 入出力ブロック (I/O Block)  
外部のセンサーや LED などと信号をやり取りする窓口。
- ロジックブロック  
FPGA 内部で回路を構成するための基本単位。ロジックブロックの内部には LUT やフリップフロップが含まれており、これらを組み合わせることで多様な論理回路を実現できる。  
    - LUT (ルックアップテーブル)  
    **入力された信号の組み合わせに応じて、予め設定された 1 ビットの値を出力する「真理値表」のような小さな回路。**  
    例えば２つの入力信号 A , B がある場合、それぞれの値が 0 か 1 かで 4 通りの組み合わせ (00, 01, 10, 11) になる。LUT は計 4 通りの入力の組み合わせに対してそれぞれの出力を設定することができる。その真理値表が下記の表だった場合、 LUT は「 A と B の値が異なる時に出力する値が 1 になる」排他的論理和 (XOR) を出力する関数を実現する。  

        | 入力A | 入力B | 出力 |
        |---|---|---|
        | 0 | 0 | 0 |
        | 0 | 1 | 1 |
        | 1 | 0 | 1 |
        | 1 | 1 | 0 |

        このような組み合わせを予め設定することで、LUT は FPGA の柔軟かつ高速な並列処理を支えている。  
    - フリップフロップ  
    1ビットのデジタル信号を記憶できる回路。これにより、回路の中で「状態」の保存が可能になり、一定周期で送られる信号(クロック信号)に同期してデータを保持したり更新することができる。  
    Shrike-lite の FPGA には 1120 個の D フリップフロップが搭載されている。  
        - D フリップフロップ  
        1つの入力信号「 D 」を持つ。クロック信号が0から1に変化したタイミングで「 D 」を出力に反映する。  
            - D = 1：クロックの立ち上がり（または立ち下がり）で出力が「1」になる  
            - D = 0：クロックの立ち上がり（または立ち下がり）で出力が「0」になる  

        Dフリップフロップのタイミングチャートの例を以下に記載する。  
        ![フリップフロップ＆クロック](../images/S2_フリップフロップとクロック.png)

- クロック(クロック信号)  
**回路全体のタイミングを揃えるための周期的な信号。** 一般的には「0」と「1」を繰り返す矩形波として表現される。  
Shrike-lite の FPGA(SLG47910) には 50MHz の発振器が内蔵されている。  
フリップフロップはクロックの立ち上がりエッジでのみ動作し、そのタイミングで入力値を取り込んで出力に反映する。一方、立ち上がりエッジ以外のタイミングでは、入力値が変化しても出力値は変化しない。  
このように、クロックを基準とすることで、 FPGA 内部の回路を一定のタイミングに合わせて動作させることができる。  

### 9.2 Go Configure Software Hub のインストール
本節では、Shrike-lite に搭載されている FPGA の回路データの作成やシミュレーションに使用する、Go Configure Software Hub のインストール手順について説明する。なお、ソフトウェアのダウンロードには Renesas アカウントが必要となるため、アカウントの登録手順についても記載する。  
#### 9.2.1 Renesas アカウント登録手順
本項では、 Go Configure Software Hub のダウンロードに必要となる Renesas アカウントの登録手順について説明する。
1. 下記リンクより、Renesas 公式サイトにアクセスする。  
[Renesas 公式サイト](https://www.renesas.com/ja)  
1. 画面右上「ログイン」を押下する。  
![Renesas01](../images/S2_renesas_01.PNG)  
1. 画面右側にある「今すぐご登録ください。」を押下する。  
![Renesas02](../images/S2_renesas_02.PNG)
1. アカウントの登録画面が開かれ、言語の設定項目で日本語を選択する。  
![RenesasLanguage](../images/S2_renesasJapaneseSetting.png)  
1. メールアドレスに研修用の Gmail を入力する。  
![RenesasMailAddress](../images/S2_renesasMailAddress.png)  
1. メールアドレス(確認)は先ほど入力したものと同じ研修用の Gmail を入力する。  
![RenesasMailAddress2](../images/S2_renesasMailAddress2.png)  
1. パスワード要件を満たす任意のパスワードを入力する。  
![RenesasPassWord](../images/S2_renesasPassWord.png)  
1. パスワードの確認欄に、先ほど入力したものと同じパスワードを入力する。  
![RenesasPassWord2](../images/S2_renesasPassWord2.png)  
1. 姓に自身の苗字を日本語で入力する。  
![RenesasLastName](../images/S2_renesasLastName.png)  
1. 名に自身の名前を日本語で入力する。  
![RenesasFirstName](../images/S2_renesasFirstName.png)    
1. 会社名に株式会社ヒップを入力する。  
![RenesasCompanyName](../images/S2_renesasCompanyName.png)    
1. 職種の項目で該当なしを選択する。  
![RenesasJobName](../images/S2_renesasJobName.png)  
1. Distributor Preference でその他を選択する。  
![renesasDistributorPreference](../images/S2_renesasDistributorPreference.png)  
1. 国/地域の項目で日本を選択する。  
![RenesasCountry](../images/S2_renesasCountry.png)  
1. 郵便番号に 2200003 を入力する
![RenesasPostalCode](../images/S2_renesasPostalCode.png)  
1. 都道府県の項目で神奈川県を選択する。  
![RenesasPrefecture](../images/S2_renesasPrefecture.png)  
1. 市区に横浜市西区を入力する。
![RenesasCity](../images/S2_renesasCity.png)  
1. 「サイトポリシー、プライバシーポリシー、及び輸出管理法や関連規則に同意いたします。」にチェックを入れる。
![RenesasPolicy](../images/S2_renesasPolicy.png)  
1. アカウントの新規作成をクリックする。  
![RenesasAccount](../images/S2_renesasAccount.png)  
    > 確認：アカウント情報を登録すると以下の画面が表示されると成功。
    ![Renesas03確認](../images/S2_renesas_03_確認.png)
1. アカウント作成後、Gmail にルネサスから届いたメールをクリックする。  
![Gmail](../images/S2_renesasGmail.png)  
1. メール内のリンクをクリックする。  
![Renesas04](../images/S2_renesas_04.png)  
1. アカウント認証が開かれ、登録時に入力したメールアドレスを入力する。
![RenesasLoginMailAddress](../images/S2_renesasLoginMailAddress.png)  
1. 登録時に入力したパスワードを入力する。  
![RenesasLoginPass](../images/S2_renesasLoginPass.png)  
1. ログインをクリックする。    
![Renesas05](../images/S2_renesas_05.PNG)  
    > 確認：ログイン後の画面右上の "MyRenesas" をクリックして自分の氏名が表示されれば成功。
    ![Renesas06](../images/S2_renesas_final.PNG)  

#### 9.2.2 Go Configure Software Hub のインストール手順  
本項では、Renesas 公式サイトから Go Configure Software Hub のインストーラーをダウンロードし、PC にインストールする手順について説明する。  
なお、本手順で記載するツールは 2026/12/04 のバージョン v6.56.002 のものを記載する。  
1. 下記リンクから Renesas 公式の Go Configure Software Hub のダウンロード用ページを開く。  
[Renesas 公式 Go Configure Software Hub ダウンロードページ](https://www.renesas.com/ja/software-tool/go-configure-software-hub)  
1. ダウンロードから Go Configure Software Hub v6.56.002 for Windows (64-bit) をクリックする。  
![ConfigureDownload](../images/S2_ConfigureDownload.png)  
1. クリックすると、プロフィールの入力が求められるため、電話番号の項目に 0453281000 を入力する。  
![PhoneNum](../images/S2_PhoneNum.png)  
1. 住所の項目に楠町8-8 を入力する。  
![Address](../images/S2_Address.png)  
1. 継続をクリックする。  
![Continue](../images/S2_Continue.png)  
    >確認：go-configure-sw-hub-v6.56.002-win64.zip がダウンロードされると成功。  
    ![Download](../images/S2_InstallerDownload.png)  
1. ダウンロードした zip ファイルを右クリックする。  
![zipRightClick](../images/S2_ZipRightClick.png)  
1. すべて展開をクリックする。  
![zipfileOpen](../images/S2_ZipOpen.png)  
1. 任意の展開先を選択する。  
![FileLocate](../images/S2_FileLocate.png)  
1. 展開をクリックする。  
![FileOpen](../images/S2_FileOpen.png)  
1. 展開したフォルダ内にあるインストーラーパッケージ "gpd_64.msi" をダブルクリックする。  
![gpd](../images/S2_gpd.png)  
1. Go Configure Software Hub が開かれ、 Next をクリックする。  
![GCSH07](../images/S2_GCSH_07.png)
1. "I accept the terms in the License Agreement" をクリックする。  
![License](../images/S2_License.png)  
1. Next をクリックする。  
![GCSH08](../images/S2_GCSH_08.png)  
1. Install for the current user only(...)" を選択する。  
![InstallUser](../images/S2_InstallUser.png)  
1. Next をクリックする。  
![GCSH09](../images/S2_GCSH_09.png)  
1. Nextをクリックする。  
![GCSH10](../images/S2_GCSH_10.PNG)  
1. Install をクリックしてインストールを開始する。  
![GSCH11](../images/S2_GCSH_11.png)  
1. 正常にインストール終了した後は "Finish" を押下して Window を閉じる。  
![GSCH12](../images/S2_GCSH_11_Finish.png)  
    >確認：デスクトップに Go Configure Software Hub のアイコンをダブルクリックする。  
    ![GCSHアイコン](../images/S2_icon_GCSH.png)  
    アプリを起動し、以下の画面が表示されればインストール成功です。  
    ![GCSHデスクトップ](../images/S2_GCSH_Final.png)  

### 9.3 SLG47910のプロジェクトの作り方
本節では、Go Configure Software Hub 内で FPGA 用の回路データの開発環境を作成する手順について説明する。SLG47910 は、Renesas が開発・提供する ForgeFPGA シリーズに属する FPGA の１つであり、ユーザーが設計したデジタル回路をハードウェアとして実装・動作させることができる。  

1. Go Configure Software Hub を起動する。  
1. 画面左側の Products をクリックする。  
![SLG02](../images/S2_SLG_02.PNG)  
1. 画面右上のメニュー All families をクリックする。  
![ALLfamilies](../images/S2_ALLfamilies.png)  
1. ForgeFPGA をクリックする。  
![SLG03_1](../images/S2_SLG_03_1.PNG)  
1. 一覧にある SLG47910V(Rev BB) を押下する。
![SLG03_2](../images/S2_SLG_03_2.PNG)  
1. Start new design を押下する。  
![SLG04](../images/S2_SLG_04.PNG)  
1. 任意のプロジェクト名 (Name) を入力する。  
![projectname](../images/S2_SLGProjectName.png)  
1. 任意の保存場所 (Location) を選択する。  
![location](../images/S2_SLGLocation.png)  
1. Create を押下する。  
![crete](../images/S2_SLGCreate.png)  
1. Project Setting が開かれたら、設定を変更せずに OK をクリックする。  
![ProjectSetting](../images/S2_ProjectSetting.png)  
>確認：以下の GUI 開発画面 (ForgeFPGA Workshop) が表示されれば、SLG47910のプロジェクトの作成は成功。  
![SLG_final](../images/S2_SLG_final.png)  

### 9.4 ピン割り当て
本節では、 Shrike-lite ではマイコンと FPGA が互いに信号をやり取りできるようにするため、特定のピン (GPIO) が基板上の配線を介して接続されている。  
以下の表に、マイコンと FPGA が接続しているピンの組合せと主な役割を記載する。  
| マイコン | FPGA | 主な役割 |
|---|---|---|
| GPIO2 | GPIO3 | SPIクロック |
| GPIO1 | GPIO4 | SPIチップセレクト |
| GPIO3 | GPIO5 | SPIデータ送信 |
| GPIO0 | GPIO6 | SPIデータ受信 |
| GPIO15 | GPIO17 | 汎用信号の送受信 |
| GPIO14 | GPIO18 | 汎用信号の送受信 |

## 10. FPGAの設計とシミュレーション
本章は Verilog を用いて回路データを作成し、シミュレーションや bin ファイルの生成を行う。  
そして実際に Shrike-lite の FPGA に bin ファイルを搭載して動作させるまでの流れについて説明する。  
なお本章では、「FPGA に内蔵された LED を1秒間隔で点滅させる回路の作成」を目標に進めながら手順を説明する。  

### 10.1 Verilog
本節では、Icarus Verilog のインストール手順、 SLG47910 のプロジェクト内に v ファイルを作成する手順、v ファイル上のピン名と FPGA のピンを対応させる手順について記載する。

Icarus Verilog は Verilog コード用のコンパイラ＆シミュレータであり、Go Configure 上でのシミュレーション時に要する。  
v ファイルは主に Verilog HDL（Verilog 用のハードウェア記述言語）のソースコードを保存するファイル形式で、今回の FPGA の回路設計のために作成される。  

#### 10.1.1 Icarus Verilog のインストール手順
本項では、回路データの開発に必要な v ファイルのコーディング、コンパイルおよびシミュレーションを Go Configure 上で行うため、Icarus Verilog のインストール手順を記載する。  
なお、本手順で記載するツールは 2026/12/04 のバージョン v12-20220611 のものを記載する。
Icarus Verilog は Verilog コード用のコンパイラ＆シミュレータであり、Go Configure 上でのシミュレーション時に要する。  
1. 下記リンクより、Icarus Verilog の公式サイトにアクセスする。  
[Icarus Verilog の公式サイト](https://bleyer.org/icarus/)  
1. **iverilog-v12-20220611-x64_setup.exe** をクリックしてダウンロードする。
   ![icarus01](../images/S2_verilog_01.png)  
    >注意：最新版をインストールしようとするとセキュリティ上の問題によりブロックされる可能性があるので、"iverilog-v12-20220611-x64_setup.exe" のインストールを推奨する。
1. ダウンロードしたインストーラをダブルクリックする。  
![VerilogInstaller](../images/S2_VerilogInstaller.png)  
    >注意：インストーラーをダブルクリックすると、 Windows の 「ユーザーアカウント制御 (UAC) 」による警告が表示されるため、講師に報告し、ユーザー名とパスワードを入力する。  
1. 利用規約 "License Agreement" が表示され、"I accept the agreement" を選択する。  
![icarus03](../images/S2_verilog_03.png)  
1. Next をクリックする。  
![icarusnext](../images/S2_VerilogLicenseNext.png)  
1. Information が表示され、内容を読み、 Next をクリックする。  
![icarus04](../images/S2_verilog_04.png)  
1. Next をクリックする。  
![icarusFilePass](../images/S2_VerilogFileNext.png)  
1. Select Compornents が表示され、 Full installation を選択する。  
![icarus06](../images/S2_verilog_06.png)  
1. Next をクリックする。  
![icarusCompornentsNext](../images/S2_verilogCompornentsNext.png)  
1. Next をクリックする。  
![icarus07](../images/S2_verilog_07.png)  
1. Add executable folder(s) to the user PATH をクリックする。  
![icarus08](../images/S2_verilog_08.png)  
1. Next をクリックする。  
![icarusSelectTasks](../images/S2_verilogSelectTasks.png)  
1. Install をクリックする。  
![icarus09](../images/S2_verilog_09.png)  
1. インストール処理が終了すると、以下の画面が表示されるので "Finish" を押下して閉じる。  
![icarus_10](../images/S2_verilog_10.png)  
> 確認：PowerShell を管理者権限で開いて次のコマンドを実行し、 Icarus Verilog のバージョンが表示されれば成功
```
iverilog -v
```
![icarus_final](../images/S2_verilog_final.png)

#### 10.1.2 SLG47910 プロジェクト内での v ファイルを作成
1. Go Configure Software Hub を開く。  
1. プロジェクトを作成する。  
    作成方法は[9.3 SLG47910のプロジェクトの作り方](#93-slg47910のプロジェクトの作り方)を参照する。  
    >注意：すでにプロジェクト作成しているのであれば、作成したプロジェクトを開く。  
    ![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある "FPGA Editor" を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. Sources 内のフォルダ "Custom Code" を右クリックする。  
![SorcesCustom](../images/S2_verilogSorcesCustom.png)  
1. New Custom Module をクリックする。  
![vファイル作成03](../images/S2_v_03.PNG)  
1. v ファイルの名前を入力する。  
![vファイル作成04](../images/S2_v_04.png)  
1. Create を押下する。  
![FileCreate](../images/S2_verilogFileCreate.png)  
    >確認：入力したファイル名のファイルが生成されていれば成功。
    ![SourcesCustomCode](../images/S2_SourcesCreate.png)  

#### 10.1.3 v ファイル上のピン名と FPGA のピンを対応させる手順
本節では v ファイルのコーディングで作成した Verilog 信号を FPGA の物理ピンに対応させるための手順を記載する。  
1. Go Configure Software Hub を開く。
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)で作成したプロジェクトの GUI 開発画面を開く。  
![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある "FPGA Editor" を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. 画面の上部にある "I/O Planner" を押下する。  
![pin01](../images/S2_pin_1.png)  
1. FPGA 側の割り当てたいピンを設定する。  
![pinset](../images/S2_PinSet.png)  
1. 設定後、画面左上の "Save All" を押下して保存する。  
![vファイル作成06](../images/S2_v_06.png)  
    >確認：下部の Genelal Log に 「Saving the state of the project.」 が表示されると成功。
    ![allsave](../images/S2_verilogAllSave.png)  

### 10.2 シミュレーション
本節では作成した v ファイルのシミュレーションを行う方法を記載する。
このシミュレーションでは、Verilog などの HDL で記述したデジタル回路を動作させた際に発生する入出力信号の変化を波形で確認するアプリケーション **"GTKWave"** を使用する。  
また今回のシミュレーションのように、デジタル回路設計の動作検証のため、入力信号を与えて出力を監視し期待値と比較する仮想環境および仕組みを **テストベンチ** と呼ぶ。

#### 10.2.1 シミュレーションの初期設定手順
本項では Go Configure Software Hub 上でシミュレーションを行う際の初期設定手順を記載する。  
1. Go Configure Software Hub を開く。  
1. プロジェクトを作成する。  
    作成方法は[9.3 SLG47910のプロジェクトの作り方](#93-slg47910のプロジェクトの作り方)を参照する。  
    >注意：すでにプロジェクト作成しているのであれば、作成したプロジェクトを開く。  
    ![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある FPGA Editor を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. 画面上部にあるメニューから Options をクリックする。
![alt text](../images/S2_simu_Options.png)  
1. Settings をクリックする。  
![simu01](../images/S2_simu_01.PNG)  
1. Tools をクリックする。  
![simu02](../images/S2_simu_02.PNG)  
1. Use system environment のチェックを外す。  
![simu03](../images/S2_simu_03.PNG)  
1. その下の Icarus Verilog に実行パスを設定する。  
実行パスの確認は、管理者でターミナルを起動し、次のコマンドを入力する。  
    ```
    where.exe iverilog.exe
    ```
    ![simu04](../images/S2_simu_04.PNG)  
1. Use system environment のチェックを外す。  
![simu05](../images/S2_simu_05.PNG)  
1. その下の GTKWave の実行パスを設定する。  
実行パスの確認は、管理者でターミナルを起動し、次のコマンドを入力する。  
    ```
    where.exe gtkwave.exe
    ```  
    ![simu06](../images/S2_simu_06.PNG)  
1. OK を押下する。  
![simuOK](../images/S2_simu_OK.png)  

#### 10.2.2 テストベンチの作り方
本項では、Go Configure Software Hub 上でシミュレーションを行うためのテストベンチの作成手順を記載する。  
1. Go Configure Software Hub を開く。  
1. プロジェクトを作成する。  
    作成方法は[9.3 SLG47910のプロジェクトの作り方](#93-slg47910のプロジェクトの作り方)を参照する。  
    >注意：すでにプロジェクト作成しているのであれば、作成したプロジェクトを開く。  
    ![vファイル作成01](../images/S2_v_01.png)  
1. 新規テストベンチを作成するため、Sources 内のフォルダを右クリックする。  
![simuTestBench](../images/S2_simu_TestBench.png)  
1. New Custom Testbench をクリックする。  
![simu07](../images/S2_simu_07.PNG)  
1. テストベンチの名前を入力する。  
![simu08](../images/S2_simu_08.png)  
1. "Create" をクリックする。  
![Create](../images/S2_simuCreate.png)  
    >確認：作成したテストベンチ名_tb.vt のファイルが生成されていれば成功。　　
    ![testbenchcheck](../images/S2_TestBenchCraft.png)  

### 10.3 回路データ (.bin) の作り方
本節では回路データを bin ファイル（ビットストリーム）として出力する方法を記載する。  
1. Go Configure Software Hub を開く。  
1. プロジェクトを作成する。  
    作成方法は[9.3 SLG47910のプロジェクトの作り方](#93-slg47910のプロジェクトの作り方)を参照する。  
    >注意：すでにプロジェクト作成しているのであれば、作成したプロジェクトを開く。  
    ![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある FPGA Editor を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. ファイルを新規作成する。
   作成方法は[10.1.2 SLG47910 プロジェクト内での v ファイルを作成](#1012-slg47910-プロジェクト内での-v-ファイルを作成)を参照する。 
1. 作成したファイルにプログラムを記述する。 
1. 左下にある Synthesize をクリックする。  
![bin01](../images/S2_bin_1.PNG)  
    > 注意：なにもプログラムを記述せずに Synthesize をクリックするとエラーになるため、何か記述してからクリックすること。

    > 確認：正常に終了すると✅マークが表示される。  
    ![binsave](../images/S2_binSave.png)  
1. その下の "Generate Bitstream" をクリックする。  
![bin02](../images/S2_bin_2.PNG)  
    >確認：正常に終了すると✅マークが表示される。  
    ![binbit](../images/S2_binBit.png)  
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)の手順 8 で指定した、プロジェクトの保存場所（Location）の以下のパスに FPGA_bitstream_MCU.bin が生成されていることを確認する。  
    ```
    ffpga/
    └── build/
            └── bitstream/
                └── FPGA_bitstream_MCU.bin
    ```
    >確認：FPGA_bitstream_MCU.bin が生成されていれば成功。
    ![bin03](../images/S2_bin_3.PNG)  

### 10.4 bin ファイルを Shrike-lite に保存し実行する
本節では前節で出力した bin ファイルを、実際に Shrike-lite に保存して実行していく手順を記載する。
1. Shrike-lite を PC に USB 接続する。エクスプローラーに「USB ドライブ（D:）」が表示される。  
![flash01](../images/S2_flash_1.png)  
1. [10.3 回路データ (.bin) の作り方](#103-回路データ-bin-の作り方)で作成した bin ファイルを USB ドライブにコピーする。  
![fileCopy](../images/S2_FileCopy.png)  
   >確認： USB ドライブに bin ファイルが格納されていれば成功。
   ![flash02](../images/S2_flash_2.png)  

### 10.5 題材7:FPGAでLED点滅
本節では、Verilog の分周回路で FPGA 側 LED を点滅させるプログラムを作成する。  
なお、FPGA 側の LED は Shrike-lite 基板上にあるものを使用するため、LED 用の追加配線は不要とする。  
1. Go Configure Software Hub を開く。  
1. プロジェクトを作成する。  
    作成方法は[9.3 SLG47910のプロジェクトの作り方](#93-slg47910のプロジェクトの作り方)を参照する。  
    >注意：すでにプロジェクト作成しているのであれば、作成したプロジェクトを開く。  
    ![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある "FPGA Editor" を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. ファイル名を blink.v として新規作成する。
   作成方法は[10.1.2 SLG47910 プロジェクト内での v ファイルを作成](#1012-slg47910-プロジェクト内での-v-ファイルを作成)を参照する。 
   >注意： すでに blink.v が作成されている場合は、新たに作成する必要はない。
1. blink.v に、次に記載するプログラムのみを記述する。  
    ``` 
    (* top *)
    module blink #(
        parameter HALF_PERIOD_CYCLES = 50_000_000
    )(
        (* iopad_external_pin, clkbuf_inhibit *)
        input clk,

        (* iopad_external_pin *)
        output LED,

        (* iopad_external_pin *)
        output LED_en,

        (* iopad_external_pin *)
        output clk_en
    );

        reg [25:0] counter = 26'd0;
        reg LED_status = 1'b0;

        assign clk_en = 1'b1;
        assign LED_en = 1'b1;
        assign LED = LED_status;

        always @(posedge clk) begin
            if (counter == HALF_PERIOD_CYCLES - 1) begin
                counter <= 26'd0;
                LED_status <= ~LED_status;
            end
            else begin
                counter <= counter + 1'b1;
            end
        end

    endmodule
    ```
1. 画面の上部にある "I/O Planner" を押下する。  
![pin01](../images/S2_pin_1.png)  
1. I/O Planner 内のチェック項目にある CLK, GPIO, OSC_ctrl にチェックを入れる。  
![pin02](../images/S2_pin_2.png)  
1. I/O Planner 内の一覧にある物理ピンに v ファイル上のピン名を設定していくため、一覧から FUNCTION が OSC_CLK の行を探し、その PORT に clk と入力する。  
![I/OCLK](../images/S2_pinIOFunc.png)  
1. 同様に FUNCTION が OSC_EN の行を探し、その PORT に clk_en と入力する。  
![I/OCLKEN](../images/S2_IOEN.png)  
1. 同様に FUNCTION が GPIO16_OUT の行を探し、その PORT に LED と入力する。  
![I/OLED](../images/S2_IOLED.png)  
1. 同様に FUNCTION が GPIO16_OE の行を探し、その PORT に LED_en と入力する。  
![I/OLEDen](../images/S2_IOLEDen.png)  
    > 確認：I/O Planner 内の一覧が以下の通りになっていれば良い。  
    ![pin03](../images/S2_pin_3.png)  
1.  画面左上の "Save All" を押下して保存する。  
![vファイル作成06](../images/S2_v_06.png)  
    >確認：下部の Genelal Log に 「Saving the state of the project.」 が表示されると成功。
    ![allsave](../images/S2_verilogAllSave.png)  
1. 実機を動かす前に、回路の動きを確かめるために、ファイル名を blink_tv としてテストベンチを新規作成する。  
    作成方法は[10.1.2 SLG47910 プロジェクト内での v ファイルを作成](#1012-slg47910-プロジェクト内での-v-ファイルを作成)を参照する。 
   >注意： すでに blink_tv_tb.vt が作成されている場合は、新たに作成する必要はない。
1. blink_tb_tv.vt に、次に記載するプログラムのみを記述する。  
    ```
    // Custom testbench

    `timescale 1ns / 1ps

    module blink_tv_tb;

        // テスト対象の信号
        reg clk;

        wire LED;
        wire LED_en;
        wire clk_en;

        // DUT（テスト対象回路）のインスタンス
        blink #(
            .HALF_PERIOD_CYCLES(5)
        ) uut (
            .clk(clk),
            .LED(LED),
            .LED_en(LED_en),
            .clk_en(clk_en)
        );

        // クロック生成（周期10ns）
        initial begin
            clk = 0;
        end

        always #5 clk = ~clk;

        // シミュレーション実行
        initial begin

            // 波形ファイルの生成
            $dumpfile("blink_tv_tb.vcd");
            $dumpvars(0, blink_tv_tb);

            // 初期状態
            $display("Simulation Start");

            // 25クロック分の動作を確認
            repeat (25) begin
                @(posedge clk);
                #1;
                $display("Time=%0t LED=%b",
                        $time, LED);
            end

            $display("Simulation Finished");

            $finish;
        end

    endmodule
    ```
1. Save All をクリックして保存する。  
![simuSave](../images/S2_simu_save.png)  
1. 画面右上の Simulaton をクリックする。  
![simulation](../images/S2_simu_simulation.png)  
1. Run RTL Simulation をクリックする。  
![simu09](../images/S2_simu_09.PNG)  
1. 作成したテストベンチを選択する。  
![simu10](../images/S2_simu_10.png)  
1. Simulate を押下する。  
![simuCraft](../images/S2_simuCraft.png)  
    >確認：正常に実行され構文エラーがなければ GTKWave が自動的に起動する。　　
    ![simu11](../images/S2_simu_11.png)　　
1. GTKWave を用いて波形確認を行うため、画面左上のテストベンチ（blink_tb）をクリックする。  
![simu12](../images/S2_simu_12.PNG)  
1. 信号一覧にある clk をダブルクリックするとclk（クロック）の波形を確認できるようになる。  
![simu13](../images/S2_simu_13.png)  
1. 信号一覧にある LED をダブルクリックする。LED出力の波形を確認できるようになる。  
![simu14](../images/S2_simu_14.png)  
1. 画面左上の Zoom Fit を押下する。  
![simu15](../images/S2_simu_15.PNG)  
    > 確認：LED 出力の波形が 100ns 周期で反転することを確認できれば成功。  
    ![simu16](../images/S2_simu_16.png)  
1. 左下にある Synthesize をクリックする。  
![bin01](../images/S2_bin_1.PNG)  
    > 確認：正常に終了すると✅マークが表示される。  
    ![binsave](../images/S2_binSave.png)  
1. その下の "Generate Bitstream" をクリックする。  
![bin02](../images/S2_bin_2.PNG)  
    >確認：正常に終了すると✅マークが表示される。  
    ![binbit](../images/S2_binBit.png)  
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)の手順 8 で指定した、プロジェクトの保存場所（Location）の以下のパスに FPGA_bitstream_MCU.bin が生成されていることを確認する。  
    ```
    ffpga/
    └── build/
            └── bitstream/
                └── FPGA_bitstream_MCU.bin
    ```
    >確認：FPGA_bitstream_MCU.bin が生成されていれば成功。
    ![bin03](../images/S2_bin_3.PNG)  
1. [10.4 bin ファイルを Shrike-lite に保存し実行する](#104-bin-ファイルを-shrike-lite-に保存し実行する)を参照に Shrike-lite に bin ファイルを保存する。  
1.  Thonny を起動する。
1.  Thonny のシェルで以下のコマンドを実行する。  
    ```
    >>> import shrike                         
    >>> shrike.flash("FPGA_bitstream_MCU.bin")
    ```
    > 確認：正常に実行されていればシェルに以下のメッセージが表示され、Shrike-lite の FPGA 側 LED が１秒間隔で点滅していれば成功。
    ![flash03](../images/S2_flash_3.png)  
    ![flash_final](../images/S2_flash_final.png)  
    
    ※ FPGA の LED 点滅を停止する際は以下のコマンドを実行する。  
    ```
    >>> shrike.reset()
    ```

## 11. マイコンとFPGAの連携
Shrike-lite ではマイコン側の GPIO14,15 と FPGA 側の GPIO18,17 は信号線が直結している。  
それぞれの Pin に役割を持たせる事でマイコンと FPGA 間での連携した動作を行うことが出来る。  
![変数表示](../images/S3_Circuit.png)   
本章では題材に沿ってマイコンと FPGA 間の連携について記載する。  

### 11.1 題材8:マイコンからFPGAを制御  
本節では、マイコン側のボタンを押すごとに、FPGA 側の LED の点滅速度が変化するプログラムを作成する。  
なお、FPGA 側の LED は Shrike-lite 基板上にあるものを使用するため、LED 用の追加配線は不要とする。  
1. タクトスイッチとマイコンを接続するため、次の図のように配線する。  
    ![タクトスイッチ配線図](../images/S1_ButtonLine.png)  
1. Shrike-lite を PC に USB 接続する。  
1. Thonny を起動する。  
1. ファイル名を main.py として  新規作成する。
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)「新規ファイルの作成と PC への保存」を参照する。  
   >注意： すでに main.py が作成されている場合は、新たに作成する必要はない。
1. main.py に、次に記載するプログラムのみを記述する。  
    ```python 
    import shrike
    from machine import Pin
    import time

    button = Pin(6,Pin.IN,Pin.PULL_UP) #　ボタン入力設定
    fpga = Pin(15,Pin.OUT) # FPGA側への信号

    # FPGA側のLED起動
    shrike.flash("FPGA_bitstream_MCU.bin")

    last = 0
    logh = 0
    logl = 0

    while True:
        if button.value() == 1: # ボタン押されていない
            logl = 0
            if last == 1: # 現在押し確定
                logh = logh + 1
                if logh > 10: # 10回連続離されている
                    last = 0 # 離し確定
                    fpga.off() #FPGAへOFFを出力
                    time.sleep_ms(10)

        else: # ボタン押されている
            logh = 0
            if last == 0: # 現在離し確定
                logl = logl + 1
                if logl > 10: # 10回連続押されている
                    last = 1 # 押し確定
                    fpga.on() #FPGAへONを出力
                    time.sleep_ms(10)
    ```  
1. 記述した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。　　
1. Go Configure Software Hub を起動する。  
1. 画面上部にある "FPGA Editor" を押下する。  
1. ファイル名を main.v として新規作成する。
   作成方法は[10.1.2 SLG47910 プロジェクト内での v ファイルを作成](#1012-slg47910-プロジェクト内での-v-ファイルを作成)を参照する。 
   >注意： すでに main.v が作成されている場合は、新たに作成する必要はない。
1. main.v に、次に記載するプログラムのみを記述する。  
    ```verilog
    (* top *) module main #(
        parameter MAX_COUNT = 50_000_000 // 点滅速度基準値
      )(
        (* iopad_external_pin, clkbuf_inhibit *) input clk, // OSC_CLK
        (* iopad_external_pin *) input btn,                 // GPIO17_IN
        (* iopad_external_pin *) output btn_en,             // GPIO17_OE
        (* iopad_external_pin *) output LED,                // GPIO16_OUT
        (* iopad_external_pin *) output LED_en,             // GPIO16_OE
        (* iopad_external_pin *) output clk_en              // OCS_EN
        );

        reg [31:0] counter = 32'd0; // タイマ累積カウンタ
        reg LED_status = 1'b0;      // LED の点灯状態
        reg lastbtn= 1'b0;          // マイコンからの前回の入力信号
        reg [7:0]spd = 8'd0;        // 点滅速度 0~6 段階

        assign LED_en = 1'b1;       // 出力設定
        assign clk_en = 1'b1;       // クロック許可
        assign btn_en = 1'b0;       // 入力設定
        
        always @ (posedge clk) begin
          if((btn == 1'b1)&&(lastbtn == 1'b0)) begin // 入力信号立ち上がり
            spd = spd + 8'd1;       // 速度 UP
            if(spd > 8'd6) begin    // 6 段階目以上であれば0に戻す
              spd = 8'd0;
            end
            lastbtn = btn;          // 前回の入力信号を更新
          end
          else if(btn == 1'b0) begin  // 入力信号が OFF
            lastbtn = btn;          // 前回の入力信号を更新
          end
          counter <= counter + 1'b1; // 累積カウンタを更新

          if (counter > (50_000_000 >> spd)) begin // 累積カウンタが点滅速度の基準値を超えている
            LED_status <= !LED_status;  // LED 点灯状態を反転
            counter <= 32'b0;       // 累積カウンタをクリア
          end
        end

        assign LED = LED_status;

      endmodule 
    ```  
1. I/O Planner には以下のように設定する。  
   ![変数表示](../images/S3_IOPanel.png)   
1. 記述した main.v から bin ファイルを生成する。  
  bin ファイルの作成方法は[10.3 回路データ (.bin) の作り方](#103-回路データ-bin-の作り方) を参照する。  
    >注意： WARNING が表示されるが、外部接続するタクトスイッチに対応する PIN が未割り当てとして表示されることによるものであり、今回の構成では問題なし。  
1. 作成した bin ファイルは Shrike-lite 上へ移動する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
> 確認：ボタンを押すとFPGA側のLEDの点滅速度が変わることを確認できれば成功  
![LED点滅速度変動](../images/S3_LED点滅速度変動.png)    
> 注意：プログラムを停止する場合は、 Thonny 下部のシェルをクリックし、Ctrl キー + C キーを押下する。  

<!--
  記述ルール(書きぶりを全章でそろえる)
  1. 見出し:章は「## 1. 開発環境構築」、節は「### 1.1 ツールのインストール」の形にする。
  2. 手順:番号付きリストで書き、1つの番号に1つの操作。文末は「〜する。」にそろえる。
  3. 確認:手順のあとに「> 確認:〜れば成功」と、成功したかどうかの判断方法を書く。
  4. 注意:まちがえやすい所は「> 注意:〜」と書く。
  5. 画像:画面操作にはスクリーンショットを付ける。images/ に置き、名前は担当番号から始める(例:p1_ext.png)。
  6. 図:処理の流れやタスクの関係は Mermaid で書く。配線は図か写真で、ピン番号と信号名を書く。
  7. プログラム:手順書の中にコードブロックで書き、日本語のコメントを付ける。
  8. バージョン:ツールと SDK のバージョンを書く。
  9. 用語:同じものは同じことばで書く。英数字は半角で、日本語との間に半角スペースを入れる。
  10. つまずいた点:第7章に必ず記録する。
-->
