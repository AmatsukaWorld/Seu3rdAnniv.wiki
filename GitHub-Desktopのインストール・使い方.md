# GitHubの導入
##  GitHubDesktopを以下の手順でインストール

Mac:
https://docs.github.com/ja/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop?platform=mac

Windows:
https://docs.github.com/ja/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop?platform=windows

インストールしたら、アプリを開く

![GitHubDT-001](https://user-images.githubusercontent.com/26629755/216074482-8148114e-bcb0-4e9b-acb8-8f045522b4e0.png)

Sighn in to Github.comからログイン

![GitHubDT-002](https://user-images.githubusercontent.com/26629755/216074102-14d2e680-118c-4b50-8933-a4f9dd0c41d4.png)こんな感じのがでたら「GitHub～で開く」

メールアドレス等があるのを確認して、Finish

![GitHubDT-003](https://user-images.githubusercontent.com/26629755/216075161-ae26ea04-be84-4a64-8a8e-47c7606ed8c6.png)

この画面出たら何もせず閉じる

![GitHubDT-004](https://user-images.githubusercontent.com/26629755/216076013-17c4cf20-6eef-4cb1-8332-b0320fe61d13.png)


## ローカル環境への紐づけ
[リポジトリのページ](https://github.com/AmatsukaWorld/Seu3rdAnniv)を開き、Code→OpenWithGitHubDesktop

![GitHubDT-005](https://user-images.githubusercontent.com/26629755/216076233-f72a503b-71b1-43ff-b567-5dc92f8d36ca.png)

「Choose…」から同期させるローカルのフォルダを選択
※空のフォルダしか選択できません。
※フォルダを選んだあと、そのフォルダの中に「Seu3rdAnniv」が作られ、その中でファイルが更新されます。

![GitHubDT-006](https://user-images.githubusercontent.com/26629755/216076727-79c5e690-e650-4f57-af99-28bb278833fb.png)

フォルダを選んで「Clone」を押してこんな画面になれば完了。

![GitHubDT-007](https://user-images.githubusercontent.com/26629755/216077815-ce1ce9f1-42c1-4760-9466-58ea2667a339.png)

# 基本的な作業の流れ

## 作業開始時
画面右上の「Fetch origin」を押す。これを必ずやる。
※「origin」はリモートリポジトリ（オンライン上のファイル）
※「Fetch」は更新を確認すること
→「Fetch origin」はリモートのファイルに更新があるか確認するよ～ってこと

![GitHubDT-007](https://user-images.githubusercontent.com/26629755/216077815-ce1ce9f1-42c1-4760-9466-58ea2667a339.png)

「Fetch origin」のまま変わらなければ、何も更新はなかったということ。
しかし、下のように「Pull origin」が表示された場合はそれを押す。
これにより、リモートの情報をローカルにダウンロードし、反映させる
（ローカルのファイルの中身も勝手に更新される）

![GitHubDT-008](https://user-images.githubusercontent.com/26629755/216080145-e720c3ff-0691-422d-b466-c7701fcd0c56.png)

右上が「Fetch origin」になったことを確認したら、
（作成中・このさきを間違えると面倒なので完成するまではやらないこと）

## 作業中
