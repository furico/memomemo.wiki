- [Python](Python)
- [Vim](Vim)

## コマンド

### インターネット上のファイルをテキストに保存

```
curl {url} > {file_name}
```

### lsコマンドのオプション

linuxのls。

```
-F
# ファイルタイプを示す文字を付付ける。
#　*　⇒　実行可能ファイル
#　/　⇒　ディレクトリ
#　@　⇒　シンボリック・リンク
```

## Git

### サブモジュールを更新する

```
git submodule update --init
git submodule update
```

### コミットログ編集時のエディタをVimにする

```sh
# 日本語が文字化けしないようエンコードはutf-8指定。
$ git config --global core.editor 'vim -c "set fileencoding=utf-8"'
```

```sh
# Mac の場合はこうかな
$ git config --global core.editor /Applications/MacVim.app/Contents/MacOS/Vim
```
