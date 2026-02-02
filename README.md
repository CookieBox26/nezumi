# nezumi

### Git サブモジュール追加のサンプル

#### 初回追加手順
```sh
# 注意: サブモジュールとして取り込む外部リポジトリは何かコミットがあるようにすること
# (作成したばかりの空リポジトリだと .gitmodules が作成されず上手くいかない)

# この親リポジトリの backyard/ 以下に外部リポジトリ nezumi_backyard を取得する
# (backyard/ を作成しておく必要はないというかむしろ予め作成しないこと)
git submodule add git@github.com:CookieBox26/nezumi_backyard.git backyard
# これで backyard/ 以下に nezumi_backyard が取得され .gitmodules が作成される
# この時点で .gitmodules と backyard がステージされる
# git diff --cached で差分をみると
# .gitmodules は「このパスにこの URL を取得している」というコンフィグであり
# backyard は git 視点以下のようにコミットハッシュを記録したファイルにみえている
# +Subproject commit 64a22c07e2551ca7acefd5231851ce771a5289d3

# コミット・プッシュする
git commit -m "Add submodule"
git push
```

### サブモジュール側更新手順
```sh
# この親リポジトリの下でサブモジュールを更新することができる
cd backyard/
vi README.md
git add README.md
git commit -m "Update README.md"
git push

# サブモジュールのコミットハッシュが変わると親リポジトリにも変更が認識される
cd ..
git status
#        modified:   backyard (new commits)

# 親リポジトリでサブモジュールの更新をコミットする
git add backyard
git commit -m "Update submodule"
git push
```
