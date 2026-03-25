# 第2章: 配列と連結リスト

## この章で学ぶこと

データ構造の最も基本的な2つの形態である**配列**（array）と**連結リスト**（linked list）について学ぶ。これらはほぼすべてのデータ構造の基盤であり、データがメモリ上にどのように配置されるかを理解することは、各操作の計算量やパフォーマンス特性を正しく把握するための出発点となる。

---

## 2.1 メモリとアドレス

配列と連結リストの違いを理解するには、まずコンピュータのメモリの仕組みを知る必要がある。

コンピュータのメインメモリ（RAM）は、**バイト単位でアドレスが付けられた巨大な一次元の記憶領域**と捉えることができる。各バイトには0から始まる一意のアドレス（番地）が割り当てられており、プログラムはこのアドレスを指定してデータの読み書きを行う。

```mermaid
block-beta
    columns 8
    a0["アドレス 0"] a1["アドレス 1"] a2["アドレス 2"] a3["アドレス 3"] a4["アドレス 4"] a5["アドレス 5"] a6["アドレス 6"] a7["アドレス 7"]
    b0["アドレス 8"] b1["アドレス 9"] b2["アドレス 10"] b3["アドレス 11"] b4["アドレス 12"] b5["アドレス 13"] b6["アドレス 14"] b7["アドレス 15"]

    style a0 fill:#40916c,color:#fff
    style a1 fill:#40916c,color:#fff
    style a2 fill:#40916c,color:#fff
    style a3 fill:#40916c,color:#fff
    style a4 fill:#40916c,color:#fff
    style a5 fill:#40916c,color:#fff
    style a6 fill:#40916c,color:#fff
    style a7 fill:#40916c,color:#fff
    style b0 fill:#40916c,color:#fff
    style b1 fill:#40916c,color:#fff
    style b2 fill:#40916c,color:#fff
    style b3 fill:#40916c,color:#fff
    style b4 fill:#40916c,color:#fff
    style b5 fill:#40916c,color:#fff
    style b6 fill:#40916c,color:#fff
    style b7 fill:#40916c,color:#fff
```

RAMモデル（第1章で触れた）では、任意のアドレスへの読み書きが一定時間 O(1) で行えると仮定する。この性質が「Random Access Memory（ランダムアクセスメモリ）」という名前の由来である。テープのように先頭から順に辿る必要はなく、どのアドレスにも直接アクセスできる。

データをメモリに格納する際、「連続した領域にまとめて置く」のか「離散的な領域に分散して置き、ポインタで繋ぐ」のかという設計判断が、配列と連結リストの根本的な違いを生む。

---

## 2.2 配列

### 2.2.1 配列とは

**配列**（array）は、同じ型の要素を**連続したメモリ領域**に格納するデータ構造である。

たとえば、整数（1要素あたり4バイト）を5個格納する配列が、アドレス100から始まるとする。

```mermaid
block-beta
    columns 5
    a["[0]\n値: 10\nアドレス: 100"]
    b["[1]\n値: 20\nアドレス: 104"]
    c["[2]\n値: 30\nアドレス: 108"]
    d["[3]\n値: 40\nアドレス: 112"]
    e["[4]\n値: 50\nアドレス: 116"]

    style a fill:#2d6a4f,color:#fff
    style b fill:#40916c,color:#fff
    style c fill:#52b788,color:#fff
    style d fill:#40916c,color:#fff
    style e fill:#2d6a4f,color:#fff
```

各要素のアドレスは以下の式で計算できる：

> **要素のアドレス = 配列の先頭アドレス + インデックス × 要素サイズ**

たとえばインデックス3の要素のアドレスは、100 + 3 × 4 = 112 となる。この計算は定数時間で行えるため、**インデックスを指定した要素へのアクセスは O(1)** である。これを**ランダムアクセス**（random access）と呼ぶ。

この O(1) のランダムアクセスこそが、配列の最大の強みである。

### 2.2.2 静的配列

**静的配列**（static array）は、生成時にサイズが固定され、以降そのサイズを変更できない配列である。C言語の `int a[10];` やスタック上に確保される固定長配列がこれに該当する。

静的配列の特徴：

- サイズが固定なので、メモリの確保と解放が単純で高速
- 要素数がコンパイル時（または確保時）に決まっている必要がある
- 確保したサイズを超える要素を格納できない

### 2.2.3 動的配列

**動的配列**（dynamic array）は、要素数に応じて内部のメモリ領域を自動的に拡張する配列である。多くのプログラミング言語で標準的に提供されている（C++ の `std::vector`、Java の `ArrayList`、Python の `list`、JavaScript の `Array` など）。

動的配列の基本的な仕組みは以下の通りである：

1. 内部に固定サイズの配列（バッキング配列）を持つ
2. 要素を追加し、要素数がバッキング配列の容量を超えたとき、**より大きな新しい配列を確保**する
3. 既存のすべての要素を新しい配列にコピーする
4. 古い配列を解放する

```mermaid
flowchart TD
    A["要素を末尾に追加"] --> B{"容量に空きがあるか?"}
    B -- はい --> C["末尾に要素を書き込む\nO(1)"]
    B -- いいえ --> D["新しい配列を確保\n(容量を2倍にする)"]
    D --> E["全要素を新配列にコピー\nO(n)"]
    E --> F["古い配列を解放"]
    F --> C
```

新しい配列の容量を元の何倍にするかは**成長係数**（growth factor）と呼ばれる。典型的には2倍が用いられるが、1.5倍を採用する実装もある（C++ の `std::vector` は実装依存で、MSVC は1.5倍、GCC/Clang は2倍が一般的）。

第1章で述べた通り、容量を2倍にする戦略では、n 回の末尾追加の合計コストは O(n) であり、**1回あたりの償却計算量は O(1)** となる。成長係数が1.5倍の場合でも、等比級数の和により同じく償却 O(1) が保証される。

一方、容量を固定量（たとえば毎回10個ずつ）増やす戦略では、n 回の追加で約 n/10 回のコピーが発生し、コピーされる要素数の合計は 10 + 20 + 30 + ... ≈ O(n²) となるため、1回あたりの償却計算量は O(n) に悪化する。倍率で拡張することが重要である。

### 2.2.4 配列の各操作と計算量

| 操作 | 静的配列 | 動的配列 | 説明 |
|------|---------|---------|------|
| インデックスによる読取 | O(1) | O(1) | アドレス計算による直接アクセス |
| インデックスによる書込 | O(1) | O(1) | アドレス計算による直接アクセス |
| 末尾への追加 | -- | O(1) 償却 | 容量超過時は O(n) だが償却で O(1) |
| 先頭への挿入 | -- | O(n) | 全要素を1つ後ろにシフトする必要がある |
| 中間への挿入（位置 i） | -- | O(n) | i 以降の要素をシフトする必要がある |
| 末尾の削除 | -- | O(1) | 要素数を1減らすだけ |
| 先頭の削除 | -- | O(n) | 全要素を1つ前にシフトする必要がある |
| 中間の削除（位置 i） | -- | O(n) | i 以降の要素をシフトする必要がある |
| 値による探索（未ソート） | O(n) | O(n) | 先頭から順に比較（線形探索） |
| 値による探索（ソート済） | O(log n) | O(log n) | 二分探索が使える |

静的配列は要素の追加・削除をサポートしない（サイズが固定のため）。表中の「--」はその操作が定義されないことを示す。

挿入と削除で要素のシフトが必要になる理由を図で示す。たとえば、配列 [10, 20, 30, 40, 50] のインデックス2に値 25 を挿入する場合：

```mermaid
flowchart TD
    subgraph before["挿入前"]
        direction LR
        b0["[0] 10"] ~~~ b1["[1] 20"] ~~~ b2["[2] 30"] ~~~ b3["[3] 40"] ~~~ b4["[4] 50"]
    end

    subgraph shift["シフト: インデックス2以降を1つ後ろへ"]
        direction LR
        s0["[0] 10"] ~~~ s1["[1] 20"] ~~~ s2["[2] __"] ~~~ s3["[3] 30"] ~~~ s4["[4] 40"] ~~~ s5["[5] 50"]
    end

    subgraph after["挿入後"]
        direction LR
        a0["[0] 10"] ~~~ a1["[1] 20"] ~~~ a2["[2] 25"] ~~~ a3["[3] 30"] ~~~ a4["[4] 40"] ~~~ a5["[5] 50"]
    end

    before --> shift --> after
```

連続したメモリ領域に要素を詰めて配置するという配列の性質上、途中に要素を挿入するには後続の要素をすべてずらす必要がある。最悪の場合（先頭への挿入）は n 個すべてをずらすため O(n) となる。削除も同様である。

### 2.2.5 動的配列の末尾追加の擬似コード

動的配列の主要な操作である末尾への追加を擬似コードで示す。

```
structure DynamicArray:
    data       // バッキング配列（静的配列）
    size       // 現在の要素数
    capacity   // バッキング配列の容量

function createDynamicArray():
    arr = new DynamicArray
    arr.capacity = 1
    arr.size = 0
    arr.data = new StaticArray[arr.capacity]
    return arr

function append(arr, value):
    // 容量が足りなければ拡張する
    if arr.size == arr.capacity:
        resize(arr, arr.capacity * 2)

    // 末尾に要素を書き込む
    arr.data[arr.size] = value
    arr.size = arr.size + 1

function resize(arr, newCapacity):
    // 新しい配列を確保
    newData = new StaticArray[newCapacity]

    // 全要素をコピー
    for i = 0 to arr.size - 1:
        newData[i] = arr.data[i]

    arr.data = newData
    arr.capacity = newCapacity

function get(arr, index):
    if index < 0 or index >= arr.size:
        error "Index out of bounds"
    return arr.data[index]
```

---

## 2.3 連結リスト

### 2.3.1 連結リストとは

**連結リスト**（linked list）は、各要素（**ノード**）がデータと次のノードへの**ポインタ**（参照）を持ち、ポインタによって要素を数珠つなぎにしたデータ構造である。

配列と異なり、各ノードはメモリ上のどこにあってもよい。連続した領域を確保する必要がなく、ポインタによって論理的な順序を表現する。

```mermaid
flowchart LR
    HEAD["head"] --> A
    A["データ: 10\nアドレス: 200"] -- next --> B["データ: 20\nアドレス: 512"]
    B -- next --> C["データ: 30\nアドレス: 104"]
    C -- next --> D["データ: 40\nアドレス: 800"]
    D -- next --> NULL["null"]

    style HEAD fill:#e76f51,color:#fff
    style A fill:#2d6a4f,color:#fff
    style B fill:#2d6a4f,color:#fff
    style C fill:#2d6a4f,color:#fff
    style D fill:#2d6a4f,color:#fff
    style NULL fill:#6c757d,color:#fff
```

上の図で示すように、アドレス 200, 512, 104, 800 とメモリ上ではバラバラの位置に配置されているが、ポインタによって 10 → 20 → 30 → 40 という論理的な順序が維持されている。

各ノードは最低限、以下の2つのフィールドを持つ：

```
structure Node:
    data    // 格納するデータ
    next    // 次のノードへのポインタ（末尾の場合は null）
```

連結リスト全体は、先頭ノードへのポインタ（**head**）で管理される。

### 2.3.2 単方向連結リスト

**単方向連結リスト**（singly linked list）は、各ノードが次のノードへのポインタのみを持つ、最も基本的な連結リストである。

```mermaid
flowchart LR
    HEAD["head"] --> A["10"]
    A -- next --> B["20"]
    B -- next --> C["30"]
    C -- next --> NULL["null"]

    style HEAD fill:#e76f51,color:#fff
    style A fill:#2d6a4f,color:#fff
    style B fill:#40916c,color:#fff
    style C fill:#2d6a4f,color:#fff
    style NULL fill:#6c757d,color:#fff
```

#### 先頭への挿入

連結リストの最大の強みは、**ポインタの付け替えだけで挿入・削除が行える**点にある。先頭への挿入は O(1) で行える。

```
function insertAtHead(list, value):
    newNode = new Node
    newNode.data = value
    newNode.next = list.head    // 新ノードの next を現在の先頭に向ける
    list.head = newNode         // head を新ノードに更新
```

```mermaid
flowchart LR
    subgraph 挿入前
        direction LR
        H1["head"] --> A1["10"]
        A1 -- next --> B1["20"]
        B1 -- next --> C1["30"]
        C1 -- next --> N1["null"]
    end

    subgraph 挿入後
        direction LR
        H2["head"] --> NEW["5"]
        NEW -- next --> A2["10"]
        A2 -- next --> B2["20"]
        B2 -- next --> C2["30"]
        C2 -- next --> N2["null"]
    end

    挿入前 ~~~ 挿入後

    style H1 fill:#e76f51,color:#fff
    style H2 fill:#e76f51,color:#fff
    style NEW fill:#f4a261,color:#fff
    style A1 fill:#2d6a4f,color:#fff
    style B1 fill:#2d6a4f,color:#fff
    style C1 fill:#2d6a4f,color:#fff
    style A2 fill:#2d6a4f,color:#fff
    style B2 fill:#2d6a4f,color:#fff
    style C2 fill:#2d6a4f,color:#fff
    style N1 fill:#6c757d,color:#fff
    style N2 fill:#6c757d,color:#fff
```

配列の先頭への挿入が O(n)（全要素のシフトが必要）であるのに対し、連結リストでは O(1) で済む。既存のノードは一切移動する必要がない。

#### 先頭の削除

```
function deleteAtHead(list):
    if list.head == null:
        error "List is empty"
    list.head = list.head.next  // head を2番目のノードに更新
```

先頭の削除も O(1) である。ポインタを1つ付け替えるだけでよい。

#### 探索

特定の値を持つノードを見つけるには、先頭から順にポインタを辿る必要がある。

```
function search(list, target):
    current = list.head
    while current != null:
        if current.data == target:
            return current
        current = current.next
    return NOT_FOUND
```

最悪の場合、全ノードを辿るため **O(n)** である。配列と異なり、連結リストはインデックスによるランダムアクセスができない。i 番目の要素にアクセスするには、先頭から i 回ポインタを辿る必要があり、O(n) かかる。

#### 中間への挿入・削除

あるノードの「直後」に新しいノードを挿入する操作は O(1) で行える。ただし、挿入位置のノードへの参照を既に持っている場合に限る。

```
function insertAfter(node, value):
    // node の直後に新しいノードを挿入する
    newNode = new Node
    newNode.data = value
    newNode.next = node.next    // 新ノードの next を、元の次のノードに向ける
    node.next = newNode         // 元のノードの next を新ノードに向ける
```

```mermaid
flowchart LR
    subgraph 挿入前
        direction LR
        A3["10"] -- next --> B3["20"] -- next --> C3["30"]
    end

    subgraph 挿入後
        direction LR
        A4["10"] -- next --> NEW2["25"]
        NEW2 -- next --> B4["20"] -- next --> C4["30"]
    end

    挿入前 ~~~ 挿入後

    style NEW2 fill:#f4a261,color:#fff
    style A3 fill:#2d6a4f,color:#fff
    style B3 fill:#2d6a4f,color:#fff
    style C3 fill:#2d6a4f,color:#fff
    style A4 fill:#2d6a4f,color:#fff
    style B4 fill:#2d6a4f,color:#fff
    style C4 fill:#2d6a4f,color:#fff
```

同様に、あるノードの「直後」のノードを削除する操作も O(1) である。

```
function deleteAfter(node):
    // node の直後のノードを削除する
    if node.next == null:
        error "No node to delete"
    node.next = node.next.next  // next を1つ飛ばす
```

ただし重要な注意点として、「特定の値を持つノードを削除する」場合は、まずそのノードを探索する必要があるため、全体としては O(n) となる。ポインタの付け替え自体は O(1) だが、挿入・削除する位置を見つけるコストが支配的になる場合が多い。

### 2.3.3 双方向連結リスト

**双方向連結リスト**（doubly linked list）は、各ノードが次のノードへのポインタ（next）だけでなく、前のノードへのポインタ（prev）も持つ。

```
structure DoublyNode:
    data    // 格納するデータ
    prev    // 前のノードへのポインタ
    next    // 次のノードへのポインタ
```

```mermaid
flowchart LR
    HEAD["head"] --> A
    A["10"] -- next --> B["20"]
    B -- next --> C["30"]
    C -- next --> TAIL_N["null"]
    TAIL["tail"] --> C
    C -- prev --> B
    B -- prev --> A
    A -- prev --> HEAD_N["null"]

    style HEAD fill:#e76f51,color:#fff
    style TAIL fill:#e76f51,color:#fff
    style A fill:#2d6a4f,color:#fff
    style B fill:#40916c,color:#fff
    style C fill:#2d6a4f,color:#fff
    style HEAD_N fill:#6c757d,color:#fff
    style TAIL_N fill:#6c757d,color:#fff
```

双方向連結リストは通常、先頭（head）と末尾（tail）の両方のポインタを保持する。

単方向連結リストに比べた利点：

- **逆方向の走査が可能**: 末尾から先頭に向かって辿れる
- **任意のノードの削除が O(1)**: 単方向リストでは、あるノードを削除するにはその前のノードを知る必要があるため、前のノードを探す走査が必要だった。双方向リストでは prev ポインタにより前のノードに直接アクセスできる
- **末尾への追加・削除が O(1)**: tail ポインタを保持していれば、末尾の操作も定数時間で行える

```
function deleteNode(list, node):
    // 双方向連結リストから任意のノードを削除する（ノードへの参照を持っている前提）
    if node.prev != null:
        node.prev.next = node.next
    else:
        list.head = node.next       // 先頭ノードの削除

    if node.next != null:
        node.next.prev = node.prev
    else:
        list.tail = node.prev       // 末尾ノードの削除
```

欠点は、各ノードがポインタを2つ持つため、**メモリ使用量が増える**ことである。ノード1つあたり、データに加えてポインタ2つ分のメモリが必要になる。

### 2.3.4 循環連結リスト

**循環連結リスト**（circular linked list）は、末尾のノードの next が null ではなく先頭のノードを指す構造である。

```mermaid
flowchart LR
    HEAD["head"] --> A["10"]
    A -- next --> B["20"]
    B -- next --> C["30"]
    C -- next --> A

    style HEAD fill:#e76f51,color:#fff
    style A fill:#2d6a4f,color:#fff
    style B fill:#40916c,color:#fff
    style C fill:#2d6a4f,color:#fff
```

循環連結リストは単方向でも双方向でも構成できる。双方向の循環連結リストでは、先頭の prev が末尾を指し、末尾の next が先頭を指す。

循環連結リストの特徴：

- 「末尾」という概念がなく、どのノードからでもリスト全体を走査できる
- ラウンドロビンスケジューリング（OSのプロセス管理など）のように、要素を循環的に処理する用途に適している
- 走査の際に終了条件を誤ると無限ループに陥るため、実装には注意が必要（開始ノードに戻ったら終了とする）

### 2.3.5 番兵ノード（Sentinel Node）

連結リストの実装では、先頭や末尾の操作で null チェックが頻繁に必要になり、コードが複雑化しやすい。この問題を解消するテクニックとして、**番兵ノード**（sentinel node / dummy node）がある。

番兵ノードはデータを持たない特殊なノードで、リストの先頭や末尾に常に存在させる。これにより、リストが空の場合でも head や tail が null にならず、挿入・削除のコードから null チェックの分岐を除去できる。

```
// 番兵ノードを使った双方向連結リストの初期化
function createDoublyLinkedList():
    list = new DoublyLinkedList
    list.sentinel_head = new DoublyNode   // 先頭番兵
    list.sentinel_tail = new DoublyNode   // 末尾番兵
    list.sentinel_head.next = list.sentinel_tail
    list.sentinel_tail.prev = list.sentinel_head
    return list

// 番兵ノードを使うと、挿入は常に同じコードで書ける
function insertAfter(node, value):
    newNode = new DoublyNode
    newNode.data = value
    newNode.prev = node
    newNode.next = node.next
    node.next.prev = newNode
    node.next = newNode
    // null チェックが一切不要
```

番兵ノードは Linux カーネルの連結リスト実装などでも広く用いられている手法である。

---

## 2.4 各操作の計算量比較

配列（動的配列）と連結リスト（双方向連結リスト、ノードへの参照を保持している前提）の計算量を比較する。

| 操作 | 動的配列 | 双方向連結リスト | 備考 |
|------|---------|----------------|------|
| インデックスによる読取 | **O(1)** | O(n) | 配列はアドレス計算、連結リストは先頭から走査 |
| 先頭への挿入 | O(n) | **O(1)** | 配列は全要素シフト、連結リストはポインタ付替 |
| 末尾への追加 | **O(1) 償却** | **O(1)** | 配列は償却定数、連結リストは tail があれば定数 |
| 中間への挿入（位置指定済み） | O(n) | **O(1)** | 配列は要素シフト、連結リストはポインタ付替 |
| 先頭の削除 | O(n) | **O(1)** | 配列は全要素シフト、連結リストはポインタ付替 |
| 末尾の削除 | **O(1)** | **O(1)** | 双方向なら tail.prev で前のノードにアクセス可 |
| 中間の削除（ノード指定済み） | O(n) | **O(1)** | 配列は要素シフト、連結リストはポインタ付替 |
| 値による探索 | O(n) | O(n) | どちらも線形探索（配列がソート済なら O(log n)） |

**重要な注意**: 連結リストの挿入・削除が O(1) と言えるのは、「操作対象のノードへの参照を既に持っている」場合に限る。特定の値を持つノードを見つけてから削除する場合は、探索に O(n) かかるため、全体としては O(n) である。

---

## 2.5 配列と連結リストの使い分け

計算量だけを見ると「挿入・削除は連結リスト、ランダムアクセスは配列」という単純な結論になりそうだが、実際にはもう少し複雑な考慮が必要である。

### 配列が適しているケース

- **インデックスによるランダムアクセスが頻繁**: 配列は O(1)、連結リストは O(n)
- **末尾への追加が主な操作**: 動的配列の末尾追加は償却 O(1) であり、連結リストと遜色ない
- **データのサイズが事前に分かっている、または大きく変動しない**: 静的配列が使えれば最も効率的
- **二分探索を行いたい**: ソート済み配列に対して O(log n) の探索が可能。連結リストではランダムアクセスができないため二分探索を効率的に行えない
- **メモリ効率を重視する**: 配列はデータのみを格納するが、連結リストは各ノードにポインタのオーバーヘッドがある

### 連結リストが適しているケース

- **先頭や中間への挿入・削除が頻繁**: ポインタの付け替えだけで O(1)（位置が分かっている場合）
- **要素数が大きく変動し、メモリの再確保を避けたい**: 連結リストは要素ごとに独立してメモリを確保するため、大きな連続領域を必要としない
- **イテレータの安定性が必要**: 配列では挿入・削除により要素がシフトされ、既存のインデックスやポインタが無効になることがある。連結リストでは、削除されたノード以外の参照は有効なままである

### キャッシュ効率という現実的な観点

理論上の計算量には現れないが、実用上極めて重要な要素として**キャッシュ効率**がある。

現代のCPUは、メインメモリへのアクセスを高速化するために**キャッシュ**（cache）と呼ばれる小容量・高速のメモリを内蔵している。メモリから1バイトを読むとき、CPUは周辺のデータもまとめてキャッシュに読み込む（**キャッシュライン**、典型的には64バイト）。このため、メモリ上で近接するデータへの連続アクセスは非常に高速になる。これを**空間的局所性**（spatial locality）と呼ぶ。

配列は要素が連続したメモリ領域に格納されるため、空間的局所性が高い。配列の要素を順に走査するとき、最初の要素を読んだ時点で周辺の要素もキャッシュに載るため、以降のアクセスはキャッシュヒットとなり高速に処理される。

一方、連結リストの各ノードはメモリ上に散在しているため、ノードを辿るたびにキャッシュミスが発生しやすい。理論上は同じ O(n) の走査でも、配列の方が実測で数倍から数十倍高速になることがある。

```mermaid
flowchart TD
    subgraph array["配列: 連続したメモリ配置"]
        direction LR
        M1["10"] ~~~ M2["20"] ~~~ M3["30"] ~~~ M4["40"]
    end
    subgraph cache1["キャッシュライン1つで複数要素を取得"]
        direction LR
        C1["10 | 20 | 30 | 40"]
    end
    array --> cache1

    subgraph linkedlist["連結リスト: 散在したメモリ配置"]
        direction LR
        N1["10\nアドレス:200"] ~~~ N2["20\nアドレス:512"] ~~~ N3["30\nアドレス:104"] ~~~ N4["40\nアドレス:800"]
    end
    subgraph cache2["ノードごとにキャッシュミスの可能性"]
        direction LR
        C2["ミス → ミス → ミス → ミス"]
    end
    linkedlist --> cache2

    style cache1 fill:#2d6a4f,color:#fff
    style cache2 fill:#d62828,color:#fff
```

このため、現代のプログラミングでは、理論上の計算量で連結リストが有利に見える場面でも、キャッシュ効率の観点から配列（動的配列）が好まれることが多い。Bjarne Stroustrup（C++の設計者）も、「ほとんどの場合、std::vector（動的配列）を使うべきであり、std::list（連結リスト）が必要になることは稀である」と述べている。

### メモリオーバーヘッド

連結リストの各ノードは、データに加えてポインタを格納する領域が必要になる。

- 単方向連結リスト: ノードあたりポインタ1つ分（64ビット環境で8バイト）
- 双方向連結リスト: ノードあたりポインタ2つ分（64ビット環境で16バイト）

たとえば、4バイトの整数を格納する場合、双方向連結リストではノードあたり4 + 16 = 20バイトが最低限必要になる（実際にはメモリアラインメントにより、さらに大きくなることがある）。同じデータを配列で格納すれば、要素あたり4バイトで済む。格納するデータが小さいほど、ポインタのオーバーヘッドの割合が大きくなる。

さらに、各ノードを個別にヒープから確保するため、メモリアロケータのオーバーヘッド（管理情報のための追加メモリ）も加わる。

---

## 2.6 実世界での応用例

### 動的配列の応用

動的配列は最も汎用的なデータ構造であり、あらゆる場面で使われている。

- **スタック（LIFO）の実装**: 末尾への追加と末尾からの削除がどちらも O(1) であるため、動的配列はスタックの効率的な実装基盤となる（第3章で詳しく扱う）
- **バッファ**: ネットワークから受信したデータの一時格納、ファイルI/Oのバッファリングなど
- **行列やテンソルの表現**: 数値計算・機械学習で用いられる多次元配列は、内部的には一次元配列として連続したメモリに格納される

### 連結リストの応用

- **OSのプロセス管理**: 実行可能なプロセスのキューを連結リストで管理する。プロセスの追加・削除が頻繁に発生し、ランダムアクセスは不要
- **LRUキャッシュ**: 双方向連結リストとハッシュマップを組み合わせて、最も最近使われていないエントリの削除を O(1) で行う（第4章のハッシュテーブルで関連する話題を扱う）
- **Undo/Redo機能**: テキストエディタの操作履歴を双方向連結リストで管理し、前後の操作への移動を O(1) で行う
- **多項式の表現**: 各項を係数と次数のペアとしてノードに格納する。項の追加・削除が容易

---

## まとめ

- **配列**は要素を連続したメモリ領域に格納し、**インデックスによる O(1) のランダムアクセス**が最大の強みである
- **静的配列**はサイズ固定、**動的配列**は容量を自動拡張する。動的配列の末尾追加は**償却 O(1)** であり、成長係数を倍率にすることが性能の鍵である
- **連結リスト**はポインタで要素を繋ぎ、**挿入・削除が O(1)**（位置が分かっている場合）で行える。ただしランダムアクセスはできず O(n) かかる
- **単方向連結リスト**は next のみ、**双方向連結リスト**は next と prev を持ち任意ノードの削除が O(1)、**循環連結リスト**は末尾が先頭を指す
- 理論上の計算量だけでなく、**キャッシュ効率**やメモリオーバーヘッドを考慮すると、多くの場面で動的配列が実測性能に優れる
- データ構造の選択は、「どの操作が頻繁に行われるか」「データの特性は何か」を分析した上で判断すべきである
