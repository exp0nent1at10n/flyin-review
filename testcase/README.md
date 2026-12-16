# testcase

<a id="toc"></a>
## 目次
- [使い方と共通の約束](#rules)
- [01_zone_occupancy.txt](#zone)
- [02_movement_cost.txt](#cost)
- [03_link_capacity.txt](#link)
- [04_conflict_resolution.txt](#conflict)
- [05_edge_cases.txt](#edge)

<a id="rules"></a>
## 使い方と共通の約束
- 相手の実装に地図のパスを渡して実行する。
- 02 と 05 は、コメントの次の行を書き換えても試す。どちらも日本語のコメントを含む(UTF-8)。これで読めない実装なら、コメントの行を消して試す。
- どの地図も、規則を破るとターン数が最小より少なくなるように作った。最小より少なければ、どこかの規則を破っている。最小より多いだけなら規則違反とは限らないので、出力を目で確かめる。
- 02 と 05 では、blocked のゾーンにも接続をつないだ。これを拒む実装なら、理由を聞く。

[目次に戻る](#toc)

<a id="zone"></a>
## [01_zone_occupancy.txt](01_zone_occupancy.txt)

| 期待 | 規則を破ると |
|---|---|
| 最小 3 ターン | single か double の容量を無視すると 2 ターン |

- 4 ターンなら、double の `max_drones=2` を読めていない。

[目次に戻る](#toc)

<a id="cost"></a>
## [02_movement_cost.txt](02_movement_cost.txt)

| コメントの次の行 | 期待 |
|---|---|
| `nb_drones: 1`(そのまま) | 最小 3 ターンで、prio1、prio2 を通る |
| `nb_drones: 3` に書き換える | 最小 3 ターンで、3 本の道を 1 機ずつ使う |

- 1 機のときに 2 ターンなら、slow か wall の扱いを誤っている。
- 1 機のときに prio1、prio2 以外を通って 3 ターンなら、priority をどう扱ったかを聞く。prio1、prio2 は、定義の順や名前の順で偶然選ばれないように、後ろに置いた。

[目次に戻る](#toc)

<a id="link"></a>
## [03_link_capacity.txt](03_link_capacity.txt)

| 期待 | 規則を破ると |
|---|---|
| 最小 4 ターン | start-a か start-b の容量を無視すると 2 ターン、渡っている途中の start-slow を数えないと 3 ターン |

- 5 ターンなら、start-b の `max_link_capacity=2` を読めていない。

[目次に戻る](#toc)

<a id="conflict"></a>
## [04_conflict_resolution.txt](04_conflict_resolution.txt)

| 期待 | 規則を破ると |
|---|---|
| 最小 6 ターン | 2 機が同じターンに slow に着くと 5 ターン |

- 接続の上で待つ違反はターン数に表れないので、出力を見る。

[目次に戻る](#toc)

<a id="edge"></a>
## [05_edge_cases.txt](05_edge_cases.txt)

| 書き換え | 期待 |
|---|---|
| そのまま | 最小 2 ターンを、数秒で出す |
| `nb_drones: 20` を `nb_drones: 1` に | 2 ターン |
| hall のメタデータに `zone=blocked` を足す | 「道がない」とはっきり報告する。動きを出さず、落ちず、止まらなくならない |
| 最後の行の先頭に `#` を付ける | 同上 |

- 時間がかかるなら、容量の 1 単位ごとに何かを作っていないかを聞く。

[目次に戻る](#toc)
