[[自作アプリ]]

自分用のAndroidアプリを置くOrganizationとしてKarino2DIYAppというOrganizationを作った。[Karino2DIYApp repositories](https://github.com/orgs/Karino2DIYApp/repositories)

- [[CropPagenate]]
- [Karino2DIYApp/Musimegane: Android magnifier app](https://github.com/Karino2DIYApp/Musimegane) 虫眼鏡アプリ
- [[目ジス]]
- [[単語帳]]

他にもOrganization下はだいたいこのアプリ。

関連ブログ

- [AndroidのDIYアプリで自分が気をつけている事 - なーんだ、ただの水たまりじゃないか](https://karino2.github.io/2026/12/10/android_diy_app_philosophy.html)

## モチベーション

自作アプリをagentで作りまくるようになった結果、いちいちapkを作ったりするのが面倒になってきた。
ただ後でビルドが通らないとかで端末乗り換えの時に苦労しそうなので、
自分用アプリはOrganizationの下に入れてapk作成を自動化する事にする。

開発はデバッグ実行しながら開発していくのでDebug版がどれかの端末には入ったままになる。
そしてrelease用のworkflowを定義しておいて、適当なタイミングでv3とかタグをつけてpushすると
apkがReleaseページに出来る、みたいな感じになっている。

このDIYAppは基本的には自分しか使わないので、いろいろ単純化した方針でやっていきたい。

## バージョンは単なる連番でv1, v2, v3と進める

バージョンコードとバージョンネームを完全に単なるintの連番（1とか2とか）として、スクリプトから上げやすくする。
そしてタグもv1, v2とvで始めたバージョン番号とする。

## タグをpushしたらapkがReleaseページに出来る

このOrganizationでは基本的にはapkのリリースを共通のワークフローテンプレートを使ってリリースする。
release.ymlは以下の移行手順に書いてあるものを使う。

## 新規レポジトリをこれに加える

- [Karino2DIYApp repositories](https://github.com/orgs/Karino2DIYApp/repositories) から新規レポジトリを作成、この時privateになるとCIがコケるので注意
- .github/workflows下にrelease.ymlを作る、下のセクションのシェルスクリプトを実行
- versionNameを1に変えてv1タグをpush

ちなみにprivateだったりOrg下では無くkarino2下になっているとCIがこけた時のメッセージは、以下みたいにTag numberうんちゃら、と出る。

```
"/home/runner/work/CropPagenate/CropPagenate/release-key.jks": Tag number over 30 is not supported
```

## 既存レポジトリの移行手順

- レポジトリのSettings＞General＞Danger Zone＞Transfer ownershipでKarino2DIYAppにする
- Settings＞ActionsでWorkflow permissionsをRead and writeに変更
- ローカルのgitのremoteを以下の感じでセット

```
% git remote -v
origin	git@github.com:karino2/SAFToDo.git (fetch)
origin	git@github.com:karino2/SAFToDo.git (push)
% git remote set-url origin git@github.com:Karino2DIYApp/SAFToDo.git

```

そして以下を実行してrelease.ymlを作る。

```
$ mkdir -p .github/workflows && cat << 'EOF' > .github/workflows/release.yml
name: Build and Release APK

on:
  push:
    tags:
      - 'v*'

jobs:
  call-shared-build:
    uses: Karino2DIYApp/.github/.github/workflows/android-build.yml@main
    secrets: inherit
EOF
```

## Organizationに入れないけど同じworkflowを実行したい場合の設定

- PngNoteのrelease.ymlを持ってくる [PngNote/.github/workflows/release.yml at main · karino2/PngNote](https://github.com/karino2/PngNote/blob/main/.github/workflows/release.yml)
- Secrets＞Secrets and variables＞ActionsのSecretsタブの下のRepository secretsで以下を指定
- Settings＞ActionsでWorkflow permissionsをRead and writeに変更

| 名前 | 何を設定するか |
|-----| -----|
| SIGNING_KEY | 下のpbcopy|
| SIGNING_KEY_ALIAS | release |
| SIGNING_KEY_PASSWORD | パスワードマネージャから |
| SIGNING_STORE_PASSWORD | パスワードマネージャから |

```
base64 -i  ~/your/pass/to/release_keystore_for_github_actions2.jks | tr -d '\n' | pbcopy
```