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
| 最終検証日 | 2026/12/04 |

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
---

## 0. 概要
本章では、この手順書でできること、手順書を進めるうえで必要な機材や前提知識、事前準備について記述する。  
### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->
本手順書は、初めて Shrike-lite を扱う人でも、記載された手順に従って開発環境を構築し、プログラムの作成・実行および基本的な動作確認を行うことができる手順書である。

### 0.2 必要な機材
本節では、手順書を進めるうえで必要な機材について記述する。  
| 品名 | 数量 | 備考 |
|---|---|---|
| Vicharak Shrike-lite | 1台 | 開発対象ボード |
| USB ケーブル( Type-C 、データ通信対応) | 1本 | 給電およびPCとのデータ通信に使用 |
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

#### 事前準備
[0.2 必要な機材](#02-必要な機材)に記述されている機材を準備すること。  

## 1. 開発環境構築
本章では、 Shrike-lite を使用した開発を行うために必要なツール、ドライバのインストール、インストールできたことの確認について説明する。  
### 1.1 ツールのインストール
本節では、 Shrike-lite で MicroPython のプログラムを作成・編集・実行するための開発環境として、 Thonny のインストール手順を説明する。  
1. 下記リンクより、Thonny にアクセスする。  
[Thonny 公式サイト](https://thonny.org/)   
1. **Download version 5.0.1 for Windows・Mac・Linux** から **Windows** にカーソルを合わせる。  
![ダウンロード画面](../images/S1_DownLoad.png)  
1. **thonny-5.0.1-x64.exe** をクリックし、インストーラーをダウンロードする。  
![ダウンロード選択画面](../images/S1_DownLoadSelect.png)  
1. エクスプローラーのダウンロードからダウンロードした **thonny-5.0.1-x64.exe** をダブルクリックする。  
![インストーラー画面](../images/S1_Install.png)  
1. 「Select Setup Install Mode」が開かれ、 **Install for me only (recommended)** をクリックする。  
![インストール設定画面](../images/S1_InstallSet.png)  
1. クリックすると「Set up - Thonny」が開かれ、 **Next** をクリックする。  
![セットアップネクストクリック画面](../images/S1_Setup-Thonny.png)  
1. 「License Agreement」が開かれ、**I accept the agreement** をクリックする。  
![ライセンス許諾画面](../images/S1_LicenseAgreement.png)  
1. **Next** をクリックする。  
![ライセンスネクストクリック画面](../images/S1_LicenseAgreementNext.png)  
1. 「Select Destination Location」が開かれるので、**Next** をクリックする。  
![フォルダ場所ネクストクリック画面](../images/S1_SelectDestinationLocation.png)  
1. 「Select Start Menu Folder」が開かれるので、**Next** をクリックする。  
![スタートアップネクストクリック画面](../images/S1_SelectStartupMenuFolder.png)  
1. 「Select Additional Tasks」が開かれるので、**Create a desktop icon** をクリックする。  
![ショートカット作成画面](../images/S1_SelectAdditionalTasks.png)  
1. **Next** をクリックする。  
![ショートカットネクストクリック画面](../images/S1_SelectAdditionalTasksNext.png)  
1. 「Ready to Install」が開かれるので、**Install** をクリックする。  
![インストールクリック画面](../images/S1_ReadytoInstall.png)  
1. 「 Great success! 」が開かれるので、 Finish を押下して閉じる。  
![フィニッシュ押下画面](../images/S1_Finish.png)  
> 確認：Great success! が表示されると、Thonny のインストールは成功。  

### 1.2 ドライバのインストール
本節ではボードで必要なドライバのインストールについて記載する。  
なお、本ボードでは、USB CDC による通信に Windows 標準ドライバが使用されるため、専用ドライバのインストールは不要である。  
そのため、本手順書ではインストール手順を省略する。  

### 1.3 インストールできたことの確認
本節では、 Thonny のインストールの確認と初期設定、 Shrike-lite の接続確認、 MicroPython ファームウェアの書き込みを行い、開発環境が正常に動作することを確認する。  

#### 1.3.1 Thonny のインストール確認と初期設定
コントロールパネルを使用して、 Thonny が正常にインストールされているか確認する方法について説明する。
1. コントロールパネルを開く。  
![コントロールパネル画面](../images/S1_ControlPanel.png)  
1. **表示方法**をクリックする。  
![表示方法クリック画面](../images/S1_ControlPanelDisplayClick.png)  
1. **カテゴリ**をクリックする。  
![表示方法カテゴリ画面](../images/S1_ControlPanelCategory.png)  
1. **プログラム**をクリックする。  
![プログラムクリック画面](../images/S1_ControlPanelProgram.png)  
1. **プログラムと機能**をクリックする。  
![プログラムと機能クリック画面](../images/S1_ControlPanelFunc.png)  
1. 一覧から **Thonny 5.0.1** を探す。  
    >確認：一覧に Thonny 5.0.1 が表示されていれば、インストールは成功。  
    ![インストール確認画面](../images/S1_ControlPanelInstallCheck.png)  
1. Thonny を起動する。  
1. 「Language :」 を**日本語**にする。  
![初期言語設定画面](../images/S1_ThonnyLanguage.png)  
1. 「InitialSetting :」 を **Standard** にする。  
![初期設定画面](../images/S1_ThonnyInitialSetting.png)  
1. 「Let's go!」 をクリックする。  
![Let'sgo!クリック画面](../images/S1_ThonnyLetsGo.png)  
    >確認：Thonny の上部メニューが日本語で表示されていれば、言語設定は成功。  
    ![設定確認画面](../images/S1_LanguageSetting.png)  

#### 1.3.2 ボードの接続確認
デバイスマネージャーを使用して、 PC が USB 接続された Shrike-lite を正常に認識しているか確認する方法について説明する。  
1. Shrike-lite を PC に USB 接続する。  
1. PC が Shrike-lite を認識しているか、デバイスマネージャーを開いて確認する。  
![デバイスマネージャー検索画面](../images/S1_DeviceManager.png)  
1. USB 接続前には表示されていなかったデバイスマネージャーの「ポート（ COM と LPT ）」を開き、Shrike-lite に対応する COM ポートが表示されていることを確認する。  
接続前  
![接続前画面](../images/S1_COMLPTBefore.png)  
接続後  
![接続後画面](../images/S1_COMLPT.png)  
    > 確認：Shrike-lite に対応する COM ポートが表示されていれば、PC によるボードの認識は成功。  

#### 1.3.3 Shrike 専用 MicroPython の書き込み
Shrike-lite で MicroPython のプログラムを実行するために必要な MicroPython のファームウェアを書き込む。  
なお、本手順で記載する MicroPython のファームウェアは 2026/12/04 のバージョン v1.0.0 のものを記載する。  
1. Shrike_lite の **BOOTボタン** を押しながら PC に USB 接続を行う。  
![BOOTボタン画像](../images/S1_BOOTButton.png)  
1. PC に **RPI-RP2** のドライブが表示される。  
![RPI-RP2ドライブ画面](../images/S1_ExplorerRPIRP2.png)  
1. ドライブを開き、 INDEX.HTM と INFO_UF2.TXT の二つのファイルがあることを確認する。
![BOOTSELモード確認画面](../images/S1_BOOTSELMODE.png)
    >確認： INDEX.HTM と INFO_UF2.TXT が存在する場合、BOOTボタンを押しながらの接続は成功。  
1. 次のリンクから **Shrike 公式 GitHub** の Releases ページ にアクセスする。  
[Shrike 公式 GitHub](https://github.com/vicharak-in/shrike/releases)  
1. Assets から **Shrike-lite-micropython.uf2** をダウンロードする。  
![ShrkeMicroPythonダウンロード画面](../images/S1_ShrikeMicroPythonDownLoad.png)  
1. ダウンロードした Shrike-lite-micropython.uf2 を **RPI-RP2** にコピーする。  
![RPI-RP2コピー画面](../images/S1_MicroPythonCoppy.png)  
    >注意：コピーが完了すると、RPI-RP2 のドライブが自動的に切断され、エクスプローラーが閉じられるのは正常な動作のため、再接続する必要はなし。
1. Thonny を起動する。  
1. 上部のタブから**ツール**をクリックする。  
![ツールクリック画面](../images/S1_ThonnyTool.png)  
1. 開かれた項目から**オプション**をクリックする。  
![オプションクリック画面](../images/S1_ThonnyOption.png)  
1. Thonny オプションの**インタプリタ**をクリックする。  
![インタプリタクリック画面](../images/S1_ThonnyInterpreter.png)  
1. 「どのインタプリタを使用してコードを実行しますか？」を **MicroPython(RP2040)** を選択する。  
![インタプリタ選択画面](../images/S1_OptionSelectCode.png)  
1. 「ポートまたは WebREPL」を ボードの接続確認で確認した**Shrike-lite に割り当てられた COM ポート**を選択する。  
![ポート選択画面](../images/S1_PortSelect.png)  
1. **OK** をクリックする。  
![オプションOKクリック画面](../images/S1_OptionOK.png)  
    >確認：Thonny の右下に「MicroPython (RP2040)」と選択した COM ポート番号が表示されていれば、インタプリタの設定は成功。  
    ![インタプリタ設定確認画面](../images/S1_interpreterSetCheck.png)  
1. 上部のタブから**ファイル**をクリックする。  
![ファイルクリック画面](../images/S1_FileSelect.png)  
1. **新規ファイル**をクリックする。  
![新規ファイル作成画面](../images/S1_NewFileCraft.png)  
1. 作成したファイルに次のコードを記載する。  
    ```python
    import shrike
    print(shrike)
    ```
1. 画面上部のツールバーから緑色の再生ボタンの**現在のスクリプトを実行**をクリック。または **F5 キー**を押下して実行する。  
![実行押下箇所画面](../images/S1_ThonnyRun.png)  
    >確認：シェルに <module 'shrike' from 'shrike.py'> と表示されれば、Shrike モジュールが正常に読み込まれ、Thonny と Shrike-lite 間の通信ができているため、成功。  
    ![書き込み確認画面](../images/S1_ShrikeOK.png)  

## 2. シリアルターミナルの使い方
本章では、PC とマイコン間でシリアル通信を行い、コマンドの送信や実行結果の確認を行う方法について説明する。  
本ボードでは、一般的なシリアルターミナルの代わりに Thonny のシェルを使用し、REPL（対話型実行環境）を通じてマイコンとの通信を行う。  
### 2.1 使用するツールと接続方法
本節では、 REPL を使用するために必要なツールと、 Shrike-lite と PC の接続方法について説明する。  

#### 2.1.1 必要なツール  
| 使用するツール | 接続方法 |
| ------ | ------ |
| Thonny | USB接続 |

#### 2.1.2 接続方法
1. Shrike-lite と PC を USB ケーブルで接続する。  
1. Thonny を起動する。  
1. 上部のタブから**ツール**をクリックする。  
![ツールクリック画面](../images/S1_ThonnyTool.png)  
1. 開かれた項目から**オプション**をクリックする。  
![オプションクリック画面](../images/S1_ThonnyOption.png)  
1. Thonny オプションの**インタプリタ**をクリックする。  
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
REPL を使用する際は、 Thonny のインタプリタと接続先の COM ポートを適切に設定する必要がある。  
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
1. 上部のタブから**ファイル**をクリックする。  
![ファイルクリック画面](../images/S1_FileSelect.png)  
1. **新規ファイル**をクリックして新しいファイルを作成する。  
![新規ファイル作成画面](../images/S1_NewFileCraft.png)  
1. 上部のタブから**ファイル**をクリックする。  
![ファイルクリック画面](../images/S1_FileSelect.png)  
1. **名前を付けて保存**をクリックする。  
![名前を付けて保存画面](../images/S1_NewFileSave.png)  
    >注意：マイコンをつないだままだと「どこに保存しますか？」が表示されるため、**このコンピュータ**を選択する。  
![コンピュータ保存画面](../images/S1_ComputerSave.png)  
1. 任意の保存場所を指定する。  
![ファイル保存先画面](../images/S1_FileLocate.png)  
1. 任意のファイル名を入力する。  
![ファイル名入力画面](../images/S1_FileName.png)  
    >注意：ファイル名に日本語を使用すると、正常に動作しない場合があるため、半角英数字での入力を推奨する。
1. 保存をクリックする。  
![ファイル保存画面](../images/S1_FileSave.png)  

#### 3.1.2 ボードへのファイル転送
1. Shrike-lite と PC を USB ケーブルで接続する。  
1. Thonny を起動する。  
1. 上部のタブから**表示**をクリックする。  
![表示クリック画面](../images/S1_ThonnyDisplay.png)  
1. 開かれた項目から**ファイル**をクリックする  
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
1. ファイル名を **main.py** として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
1. 作成した main.py に、次に記載するプログラムを記述する。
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
1. 作成した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
    >確認：Shrike-lite 基板上の LED が 0.5 秒間隔で点灯・消灯を繰り返していれば成功。  
    ![LED箇所画像](../images/S1_LED.png)  
    >注意：プログラムを停止する場合は、 Thonny 下部のシェルをクリックし、Ctrl キー + C キーを押下する。 

### 4.2 題材2:ボタン入力
本節では、Shrike-lite にボタンを接続し、ボタンを押している間だけ基板上の LED が点灯するプログラムを作成する。  
1. タクトスイッチとマイコンを接続するため、次の図のように配線する。  
![タクトスイッチ配線図](../images/S1_ButtonLine.png)  
1. Shrike-lite を PC に USB 接続する。  
1. Thonny を起動する。  
1. ファイル名を **main.py** として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
1. 作成した main.py に、次に記載するプログラムを記述する。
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
1. 作成した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
    >確認：ボタンを押下している間、 Shrike-lite 基板上の LED が点灯していれば成功。  
    ![LED箇所画像](../images/S1_LED.png)  
    >注意：プログラムを停止する場合は、 Thonny 下部のシェルをクリックし、Ctrlキー + C キーを押下する。  

### 4.3 題材3:UART出力
本節では、タクトスイッチの押下回数をカウントし、 MicroPython の print() を使用して Thonny のシェルに表示するプログラムを作成する。  
1. タクトスイッチとマイコンを接続するため、次の図のように配線する。  
![タクトスイッチ配線図](../images/S1_ButtonLine.png)  
1. Shrike-lite を PC に USB 接続する。  
1. Thonny を起動する。  
1. ファイル名を **main.py** として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
1. 作成した main.py に、次に記載するプログラムを記述する。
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
1. 作成した main.py を Shrike-lite のボード上に保存する。  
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
1. ファイル名を **main.py** として新規作成する。  
   作成方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「新規ファイルの作成と PC への保存」を参照する。  
1. 作成した main.py に、次に記載するプログラムを記述する。  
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
1. 作成した main.py を Shrike-lite のボード上に保存する。  
   保存方法は[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の「ボードへのファイル転送」を参照する。  
1. Thonny 下部のシェルで Ctrl キー + D キーを押下し、ボードの再起動をする。  
    >確認：プログラムを実行し、 Shrike-lite 基板上の LED が 1 秒間隔で点灯・消灯を繰り返していれば成功。  
    ![LED箇所画像](../images/S1_LED.png)  
    >注意：本プログラムは、タイマ割込みによって LED の点滅を制御するため、プログラムの実行終了後もタイマ割込みが継続する。そのため、通常のプログラムのように Ctrl キー + C キーで停止することはできない。  

## 5. コーディング・ビルド・書込み(FreeRTOS)

### 5.1 FreeRTOSの導入・設定
### 5.2 題材5:複数タスク
### 5.3 題材6:タスク間通信

## 6. デバッグ

### 6.1 デバッガの接続(配線図・写真)
### 6.2 デバッグの開始
### 6.3 ブレークポイント・ステップ実行
### 6.4 変数・メモリ・レジスタの確認

## 7. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| | | |
| Thonny のインストール時に、セキュリティに関する警告が表示され、インストールできない | セキュリティ設定によって、インストーラーの実行がブロックされている可能性がある | 講師に確認し、必要に応じてセキュリティ設定を一時的に変更してもらう |
| Icarus Verilog for Windows のインストール時に、セキュリティに関する警告が表示され、インストールできない | セキュリティ設定によって、インストーラーの実行がブロックされている可能性がある | 講師に確認し、必要に応じてセキュリティ設定を一時的に変更してもらう |
| Go Configure Software Hub のインストーラーを展開するときにセキュリティに関する警告が表示され、一部ファイルがブロックされる。 | セキュリティ設定により、展開した一部ファイルが PUA (望ましくない可能性のあるアプリケーション)と認識される可能性がある。 | 存在しなくてもインストールは問題なくできるが、講師に確認し、そのまま進めてもよいか判断をしてもらう |
| BOOT ボタンを押しながら USB 接続しても、USB ドライブとして認識されない | セキュリティ設定によって、USB デバイスへのアクセスが制限されている可能性がある | 講師に確認し、セキュリティ設定や USB デバイスの使用制限を確認してもらう |
| Shrike-lite を USB 接続すると、「USB ドライブをスキャンして修復しますか？」と表示される | Windows が USB ドライブの FAT ファイルシステムに問題があると検出している可能性がある | そのまま使用する場合は「キャンセル」を選択する。警告が繰り返し表示される場合は、USB ドライブ内のファイルをバックアップしたうえで、エラーチェックを実施する。 |
| 誤って Raspberry Pi Pico 用の MicroPython ファームウェアを書き込んでしまった | Shrike-lite 用ではなく、Raspberry Pi Pico 用のファームウェアを書き込んでいる | [1.3.3 Shrike-専用 Micropython の書き込み ](#133-shrike-専用-micropython-の書き込み)を確認し、Shrike-lite 用の MicroPython ファームウェアを改めて書き込む |
| マイコンを USB 接続して Thonnyを実行すると「Unable to connect to COM: could not open port 'COM': PermissionError(アクセスが拒否されました)」と表示される | Thonny 以外のアプリケーションが COM ポートに接続している可能性がある | COM ポートが接続されているアプリケーションを終了し、 Thonny を再起動する。 |
| マイコンにアップロードしたファイルが Thonny で表示されない | マイコンと Thonny でファイル一覧の同期不良が起きている可能性がある | Thonny の上部にある赤のバックエンドをストップリスタートをクリックすることで表示される |

## 8. 参考資料
- [Shrike-lite 編 手順書づくりの進め方](https://docs.google.com/presentation/d/1sjD2kLxCynaxqGSeEuPb-ZoHnahc0-ii_meBPRApkbs/edit?usp=drive_link)
- [手順書テンプレートの使い方](https://docs.google.com/presentation/d/1Bl2NqJz9W8lAkm-M4A8aKznSpVRzpFoKyBHCuVhZBM0/edit?usp=drive_link)
- [Shrike 公式ドキュメント](https://vicharak-in.github.io/shrike/)
- [Shrike-lite 公式回路図](https://github.com/vicharak-in/shrike/blob/main/hardware/shrike-lite/kicad/v1_r0.5/Shrike-lite_Schematics.pdf)
- [RP2040 データシート](https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-2-rp2040-datasheet.pdf)  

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
- 入出力ブロック( I/O Block )  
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
1. アカウントの登録画面が開かれ、言語の設定項目で**日本語**を選択する。  
![RenesasLanguage](../images/S2_renesasJapaneseSetting.png)  
1. メールアドレスに**研修用の Gmail** を入力する。  
![RenesasMailAddress](../images/S2_renesasMailAddress.png)  
1. メールアドレス(確認)は先ほど入力したものと同じ**研修用の Gmail**を入力する。  
![RenesasMailAddress2](../images/S2_renesasMailAddress2.png)  
1. パスワード要件を満たす**任意のパスワード**を入力する。  
![RenesasPassWord](../images/S2_renesasPassWord.png)  
1. パスワードの確認欄に、先ほど入力したものと同じパスワードを入力する。  
![RenesasPassWord2](../images/S2_renesasPassWord2.png)  
1. 姓に**自身の苗字**を日本語で入力する。  
![RenesasLastName](../images/S2_renesasLastName.png)  
1. 名に**自身の名前**を日本語で入力する。  
![RenesasFirstName](../images/S2_renesasFirstName.png)    
1. 会社名に**株式会社ヒップ**を入力する。  
![RenesasCompanyName](../images/S2_renesasCompanyName.png)    
1. 職種の項目で**該当なし**を選択する。  
![RenesasJobName](../images/S2_renesasJobName.png)  
1. Distributor Preference で**その他**を選択する。  
![renesasDistributorPreference](../images/S2_renesasDistributorPreference.png)  
1. 国/地域の項目で**日本**を選択する。  
![RenesasCountry](../images/S2_renesasCountry.png)  
1. 郵便番号に **2200003** を入力する
![RenesasPostalCode](../images/S2_renesasPostalCode.png)  
1. 都道府県の項目で**神奈川県**を選択する。  
![RenesasPrefecture](../images/S2_renesasPrefecture.png)  
1. 市区に**横浜市西区**を入力する。
![RenesasCity](../images/S2_renesasCity.png)  
1. サイトポリシー、プライバシーポリシー、及び輸出管理法や関連規則に同意いたします。に**チェック**を入れる。
![RenesasPolicy](../images/S2_renesasPolicy.png)  
1. アカウントの新規作成をクリックする。  
![RenesasAccount](../images/S2_renesasAccount.png)  
    > 確認：アカウント情報を登録すると以下の画面が表示されると成功。
    ![Renesas03確認](../images/S2_renesas_03_確認.png)
1. アカウント作成後、Gmail に**ルネサス**から届いたメールをクリックする。  
![Gmail](../images/S2_renesasGmail.png)  
1. メール内のリンクをクリックする。  
![Renesas04](../images/S2_renesas_04.png)  
1. アカウント認証が開かれ、登録時に入力した**メールアドレス**を入力する。
![RenesasLoginMailAddress](../images/S2_renesasLoginMailAddress.png)  
1. 登録時に入力した**パスワード**を入力する。  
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
1. クリックすると、プロフィールの入力が求められるため、電話番号の項目に **0453281000** を入力する。  
![PhoneNum](../images/S2_PhoneNum.png)  
1. 住所の項目に**楠町8-8** を入力する。  
![Address](../images/S2_Address.png)  
1. 継続をクリックする。  
![Continue](../images/S2_Continue.png)  
    >確認：go-configure-sw-hub-v6.56.002-win64.zip がダウンロードされると成功。  
    ![Download](../images/S2_InstallerDownload.png)  
1. ダウンロードした zip ファイルを右クリックする。  
![zipRightClick](image.png)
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
1. 画面左側の **Products** をクリックする。
![SLG02](../images/S2_SLG_02.PNG)  
1. 画面右上のメニュー **All families** をクリックする。  
![ALLfamilies](../images/S2_ALLfamilies.png)  
1. **ForgeFPGA** をクリックする。  
![SLG03_1](../images/S2_SLG_03_1.PNG)  
1. 一覧にある **SLG47910V(Rev BB)** を押下する。
![SLG03_2](../images/S2_SLG_03_2.PNG)  
1. **Start new design** を押下する。  
![SLG04](../images/S2_SLG_04.PNG)  
1. 任意のプロジェクト名( Name )を入力する。  
![projectname](../images/S2_SLGProjectName.png)  
1. 任意の保存場所( Location )を選択する。  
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


<!-- ボード独自の追加章がある場合は、ここから「## 9. 〜」として追加する -->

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
