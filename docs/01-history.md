---
title: history でコマンドの履歴を使う
nav_order: 1
summary: 履歴の見方・呼び出し方(!! や Ctrl+R)、メモリとファイルのしくみ、複数ターミナル、消し方、ほかのシェル(zsh・PowerShell)
keywords: [history, 履歴, コマンド履歴, bash, .bash_history, "!!", "!-2", "!文字列", Ctrl+R, reverse-i-search, HISTSIZE, HISTFILESIZE, HISTFILE, HISTCONTROL, ignoreboth, ignorespace, HISTTIMEFORMAT, histappend, PROMPT_COMMAND, history -a, history -n, history -d, history -c, history -w, history -r, 履歴の番号, 切りつめ, 消えた, 複数のターミナル, 終了した順, --norc, .bashrc, Mac, macOS, zsh, .zsh_history, SAVEHIST, fc -l, 16件, Readline, GNU History, ZLE, PSReadLine, PowerShell, pwsh, Get-History, ConsoleHost_history.txt, 組み込みコマンド, builtin, type history, bind -p, Ctrl+S, stty -ixon, Alt+.]
checked: 2026-12-06
verified: 一部自分で確認
thirdparty: []
source:
  - AI(Claude)が試した(GNU bash 5.3.9、Ubuntu 26.04.1 LTS、WSL2)。Ctrl+R は AI は試していない
  - 本文で「(自分で確認)」と書いたところは、haya256 が自分で確認(2026-12-06)。それ以外は自分では未確認
  - https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html
  - https://www.gnu.org/software/bash/manual/html_node/Bash-History-Builtins.html
  - https://www.gnu.org/software/bash/manual/html_node/History-Interaction.html
  - https://man7.org/linux/man-pages/man1/bash.1.html
  - https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html
  - https://zsh.sourceforge.io/Doc/Release/Parameters.html
  - https://www.gnu.org/software/bash/manual/html_node/Command-Line-Editing.html
  - https://learn.microsoft.com/powershell/module/psreadline/about/about_psreadline
  - https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-linux
---

# history でコマンドの履歴を使う

## 要点

- bash は、打ったコマンドを**履歴**として覚えている。`history` で一覧を見られ、`↑` キー・`Ctrl+R`・`!!` などで呼び出せる
- 履歴は、bash ごとの**メモリ**と、全部の bash で共有する**ファイル**(`~/.bash_history`)の2か所にある。打ったコマンドがファイルに書かれるのは、**bash を終了したとき**
- `history -d` で消えるのは**メモリだけ**。ファイルからも消すには、別の操作がいる
- `HISTFILESIZE` が小さい bash を一度起動しただけで、ファイルの古い行が消えることがある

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

左の数字が**履歴の番号**。下の `!番号` で使う(番号のしくみは「ステップ3」)。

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

### Ctrl+R は、シェルの行編集の機能

`Ctrl+R` は `history` コマンドの機能ではなく、**シェルがコマンド行を編集するための機能**。`history` を打たなくても、プロンプトでいきなり押せば使える。

- bash では **GNU Readline**(行編集のライブラリ)が担当している。機能名は `reverse-search-history`
- 探すのは `~/.bash_history`(ファイル)ではなく、**その bash のメモリにある履歴**(「保存のしくみ」のステップ1)。そのため、`history -d` で消した行や、ほかのターミナルで打ったばかりのコマンドは出てこない。探せるのは最後の `HISTSIZE` 件(1000件)まで
- キーが `Ctrl+R` なのは、エディタの Emacs のキー操作に合わせているため(Emacs で `Ctrl+R` は後ろ向きの検索)。行頭へ移動する `Ctrl+A`、行末へ移動する `Ctrl+E` も同じく Emacs から来ている
- GNU Readline を使うほかのプログラム(`python3` の対話モード、`psql`、`mysql`、`gdb` など)でも、同じ `Ctrl+R` が使える(未確認)

割り当ての確かめ方(AI は試していない):

```bash
bind -p | grep reverse-search
# "\C-r": reverse-search-history
```

関連するキー:

| キー | やること |
|---|---|
| `Ctrl+R` をくり返す | さらに古い候補へ |
| `Ctrl+S` | 逆向き(新しいほう)へ。多くのターミナルでは、画面の出力を止めるキーに取られていて効かない(`stty -ixon` で使えるようになる)(未確認) |
| `Ctrl+G` | 検索をやめて、元の行に戻る |
| `Alt+.` | 直前のコマンドの最後の引数を入れる(これも Readline の機能)(未確認) |

### ほかのシェルでも Ctrl+R は使える(参考)

> 手元で試していない(**未確認**)。AI(Claude)の知識と、各シェルの説明書にもとづく

シェルごとに作りは別だが、どれも `Ctrl+R` で履歴を探せる。番号や件数の指定はシェルによって意味が違う(下の「参考:Mac(zsh)の場合」)ので、迷ったら `Ctrl+R` を使うのが安全。

| シェル | 行編集を担当する部分 | 履歴のファイル |
|---|---|---|
| bash | GNU Readline | `~/.bash_history` |
| zsh(Mac の標準) | ZLE(zsh 独自)。機能名は `history-incremental-search-backward` | `~/.zsh_history` |
| PowerShell | **PSReadLine**(GNU Readline をお手本に Microsoft が作ったモジュール) | Windows:`%APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`、Linux・Mac:`~/.local/share/powershell/PSReadLine/ConsoleHost_history.txt` |
| コマンドプロンプト(`cmd.exe`) | `Ctrl+R` は使えない(かわりに `F7` で履歴の一覧) | なし |

PowerShell について:

- **Linux でも動く**。Windows に最初から入っている Windows PowerShell 5.1 は Windows だけだが、**PowerShell 7**(コマンド名 `pwsh`、オープンソース)は Linux・Mac・Windows で動く。Ubuntu には Microsoft のリポジトリや snap から入れる。Linux のふだんのシェルではなく、入れて `pwsh` と打ったときだけ動く
- 履歴が2種類ある。`↑`・`Ctrl+R` が使う **PSReadLine の履歴**は、過去のウインドウの分も含み、コマンドを実行するたびにすぐファイルに書かれる。`Get-History`(別名 `history`・`h`)で見える **PowerShell 本体の履歴**は、今のウインドウで打った分だけで、保存されない。そのため「`Ctrl+R` では見つかるのに `history` には出ない」ことがある
- 履歴のファイルの場所は `(Get-PSReadLineOption).HistorySavePath` で確かめられる

## 保存のしくみ

### ステップ1:履歴は「メモリ」と「ファイル」の2か所にある

- **メモリ**:起動している bash が、自分の中に持っている履歴。ターミナル(bash)ごとに別々にある。`history`・`↑`・`Ctrl+R` で使うのはこれ
- **ファイル**:`~/.bash_history`。すべての bash が読み書きする1つのファイル

bash は、次のタイミングでメモリとファイルをやりとりする。

```
bash の起動時  :ファイルを読んで、メモリに入れる
コマンドを実行 :メモリに足す(ファイルにはまだ書かない)
bash の終了時  :メモリに増えた分を、ファイルの末尾に足す(histappend のとき)
```

メモリの履歴(履歴リスト)も、`~/.bash_history` も、`history` コマンドも、全部 **bash の中のしくみ**。

```
bash
 ├─ 履歴リスト(メモリ。bash では GNU History というライブラリが管理する)
 ├─ ~/.bash_history(ファイル。起動時に読み、終了時に書く)
 ├─ history コマンド(リストを見る・消す・ファイルとやりとりする)
 └─ Readline(Ctrl+R・↑ で、リストを探す・出す)
```

- `history` コマンドと `Ctrl+R` は、同じ履歴リストを使う別々の機能。`Ctrl+R` は `history` コマンドを通していない。同じリストを見ているので、`history -d` で消すと `Ctrl+R` でも出てこなくなる
- `history` は、`ls` のような独立したプログラムではなく、**bash の組み込みコマンド**(builtin)。外のプログラムからは bash のメモリを見られないので、bash の中に組みこまれている(`cd` が組み込みなのも、外のプログラムからはシェルの今いるフォルダを変えられないから)

```bash
$ type history
history is a shell builtin    ← bash に組みこまれている
$ type ls
ls is /usr/bin/ls             ← 独立したプログラム(ファイル)
```

(`type` の結果は AI が試した)

✅ ステップ1のまとめ:打ったコマンドは、bash を終了するまでファイルには書かれない。履歴のしくみは全部 bash の中にあり、`history` はそれを操作する組み込みコマンド

### ステップ2:メモリにもファイルにも、行数の上限がある

| 変数・設定 | 意味 | Ubuntu の `~/.bashrc` | 設定がないとき |
|---|---|---|---|
| `HISTSIZE` | メモリに覚える行数 | `1000` | 500 |
| `HISTFILESIZE` | ファイルに残す行数 | `2000` | `HISTSIZE` と同じ |
| `HISTFILE` | ファイルの場所 | (書いていない) | `~/.bash_history` |

- 上限を超えると、**古い行から捨てられる**(自分で確認)
- ファイルは、bash の**起動時と終了時**に `HISTFILESIZE` の行数まで切りつめられる(自分で確認)
- `HISTFILESIZE` を指定しないと、`HISTSIZE` と同じ値になる(自分で確認)
- `~/.bashrc` を読まない bash(`bash --norc` など)では、どちらの上限も 500 になる。そのため、`~/.bash_history` を使ったまま `bash --norc` を起動すると、**起動しただけでファイルが 500 行に切りつめられる**(下の「メモ」に、実際に起きたことを書いた)
- `HISTSIZE=3 bash` のように bash の前に書いた変数も、起動した bash が `~/.bashrc` を読むと、そこにある値(`HISTSIZE=1000`)で**上書きされる**(自分で確認)。`~/.bashrc` に書かれていない `HISTFILE` は、指定したまま使われる(自分で確認)
- 試しに上限を変えるときは、ふだんの `~/.bash_history` が切りつめられないよう、`HISTFILE=/tmp/h.txt HISTSIZE=3 bash --norc` のように、**起動する前に**別のファイルを指定する

✅ ステップ2のまとめ:上限を超えた古い行は、メモリでもファイルでも捨てられる

### ステップ3:履歴の番号は、古い行が捨てられても振りなおされない

ふだんのターミナルで `history` を打つと、`1〜1000` ではなく `8〜1007` のように表示されることがある。

- 履歴の番号は、その bash がメモリに入れた行に付けていく**通し番号**
- メモリの上限を超えて古い行が捨てられても、残った行の番号はそのまま(自分で確認)
- `8〜1007` なら、起動時にファイルから 1000 行を読み(1〜1000)、7つ打った(1001〜1007)ので、古い7行(1〜7)が捨てられた、ということ。`history | wc -l` は 1000 になる

番号はターミナルごと・そのときごとに違う。`!番号` を使うときは、そのターミナルの `history` で番号を見てから使う。

✅ ステップ3のまとめ:先頭の番号から、メモリの上限を超えて何行捨てられたかがわかる

### ステップ4:ターミナルを何枚も開いているとき

Ubuntu の `~/.bashrc` には `shopt -s histappend` がある。これがあると、bash は終了時に**その bash で打った行だけ**をファイルの末尾に足す(`histappend` がないときの動きは、この記事では確かめていない)。

そのため、ファイルの中は「打った順」ではなく、「**bash を終了した順**」にかたまりで並ぶ。AI が2つの bash を同時に動かして確かめた結果:

```
打った順: A1 → B1 → A2 → B2(B を先に終了)

~/.bash_history の中:
echo B1   ← 先に終了した B のかたまり
echo B2
echo A1   ← あとで終了した A のかたまり
echo A2
```

関係して起きること:

- ほかのターミナルで打ったコマンドは、`↑` や `Ctrl+R` では出てこない。メモリが別々で、ファイルを読むのは起動時だけだから。新しく開いたターミナルなら、それまでに閉じたターミナルの分は出てくる
- ターミナルを閉じずに WSL ごと止めると、そのメモリの履歴はファイルに書かれずに消えることがある(未確認)
- `HISTTIMEFORMAT` を設定すると、ファイルに実行した時刻(`#1796513854` のような行)も残る。並び順は終了した順のまま

打った順にファイルに書きたいときは、`~/.bashrc` に次を足す。コマンドを1つ実行するたびに、増えた分がファイルに書かれる。

```bash
PROMPT_COMMAND="history -a"
```

AI が同じように確かめると、`A1 → B1 → A2 → B2` の順に並んだ。ただし書かれるのはファイルだけで、ほかのターミナルのメモリには入らない(読みこむには `history -n`)。

✅ ステップ4のまとめ:ファイルの並びは、ふだんは「bash を終了した順」。打った順にしたいなら `history -a`

## 履歴を消す

### コマンドの一覧

| コマンド | やること | ファイルは? |
|---|---|---|
| `history -d 番号` | メモリから、その番号の行を消す | **変わらない** |
| `history -c` | メモリを空にする | 変わらない |
| `history -w` | メモリの中身で、ファイルを**上書き**する | 上書きされる |
| `history -r` | ファイルの中身を、メモリの**末尾に足す** | 変わらない |
| `history -a` | メモリで増えた分を、ファイルの末尾に足す | 足される |

最初から残したくないコマンドは、**先頭に空白を1つ入れて**打つ(` export TOKEN=...`)。Ubuntu の `~/.bashrc` には `HISTCONTROL=ignoreboth` があり、空白で始まるコマンドと、同じコマンドが続いたときの2回目が残らない。

### AI が確かめたこと

ファイルに `echo secret` がある状態から試した。

| やったこと | 結果 |
|---|---|
| bash A で `history -d` だけして終了 | A のメモリからは消えた。**ファイルには残った**(終了時に足されるのは A で打った行だけなので、ファイルの中身は変わらない) |
| A で `history -d` → `history -w`。その前から開いていた bash B は、あとで終了 | `-w` でファイルから消えた。B が終了しても**復活しなかった**(B が足すのは B で打った行だけ)。ただし B のメモリには残っていて、B の `↑` では出てくる |
| 同じ bash で `echo secret` を打ち、すぐ `history -d 番号` で消して終了 | ファイルに書かれなかった |
| ファイルから行を消して `history -r` | メモリに `echo secret` が**残ったまま**で、ほかの行が重複した(`-r` は足すだけ) |
| ファイルから行を消して `history -c` → `history -r` | メモリがファイルと同じになり、消えた |

注意:

- ほかのターミナルが `history -w` を実行すると、そのメモリにある行ごとファイルが上書きされるので、消した行が**復活する**
- `history -w` は、自分のメモリでファイルを上書きする。自分が起動したあとに、ほかのターミナルがファイルに足した行は消える(しくみからの推測。未確認)
- `history -d -1` は「最後の行」を消すが、最後の行は今打った `history -d -1` 自身。番号で消すほうが確実
- `history -c` のあと終了すると、ファイルに数行が余分に足された(打った行を数えるしくみが `-c` でずれるらしい。未確認)

### パスワードなどを打ってしまったとき

1. **打った直後なら**:そのターミナルで `history` で番号を見て、`history -d 番号`。終了前なので、ファイルには書かれない
2. **ファイルにもう書かれていたら**:
   1. ほかのターミナルを閉じる(メモリに残っている分をなくす)
   2. `~/.bash_history` をエディタで開いて、その行を消す
   3. 今のターミナルで `history -c` → `history -r`(メモリをファイルと同じにする)

> **注意**:消すためのコマンドに、消したい文字列を書かない。`sed -i '/mypassword/d' ~/.bash_history` と打つと、この行がパスワードごと履歴に残る。エディタで消すか、先頭に空白を入れて打つ

## 参考:Mac(zsh)の場合

> Linux の話ではないので、参考として書く。Mac で試していない(**未確認**)。zsh の説明書と、macOS の初期設定についての AI(Claude)の知識にもとづく

Mac の標準のシェルは bash ではなく **zsh**(macOS Catalina から)。メモリとファイルの2か所にあること、上限を超えた古い行が捨てられること、`↑`・`Ctrl+R`・`!!` で呼び出せることは同じ。違うのは、`history` の表示のしかたと変数の名前。

| | bash(Linux) | zsh(Mac) |
|---|---|---|
| `history` だけ | メモリにある分を全部(最大 `HISTSIZE` 件) | **最後の 16 件**(`history` は `fc -l` と同じで、範囲を指定しないと 16 件) |
| `history 5` | 最後の 5 件 | **5番から最後まで** |
| 全部見る | `history` | `history 1` |
| 最後の 50 件 | `history 50` | `history -50` |
| メモリの上限 | `HISTSIZE` | `HISTSIZE`(macOS の `/etc/zshrc` では 2000) |
| ファイルの上限 | `HISTFILESIZE` | **`SAVEHIST`**(macOS の `/etc/zshrc` では 1000) |
| ファイル | `~/.bash_history` | `~/.zsh_history` |

- 同じ `history 5` でも、bash と zsh で意味が違う。番号や件数を指定するより、`Ctrl+R` で探すほうが、どちらでも同じように使える
- Mac の「ターミナル」アプリは、ウインドウ・タブごとに履歴を分けて保存するしくみ(`~/.zsh_sessions/`)を持っていて、ふつうの zsh とは保存のされ方が少し違うことがある
- Mac で確かめるとき:`history | wc -l`(16 になるか)、`echo $HISTSIZE $SAVEHIST`(初期値)

## メモ

### 履歴ファイルが切りつめられた(実際に起きたこと)

2026-12-06、この記事のために AI(Claude)が `bash --norc -i` を起動して試したところ、`~/.bash_history` が**500行に切りつめられた**。

- `~/.bashrc` を読まない bash では `HISTFILESIZE` が既定の 500 になり、起動時にファイルが切りつめられた(ステップ2)
- AI は起動したあとで `HISTFILE` を一時ファイルに変えたが、切りつめは起動時に起きるので間に合わなかった
- 閉じていなかった別のターミナルで `history -w ~/bash_history_recovered` を実行し、そのメモリにあった 1000 行を書き出して、消えた行のうち 501 行を取りもどした
- メモリには 1000 行までしか入らないので、それより古い行(最大 999 行)は取りもどせていない可能性がある

### そのほか

- `history` は bash の**組み込みコマンド**(シェルの機能)。`help history` か `man bash` の「HISTORY」で調べる(`man history` だと、プログラマー向けの readline の説明書(`history(3)`)が開くことがある)
- 履歴ファイルには、打ったコマンドがそのまま残る。人に画面を見せたり、ファイルを共有したりするときは気をつける
- 動かしたのは bash だけ。zsh については上の「参考:Mac(zsh)の場合」(未確認)
