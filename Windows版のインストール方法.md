## 1. scrcpyをダウンロードする

[scrcpy v2.0.0](https://github.com/Genymobile/scrcpy/releases/tag/v2.0)の[scrcpy-win64-v2.0.zip](https://github.com/Genymobile/scrcpy/releases/download/v2.0/scrcpy-win64-v2.0.zip)を選択してscrcpyをダウンロードする。

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/8c868090-ba99-4089-930a-3e8b52a1fe9a)

## 2. ダウンロードしたscrcpy-win64-v2.0.zipを任意の場所に展開(解凍)する

scrcpy-win64-v2.0.zipが保存されている場所を確認する。

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/10ecfab2-ad9f-474a-ab6d-9354c361d3a8)

scrcpy-win64-v2.0.zipをzip解凍ツールで展開する。(今回はダウンロードフォルダにそのまま展開しています)

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/de57cb85-59f2-4574-9ac3-c5b9b38ff2fe)

## 3. ScrcpyHubのインストーラーをダウンロードする

[Scrcpy v2.1.0](https://github.com/kaleidot725/ScrcpyHub/releases/tag/v2.1.0)の[ScrcpyHub-2.1.0.msi](https://github.com/kaleidot725/ScrcpyHub/releases/download/v2.1.0/ScrcpyHub-2.1.0.msi)を選択してScrpyHubのインストーラーダウンロードする

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/255a5804-1cb0-4480-b628-69d1476b8df7)

## 4. ScrcpyHubのインストールする

ダウンロードしたScrcpyHubのインストーラーを起動して下記の手順でScrcpyHubをインストールします。

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/d0b96423-ca61-4271-a2ce-d9316276ccde)

インストーラーが起動したら「次へ」をクリックする

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/502b854b-4592-41ea-9c4c-e40efbc2735a)

ScrcpyHubのインストール先を入力して「次へ」をクリックする
（インストール先はアプリを起動する際に必要になりますので、書き控えておいてください）

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/16839c8f-3f26-4785-9e93-f827b225aacd)

「インストール」をクリックして、インストールを開始する

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/ae95bd77-2585-4dae-9da8-310ffe981e2c)

これでインストール完了なので、「完了」をクリックして、インストーラーを終了する

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/66b4bba8-0a7c-470c-a938-dad39eb406b6)

# 5. ScrcpyHubを起動して、初期セットアップを実施する

ScrcpyHubをインストールしたフォルダを開き、ScrcpyHub.exeをクリックして起動する

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/946f4cca-0001-4338-b736-5c8c17a598e5)

ScrcpyHubが起動したら、右上の「設定アイコン」をクリックして設定画面を開く

![image](https://github.com/kaleidot725/ScrcpyHub/assets/23740796/93251cd9-43ec-4a88-b279-029cd7e00aa1)

手順2で展開したscrcpy-win64-2.0のフォルダにあるadb.exeとscrcpy.exeのファイルパスをコピーして、ADB LocationとScrcpy Locationに貼り付けて「Save」をクリックする。

https://github.com/kaleidot725/ScrcpyHub/assets/23740796/51e555f0-12ab-41f0-822f-ceacdfec884c


# 6. 動作確認する

ScrcpyHubのセットアップが完了した状態で「開発者向けオプションのUSBデバッグを有効化したAndroid端末」を接続すると、  
以下のようにScrcpyHubの端末一覧に表示されてミラーリングができるようになります。

https://github.com/kaleidot725/ScrcpyHub/assets/23740796/675238f5-91c1-43d0-aa7d-4afa6a0dccf2

※「開発者向けオプションのUSBデバッグを有効化」がわからない方は下記の参考資料を確認ください。

- [AndroidでUSBデバッグを有効/無効にする方法! 設定をオンオフ切り替えよう](https://sp7pc.com/google/android/39763)
