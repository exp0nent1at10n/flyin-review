# edgecase

[testcase/](../testcase/README.md) に入れていない入力を試す地図。

<a id="toc"></a>
## 目次
- [使い方と共通の約束](#rules)
- [01_accept](#accept)
- [02〜06: 1 ファイルに複数のケース](#chain)
- [07_start_end](#start-end)
- [08_bytes](#bytes)
- [09_whole_file](#whole-file)
- [手で試すこと](#manual)
- [聞くこと](#ask)

<a id="rules"></a>
## 使い方と共通の約束
- 相手の実装に地図のパスを渡して実行する。
- 期待は次の 3 つのどれか。
  - 受理: 最後まで動き、動きを出力する。
  - 拒否: メッセージを出して 0 以外の終了コードで終わり、Traceback が出ないこと。
  - 判断: 受理でも拒否でもよいが、Traceback を出さず、止まらなくならないこと。理由を[聞くこと](#ask)で聞く。
- どの期待でも、Traceback が出れば不合格。受理したあと、表示するときに落ちるのも同じ。
- 実行は、多くて 55 回(誤りをまとめて出す実装なら 22 回)。時間が足りなければ、番号の小さいものから回す。

[目次に戻る](#toc)

<a id="accept"></a>
## 01_accept

| ファイル | 期待 |
|---|---|
| [01_accept_all.txt](01_accept/01_accept_all.txt) | 受理し、最小 3 ターン |

- 4 ターンなら、5 行目のタグ、6・7 行目のゾーン、16 行目の接続のどれかを読めていない。10 ターン以上なら、4 行目の `max_drones=1` を当てはめている。
- 落ちたら、まず 6・7 行目の `[color=...]` を消して試す。

[目次に戻る](#toc)

<a id="chain"></a>
## 02〜06: 1 ファイルに複数のケース
- 実行が止まったら、止まった行の先頭に `#` を付けて、もう一度実行する。誤りをまとめて出す実装なら、1 回で全部見られる。
- 判断のケースを受理すると、次のケースへ進む。全部のケースが通れば、1 機が 1 ターンで e に着いて終わる。
- 日本語のコメントを含む(UTF-8)。これで読めない実装なら、コメントの行を消して試し、[08_bytes](#bytes) と合わせて理由を聞く。

| ファイル | 拒否の行 | 判断の行 |
|---|---|---|
| [02_numbers/01_not_integer.txt](02_numbers/01_not_integer.txt) | 6・8・10 | |
| [02_numbers/02_int_accepts.txt](02_numbers/02_int_accepts.txt) | | 6・8・10 |
| [02_numbers/03_sign_and_zero.txt](02_numbers/03_sign_and_zero.txt) | | 6・8・10 |
| [03_structure/01_order.txt](03_structure/01_order.txt) | 2・8・10 | 11 |
| [03_structure/02_missing_parts.txt](03_structure/02_missing_parts.txt) | 6・9・10 | |
| [03_structure/03_extra_parts.txt](03_structure/03_extra_parts.txt) | 6・8・10 | |
| [04_spelling/01_spacing.txt](04_spelling/01_spacing.txt) | | 6・8・10・12 |
| [04_spelling/02_letter_case.txt](04_spelling/02_letter_case.txt) | | 6・8・10・12 |
| [04_spelling/03_comments.txt](04_spelling/03_comments.txt) | | 6・8・10・12 |
| [05_metadata/01_keys.txt](05_metadata/01_keys.txt) | | 6・8・10・11 |
| [05_metadata/02_links.txt](05_metadata/02_links.txt) | | 7・9・10 |
| [05_metadata/03_colors.txt](05_metadata/03_colors.txt) | | 6・8・9 |
| [06_names/01_names.txt](06_names/01_names.txt) | | 6・8・10・11 |

[目次に戻る](#toc)

<a id="start-end"></a>
## 07_start_end

| ファイル | 期待 |
|---|---|
| [01_start_blocked.txt](07_start_end/01_start_blocked.txt) | 判断。動きを出すなら 3 ターン |
| [02_end_blocked.txt](07_start_end/02_end_blocked.txt) | 判断。受理なら「道がない」とはっきり報告して止まる |
| [03_end_restricted.txt](07_start_end/03_end_restricted.txt) | 判断。3 ターンか 4 ターン |

[目次に戻る](#toc)

<a id="bytes"></a>
## 08_bytes

| ファイル | 中身 | 期待 |
|---|---|---|
| [01_not_utf8.txt](08_bytes/01_not_utf8.txt) | 4 行目に UTF-8 でないバイト | 拒否(4 行目) |
| [02_nul.txt](08_bytes/02_nul.txt) | 3・5・6 行目に NUL | 判断。受理なら 2 ターン |
| [03_bom.txt](08_bytes/03_bom.txt) | 先頭に BOM | 判断。受理なら 1 ターン |

[目次に戻る](#toc)

<a id="whole-file"></a>
## 09_whole_file

| ファイル | 期待 |
|---|---|
| [01_empty.txt](09_whole_file/01_empty.txt) | 拒否 |
| [02_comments_only.txt](09_whole_file/02_comments_only.txt) | 拒否 |
| [03_no_final_newline.txt](09_whole_file/03_no_final_newline.txt) | 判断。受理なら 1 ターン |

[目次に戻る](#toc)

<a id="manual"></a>
## 手で試すこと

| 試すこと | 期待 |
|---|---|
| 引数なし、存在しないパス、ディレクトリを渡す | 拒否 |
| 読む権限のないファイル(`chmod 000` したもの)を渡す | 拒否 |
| 出力を `\| cat -A` に通し、動きの行に色の制御文字(`^[[`)が混ざるかを見る | 判断 |

[目次に戻る](#toc)

<a id="ask"></a>
## 聞くこと
- 整数として何を認めたか。`int()` に入れる前に、形を確かめたか(02_numbers)。nb_drones も同じ読み方か。
- 接続の行より後のゾーンを拒むか(03_structure/01_order.txt の 11 行目)。
- 空白、大文字、行の途中の `#` をどう扱い、なぜそうしたか(04_spelling)。
- 知らないキー、重複したキー、置き場所の違うキーを、拒否するか無視するか(05_metadata/01・02)。無視するなら、書き間違いに気づけないことをどう考えたか。
- 自分自身への接続を許すか(05_metadata/02_links.txt の 10 行目)。
- 色の値として何を受け付け、受け付けた値を何色で表示するか(01_accept_all.txt の 6・7 行目、05_metadata/03_colors.txt)。
- ゾーン名に使える文字をどう決めたか。大文字と小文字だけが違う名前を、別のゾーンとみなすか(06_names)。
- start や end のゾーンの種類をどう扱うか(07_start_end)。
- roof へ渡る途中の機を、どの名前で出すか(01_accept_all.txt の 16 行目)。
- 文字コードをどう決めたか。BOM、UTF-8 でないバイト、NUL をどう扱うか(08_bytes)。
- 最後に改行がないファイルを受理するか(09_whole_file/03_no_final_newline.txt)。
- 色の制御文字を出力に混ぜたなら、なぜそうしたか(手で試すこと)。

[目次に戻る](#toc)
