---
title: history でコマンドの履歴を使う
nav_order: 1
summary: 履歴の見方・呼び出し方(!! や Ctrl+R)、保存のしくみと注意点
keywords: [history, 履歴, コマンド履歴, bash, .bash_history, "!!", "!-2", "!文字列", Ctrl+R, reverse-i-search, HISTSIZE, HISTFILESIZE, HISTCONTROL, ignoreboth, ignorespace, HISTTIMEFORMAT, histappend, history -d, history -c, history -w, 切りつめ, 消えた]
checked: 2026-12-06
verified: 未確認
thirdparty: []
source:
  - AI(Claude)が試した(GNU bash 5.3.9、Ubuntu 26.04.1 LTS、WSL2)。自分では未確認。Ctrl+R は AI は試していない
  - https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html
  - https://www.gnu.org/software/bash/manual/html_node/History-Interaction.html
  - https://man7.org/linux/man-pages/man1/bash.1.html
---

# history でコマンドの履歴を使う

## 要点

- bash は、打ったコマンドを**履歴**として覚えている。`history` で一覧を見られ、`↑` キー・`Ctrl+R`・`!!` などで呼び出せる
- 履歴は、ターミナルを開いている間は**メモリ**に、閉じるときに **`~/.bash_history`**(ファイル)に保存される
- 覚える数は `HISTSIZE`(メモリ)と `HISTFILESIZE`(ファイル)で決まる。**`HISTFILESIZE` が小さい bash を一度起動しただけで、履歴ファイルの古い行が消える**ことがある

## 履歴を見る

```bash
history        # 全部(番号つき)
history 5      # 最後の5件
history | grep ssh   # ssh を含むものだけ
```

出力の例:

```
  501  echo one
  502  echo two
  503  history
```

左の数字が**履歴の番号**。下の `!番号` で使う。

## 履歴を呼び出す

| 操作 | やること |
|---|---|
| `↑` / `↓` | 1つ前・1つ後のコマンドを出す(Enter で実行) |
| `Ctrl+R` → 文字を打つ | その文字を含む、いちばん新しいコマンドを探す(`reverse-i-search`)。もう一度 `Ctrl+R` でさらに前を探す。Enter で実行、`→` などで編集、`Ctrl+G` でやめる |
| `!!` | 直前のコマンドをもう一度 |
| `!-2` | 2つ前のコマンド |
| `!503` | 履歴の番号 503 のコマンド |
| `!ech` | `ech` で**始まる**、いちばん新しいコマンド |
| `!?world?` | `world` を**含む**、いちばん新しいコマンド |

- `!` で呼び出すと、実際に動かすコマンドが**先に1行表示されてから**実行される(下の例)
- 一番よく使うのは `sudo !!`(「権限がありません」と言われた直前のコマンドを、`sudo` を付けてやり直す)

```bash
$ echo hello world
hello world
$ !!
echo hello world     ← 実行するコマンドが表示される
hello world
```

> **注意**:`!` で始まる呼び出しは、確かめずにすぐ実行される。`rm` などを `!rm` で呼ぶのは危ない。不安なときは `Ctrl+R` で探して、中身を見てから Enter を押す

## 履歴を消す

```bash
history -d 503   # 番号 503 を消す
history -c       # メモリの履歴を全部消す(ファイルはそのまま)
```

- パスワードやトークンを、うっかりコマンドに書いてしまったときに使う。ただし `~/.bash_history` に**もう書かれていたら、ファイルからも消す**必要がある
- 最初から残したくないコマンドは、**先頭に空白を1つ入れて**打つ(` export TOKEN=...`)。Ubuntu の `~/.bashrc` には `HISTCONTROL=ignoreboth` があり、これで空白で始まるコマンドと、同じコマンドが続いたときの2回目が残らない

## 保存のしくみ

```
ターミナルを開く ── ~/.bash_history を読む(メモリへ)
     │
  コマンドを打つ ── メモリの履歴に足していく
     │
ターミナルを閉じる ── メモリの履歴をファイルに書く
```

関係する変数(Ubuntu の `~/.bashrc` の初期値):

| 変数・設定 | 意味 | Ubuntu の `~/.bashrc` |
|---|---|---|
| `HISTFILE` | 履歴ファイルの場所 | (書いていない。`~/.bash_history`) |
| `HISTSIZE` | メモリに覚える数 | `1000` |
| `HISTFILESIZE` | ファイルに残す行数。**これを超えた古い行は消される** | `2000` |
| `HISTCONTROL` | 残さないものの指定。`ignorespace`(空白で始まる)・`ignoredups`(続けて同じ)・`ignoreboth`(両方) | `ignoreboth` |
| `shopt -s histappend` | 閉じるとき、ファイルを**上書きせずに足す**。ターミナルを何枚も開いても、ほかの窓の履歴が消えない | 書いてある |
| `HISTTIMEFORMAT` | 設定すると、`history` に**日時**が出る | (書いていない) |

日時を出したいとき:

```bash
HISTTIMEFORMAT='%F %T  '
history 1
#   14  2026-12-06 08:37:34  history 1
```

ずっと使うなら `~/.bashrc` に書く。設定するとファイルにも `#1796513854` のような時刻の行が入るようになる。

## メモ

### 履歴ファイルが切りつめられた(実際に起きたこと)

2026-12-06、この記事のために AI(Claude)が `bash --norc -i`(`~/.bashrc` を読まない対話の bash)を起動して試したところ、`~/.bash_history` が**500行に切りつめられた**。

- `~/.bashrc` を読まない bash では `HISTFILESIZE` が既定の **500** になる
- bash は**起動したとき**にも、履歴ファイルを `HISTFILESIZE` の行数に切りつめる。起動したあとで `HISTFILE` を変えても間に合わない
- 古い行は、閉じていなかった別のターミナルで `history -w ~/bash_history_recovered` を実行し、そのターミナルのメモリにあった分(`HISTSIZE` の 1000 件)を書き出して、一部を取りもどした

試すときは、**起動するコマンドの前**で履歴ファイルを別にする:

```bash
HISTFILE=/tmp/h.txt bash --norc -i
```

### そのほか

- `history` は bash の**組み込みコマンド**(シェルの機能)。`help history` か `man bash` の「HISTORY」で調べる(`man history` だと、プログラマー向けの readline の説明書(`history(3)`)が開くことがある)
- 履歴ファイルには、打ったコマンドがそのまま残る。人に画面を見せたり、ファイルを共有したりするときは気をつける
- 動かしたのは bash だけ。zsh など、ほかのシェルでは変数の名前やファイル(`~/.zsh_history` など)が違う(未確認)
