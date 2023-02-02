# Git解説まとめ
## Gitの基本
- Gitとはそもそも何か
  - [Gitを使ったバージョン管理｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/01/ "Gitを使ったバージョン管理｜サル先生のGit入門【プロジェクト管理ツールBacklog】")

- リポジトリ：ローカルとリモート
  - [履歴を管理するリポジトリ｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/02/ "履歴を管理するリポジトリ｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- コミットとは
  - ※GitHub Desktopやブラウザ上のGitHubにおけるコミットメッセージの書き方はリンク先の内容とは異なります。
  - [変更を記録するコミット｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/03/ "変更を記録するコミット｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- ステージング（インデックスにコミットするファイルを登録する）
  - [ワークツリーとインデックス｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/04/ "ワークツリーとインデックス｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- プッシュ：ローカルの変更（コミット履歴）をリモートへ
  - [ここ](https://github.com/AmatsukaWorld/Seu3rdAnniv/wiki/GitHub-Desktop%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%BB%E4%BD%BF%E3%81%84%E6%96%B9#%E4%BD%9C%E6%A5%AD%E7%B5%82%E4%BA%86%E5%BE%8C)で「Publish branch」を押してやっているのは「プッシュ」（Push）です。
  - [リモートリポジトリにプッシュする｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/09/ "リモートリポジトリにプッシュする｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- クローン
  - [ここ](https://github.com/AmatsukaWorld/Seu3rdAnniv/wiki/GitHub-Desktop%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%BB%E4%BD%BF%E3%81%84%E6%96%B9#%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E7%92%B0%E5%A2%83%E3%81%B8%E3%81%AE%E7%B4%90%E3%81%A5%E3%81%91)で「ローカル環境への紐づけ」と称してやっているのが「クローン」です。
  - [リモートリポジトリをクローンする｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/10/ "リモートリポジトリをクローンする｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- プル：リモートの内容をローカルに反映する
  - [リモートリポジトリからプルする｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/11/ "リモートリポジトリからプルする｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- マージ：変更内容（コミット）を統合
  - 複数人で開発を行った場合、例えば同時に2人が作業していると2人の変更内容を統合（マージ）する必要があります。
  - [変更履歴のマージ｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/17/ "変更履歴のマージ｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- コンフリクト（競合）
  - マージの際、通常は自動で統合されますが、2人が同じ箇所を変更していると競合（コンフリクト）が発生します。
  - [競合の解決｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/intro/18/ "競合の解決｜サル先生のGit入門【プロジェクト管理ツールBacklog】")

## Gitをもっと便利に使う（発展編）
上記のように、1つのブランチのみで作業をしていると、コンフリクトしたときなどに作業が面倒です。
ブランチとプルリクエストを用いてもっとラクに管理できます。ここでは、今回の運用にあたって知っておいてほしいことをまとめます。

### ブランチによる運用
作業用のブランチを個別に切ってもらうようお願いしていますが、ここではブランチについて一通り学びます。
- [ブランチとは｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/stepup/01/ "ブランチとは｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- [ブランチの運用｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/stepup/02/ "ブランチの運用｜サル先生のGit入門【プロジェクト管理ツールBacklog】")

### ブランチの切り替え：GitHubDesktopでは、「Switch branch」がこれに相当します。
[ここ](https://github.com/AmatsukaWorld/Seu3rdAnniv/wiki/GitHub-Desktop%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%BB%E4%BD%BF%E3%81%84%E6%96%B9#%E4%BD%9C%E6%A5%AD%E9%96%8B%E5%A7%8B%E6%99%82)の作業開始時の最後の方で言っている、「Bring my changes~」は以下ページでの「stash」に変更内容を保持してブランチを切り替えてからまた戻してくれます。
- [ブランチの切り替え｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/stepup/03/ "ブランチの切り替え｜サル先生のGit入門【プロジェクト管理ツールBacklog】")

### ブランチの統合
分岐させたブランチを分岐元のブランチに統合（マージ）します。後述のプルリクエストを用いた運用では、「プルリクエスト作成者」ではなく、「レビュー担当者」がやります。
今回の運用では、「レビュー担当者」を私（ゆくどり）が努めます。
- [ブランチの統合｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/stepup/04/ "ブランチの統合｜サル先生のGit入門【プロジェクト管理ツールBacklog】")

### ブランチの運用
今回は、作業のたびに「main」ブランチから分岐させ、機能の追加などを行ってから、「プルリクエスト」作成後、レビュー担当者が「main」へマージさせる運用です。
- [トピックブランチと統合ブランチでの運用例｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/stepup/05/ "トピックブランチと統合ブランチでの運用例｜サル先生のGit入門【プロジェクト管理ツールBacklog】")

### 複数ブランチ運用時でのプルとプッシュ
今回の運用では、コンフリクトを極力へらすため、作業直前にmainから分岐させたブランチを作成します。
作業を行ったあとプルリクエストを行い、コンフリクトなどの解決はレビュー担当者が行います。

- プル（基本編の内容掘り下げ）
  - [pull｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/stepup/14/ "pull｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- フェッチ：リモートの状態を取得
  - Git用語的には「プル＝フェッチ+マージ」ですが、GitHubDesktopでは先に一度フェッチを行い更新があるか確認してから「プル」を行う必要があるようです。
- プッシュ：GitHubDesktop上では「Publish branch」がこれに相当します。
  - ローカルでブランチを作成しただけでは、リモートにそのブランチが作成されていません。そのため、プッシュを行いリモートにも反映させる必要があります。
## プルリクエストを用いた運用
プルリクエストを用いた運用の例が紹介されています。
- [プルリクエストとは？｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/pull-request/01/ "プルリクエストとは？｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- [プルリクエストのメリット｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/pull-request/02/ "プルリクエストのメリット｜サル先生のGit入門【プロジェクト管理ツールBacklog】")
- [プルリクエストを使った開発プロセス｜サル先生のGit入門【プロジェクト管理ツールBacklog】](https://backlog.com/ja/git-tutorial/pull-request/03/ "プルリクエストを使った開発プロセス｜サル先生のGit入門【プロジェクト管理ツールBacklog】")

今回の運用では、最新のmain（「Fetch origin」→「Pull origin」）からブランチを分岐（「Create branch」→「Switch branch」）→作業→保存（コミット）→プッシュ（「Publish branch」）→プルリクエスト作成の流れで行います。

これは主に、コンフリクトを防ぐのが目的です。
作業用ブランチをmainから分岐させていることで、コンフリクトが起こる可能性があるのはmainへの「マージ」のときのみですが、「マージ」はレビュー担当が行うので、「プルリクエスト」の作成者はコンフリクトを治す必要がありません。

また、ついでに変更内容もレビューできる（本来はこの使い方が正しい）ので、おかしなところがあったら指摘したり、もっとこうしたら、などとアドバイスできます。
