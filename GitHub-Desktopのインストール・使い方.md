# GitHubの導入
##  GitHubDesktopを以下の手順でインストール

Mac:
https://docs.github.com/ja/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop?platform=mac

Windows:
https://docs.github.com/ja/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop?platform=windows

インストールしたら、アプリを開く

![GitHubDT-001](https://user-images.githubusercontent.com/26629755/216074482-8148114e-bcb0-4e9b-acb8-8f045522b4e0.png)

Sighn in to Github.comからログイン

![GitHubDT-002](https://user-images.githubusercontent.com/26629755/216074102-14d2e680-118c-4b50-8933-a4f9dd0c41d4.png)

こんな感じのがでたら「GitHub～で開く」

![GitHubDT-003](https://user-images.githubusercontent.com/26629755/216075161-ae26ea04-be84-4a64-8a8e-47c7606ed8c6.png)

メールアドレス等があるのを確認して、Finish

![GitHubDT-004](https://user-images.githubusercontent.com/26629755/216076013-17c4cf20-6eef-4cb1-8332-b0320fe61d13.png)

この画面出たら何もせずアプリを閉じる


## ローカル環境への紐づけ
ブラウザに戻り、[リポジトリのページ](https://github.com/AmatsukaWorld/Seu3rdAnniv)を開く。

![GitHubDT-005](https://user-images.githubusercontent.com/26629755/216076233-f72a503b-71b1-43ff-b567-5dc92f8d36ca.png)

Code→OpenWithGitHubDesktopをクリック

「GitHub～で開く」がでたら押してGitHubDesktopを起動

起動しない場合は[ここ](https://github.com/AmatsukaWorld/Seu3rdAnniv/wiki/GitHub-Desktop%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%BB%E4%BD%BF%E3%81%84%E6%96%B9#codeopenwithgithubdesktop%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%97%E3%81%AA%E3%81%84%E5%A0%B4%E5%90%88)を参照してから戻ってくれば同じ画面になります。

![GitHubDT-006](https://user-images.githubusercontent.com/26629755/216076727-79c5e690-e650-4f57-af99-28bb278833fb.png)

「Choose…」から同期させるローカルのフォルダを選択

※空のフォルダしか選択できません。

※フォルダを選んだあと、そのフォルダの中に「Seu3rdAnniv」が作られ、その中でファイルが更新されます。

![GitHubDT-007](https://user-images.githubusercontent.com/26629755/216077815-ce1ce9f1-42c1-4760-9466-58ea2667a339.png)

フォルダを選んで「Clone」を押してこの画面になれば完了。ここまできたら、[基本的な作業の流れ](https://github.com/AmatsukaWorld/Seu3rdAnniv/wiki/GitHub-Desktop%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%BB%E4%BD%BF%E3%81%84%E6%96%B9#%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E4%BD%9C%E6%A5%AD%E3%81%AE%E6%B5%81%E3%82%8C)に進んでください

### Code→OpenWithGitHubDesktopで起動しない場合
次のURLをコピー

```
https://github.com/AmatsukaWorld/Seu3rdAnniv.git
```

GitHubDesktopを開く

![ss-add002](https://user-images.githubusercontent.com/26629755/216219500-9ecda87c-faca-4706-89d1-5672843d5159.png)

左上のFile→Clone repository

![ss-add003](https://user-images.githubusercontent.com/26629755/216219608-55f62902-f04c-452c-84a8-9ff8a879b7db.png)

「GitHub.com」「GitHub Enterprise」「URL」のうち、「URL」を選んで上の入力欄にコピーしたURLを入力する。

Choose…のところと同じ画面になるので[ここ](https://github.com/AmatsukaWorld/Seu3rdAnniv/wiki/GitHub-Desktop%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%BB%E4%BD%BF%E3%81%84%E6%96%B9#%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E7%92%B0%E5%A2%83%E3%81%B8%E3%81%AE%E7%B4%90%E3%81%A5%E3%81%91)をクリックして戻って実行していってください。

それも無理なら、「GitHub.com」を押す

![ss-add005](https://user-images.githubusercontent.com/26629755/216221717-21600f88-1f21-4f84-99b1-0f21ab388c37.png)

ログインしていればこんな画面が出て選べると思うので「AmatsukaWorld」の「AmatsukaWorld/Seu3rdAnniv」をクリックして、画面は違いますが下の「Choose…」を選んでやることは[ここ](https://github.com/AmatsukaWorld/Seu3rdAnniv/wiki/GitHub-Desktop%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%BB%E4%BD%BF%E3%81%84%E6%96%B9#%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E7%92%B0%E5%A2%83%E3%81%B8%E3%81%AE%E7%B4%90%E3%81%A5%E3%81%91)に戻ってやる手順と同じです

# 基本的な作業の流れ
※この時点やこの先の手順にて、「Authentication Failed」というエラーで、「Username」「Password」の入力欄が出ていて進めない場合はGitHubのユーザー名とパスワードでログインしてください

このリポジトリは、[AmatsukaWorldのOrganization](https://github.com/AmatsukaWorld)に所属しているメンバーしか編集できないため、ログインが求められています。

## 作業開始時
![GitHubDT-007](https://user-images.githubusercontent.com/26629755/216077815-ce1ce9f1-42c1-4760-9466-58ea2667a339.png)

GitHubDesktopの画面右上の「Fetch origin」を押す。これを必ずやる。

※「origin」はリモートリポジトリ（オンライン上のファイル）

※「Fetch」は更新を確認すること

→「Fetch origin」はリモートのファイルに更新があるか確認するよ～ってこと

押して読み込み中な感じのアイコンが出て、「Fetch origin」のまま変わらなければ、何も更新はなかったということ

![GitHubDT-008](https://user-images.githubusercontent.com/26629755/216080145-e720c3ff-0691-422d-b466-c7701fcd0c56.png)

このように「Pull origin」が表示された場合はそれを押す。
これにより、リモートの情報をローカルにダウンロードし、反映させる
（ローカルのファイルの中身も勝手に更新される）

右上が「Fetch origin」になったことを確認したら、
「Current branch」（Fetch originの左）をクリック

![ss-007](https://user-images.githubusercontent.com/26629755/216102140-559feef8-53b3-496f-87ad-c6dd872b2435.png)

mainにチェックが入ってるのを確認する（入っていなければ「main」にチェック入れる）

mainなのを確認したら「New branch」（Pull requestsの文字のすぐ下、Filter…とある入力欄の右）を押す

![ss-008](https://user-images.githubusercontent.com/26629755/216102175-35f3eaba-b411-4158-a934-2a08a382df1b.png)

新しい作業用ブランチ（別の保存場所みたいなもの）を作成する。Nameを入力
（半角英数字のみ。作業内容を入れるか、わからなければ「yukuduri-dev-230202」のように名前や日付を入れてみる。devは"develop"の略、開発の意味）

Create branchを押す。

![ss-009](https://user-images.githubusercontent.com/26629755/216102401-b5be9424-4b33-4f1a-89ce-b3eb4b73f240.png)

Switch branchを押してブランチを今作ったものに切り替える。

※画像は、新しく作業する前にブランチを作成したときのもの。変更がなければ選択肢は表示されないのでそのままCreate branch。

変更がある場合は、「Bring my changes~」を選んでからSwitch branchを押せば変更内容を保持できる。「Leave～」を選んだ場合は変更が破棄される（最新のmainブランチの内容のみが引き継がれる）

※ブランチを変更するときも「Bring my changes~」を選んでから切り替えれば変更を保持してブランチを切り替えられる。

以降、「Current branch」にてブランチを変更した場合、後述のコミットをしない限り作業内容は失われ、選択したブランチの最新のコミットの状態に自動的に変更される。
**そのため、作業中は必ず新しく作った作業用ブランチから変更しないこと。**

この状態で作業を開始すれば、最新のmainブランチの内容からの変更ができる。

## 作業終了後
![ss-010](https://user-images.githubusercontent.com/26629755/216104670-cbe834ca-8e36-495e-b555-d55e13ddb0ba.png)

変更を行ったファイルとその内容が表示されている。デフォルトではすべての「変更されたファイル」が選択されている。通常は選択のチェックはこのままにする。
左下にコミットメッセージを追加する。

上には短く、下では詳しく（下を省略しても可だが、何のために何を変更したかくらいは最低限書く。どのファイルを触ったのかはわかるので書いても書かなくてもいい。
書いたら「Commit to ～（新しいブランチ名）」を押す。

![ss-011](https://user-images.githubusercontent.com/26629755/216105321-d0ba4d17-d3b8-42ea-a9bd-5cdf35b28b22.png)

No local changesが表示されたのを確認したら、「Publish branch」でローカルの変更データ（コミット履歴）をリモートにアップロード（反映）する。

![ss-013](https://user-images.githubusercontent.com/26629755/216105762-748aa2ff-3057-4632-9ff4-abce7719a9e8.png)

「Publish branch」が「Fetch origin」になれば完了。続けてPull request（プルリクエスト）を作成する。
「Create Pull Request」を押す。

![ss-014](https://user-images.githubusercontent.com/26629755/216105832-9528d7e5-3731-4372-bca1-2e54f3abcdde.png)

このような画面になるので、「Create pull request」を押せば、あとはレビューを待ってmainに統合（マージ）されるのを待つだけ。

マージされた後、リモート側のブランチは削除するが、ローカル側にはまだ作業用ブランチが残っているので、
プルリクエストが承認されて、[Seu3rdAnniv](https://github.com/AmatsukaWorld/Seu3rdAnniv)をブラウザで開き、
「main」と書いてるところをクリックして作業用ブランチが無くなっていたら、GitHubDesktop上でCurrent branch→その作業用ブランチの上で右クリック

![ss-a001](https://user-images.githubusercontent.com/26629755/216111361-7b2dac96-0b88-45d4-9a95-45351d8ba114.png)

Delete…を押す

![ss-a002](https://user-images.githubusercontent.com/26629755/216111374-0d1e5bdf-9c35-4ac1-a3b2-fb33b4647595.png)

次に出るこの画面でDeleteを押すとローカルからも消せる（消せないハズだと思うけど「main」は消さないよう注意）。リモートにまだブランチが残っていれば「Fetch origin」→「Pull origin」で戻ってくる。

## （Option)作業途中で状態を保存/復元
こっちが本来のGitの使い方。ただ、ちょっと難しいので慣れてきたとか、Gitを理解してるのを推奨。

これは「Create Pull Request」でプルリクを送る前に実行してください。

### 途中状態を保存
作業途中で変更したファイルを選択（ステージング）し、コミットメッセージを書いてコミットすることでその状態を保存できる。

このときは特定のファイルだけ選んでコミットしてもいい。

「Publish branch」はやってもやらなくてもどっちでもいいが、最終的に作業が完了しプルリクを送る際には、すべてのファイルの変更をコミットし、
No local changesが表示されたのを確認してから、「Publish branch」してプルリクを送ること。

尚、複数のコミットをしてからプルリクを送る場合は、プルリク送信画面にて、その日の作業内容などを一通り書いてから送ってください。

### 途中状態を復元
作業途中で元に戻したくなった場合は、復元ができる。その場合は、一度今の状態をすべてステージングし、コミットを行う。

その後、左上のChanges右のタブ、Historyを押す。最新のコミットを右クリック→「Revert…」を押すことでその変更をなかったコトにできる。

**「Revert…」を押すことで、「なかったこと」にするので、「そのコミットまで戻る」という意味ではないので注意。**

複数のコミットを戻す場合、最新のコミットから順にRevert（リバート）を行い、戻したいコミットの手前に来たら止める。
※このリバートもコミットとなるので、行き過ぎた場合は再度最新のそのリバートしたコミットをRevertすれば戻れはする。

