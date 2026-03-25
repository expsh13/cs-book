# 第3章: スタックとキュー

## この章で学ぶこと

データ構造の中でも最も基本的かつ頻繁に使われる**スタック**（stack）と**キュー**（queue）について学ぶ。どちらも要素の集合を保持し、特定の順序で要素を追加・取り出しするデータ構造である。スタックは「後入れ先出し」（LIFO: Last In, First Out）、キューは「先入れ先出し」（FIFO: First In, First Out）という対照的な規則に従う。本章では、それぞれの概念・操作・実装方法・計算量を理解し、応用例を通じて実践的な使い方を身につけることを目指す。

---

## 3.1 スタック

### 概念

スタックは、要素の追加と取り出しが**同じ一方の端**からのみ行われるデータ構造である。この端を**トップ**（top）と呼ぶ。

日常的な例として、積み重ねた皿を考えるとわかりやすい。皿を追加するときは一番上に置き、取り出すときも一番上から取る。途中の皿を直接取り出すことはできない。これが LIFO（Last In, First Out）の原則である。最後に追加された要素が最初に取り出される。

```mermaid
graph TB
    subgraph "スタックの概念"
        direction TB
        TOP["トップ → 要素C（最後に追加）"]
        MID["要素B"]
        BOT["要素A（最初に追加）"]
        TOP --- MID --- BOT
    end
```

### 基本操作

スタックは以下の3つの基本操作を提供する。

| 操作 | 説明 |
|------|------|
| **push(x)** | 要素 x をトップに追加する |
| **pop()** | トップの要素を取り出して返す（要素は削除される） |
| **peek()** | トップの要素を返す（要素は削除しない） |

補助的な操作として、スタックが空かどうかを調べる **isEmpty()** や、要素数を返す **size()** も一般的に提供される。

空のスタックに対して pop や peek を行うことはエラーである。実装によって例外を投げる、特別な値を返す、未定義動作とするなどの対処が異なるが、呼び出し側が事前に isEmpty() で確認するのが基本的な使い方である。

### 操作の流れ

以下に、スタックに対する一連の操作とその結果を示す。

```mermaid
graph LR
    subgraph "①初期状態"
        E1["空"]
    end
    subgraph "②push A"
        A2["A"]
    end
    subgraph "③push B"
        B3["B ← トップ"]
        A3["A"]
        B3 --- A3
    end
    subgraph "④push C"
        C4["C ← トップ"]
        B4["B"]
        A4["A"]
        C4 --- B4 --- A4
    end
    subgraph "⑤pop → C"
        B5["B ← トップ"]
        A5["A"]
        B5 --- A5
    end

    E1 --> A2 --> B3 --> C4 --> B5
```

| 操作 | 返り値 | スタックの状態（左がトップ） |
|------|--------|--------------------------|
| push(A) | -- | [A] |
| push(B) | -- | [B, A] |
| push(C) | -- | [C, B, A] |
| peek() | C | [C, B, A] |
| pop() | C | [B, A] |
| pop() | B | [A] |
| pop() | A | [] |
| isEmpty() | true | [] |

---

## 3.2 スタックの実装

スタックは配列ベースと連結リストベースの2通りで実装できる。どちらも基本操作を O(1) で提供できるが、特性が異なる。

### 配列ベースの実装

配列とトップの位置を示すインデックスを使って実装する。

```
structure ArrayStack:
    array = new Array[INITIAL_CAPACITY]  // 固定サイズまたは動的配列
    top = -1                              // スタックが空の状態

function push(stack, x):
    if top == length(stack.array) - 1:
        // 容量が足りない場合は配列を拡張（動的配列の場合）
        resize(stack.array, length(stack.array) * 2)
    stack.top = stack.top + 1
    stack.array[stack.top] = x

function pop(stack):
    if isEmpty(stack):
        error "Stack is empty"
    x = stack.array[stack.top]
    stack.top = stack.top - 1
    return x

function peek(stack):
    if isEmpty(stack):
        error "Stack is empty"
    return stack.array[stack.top]

function isEmpty(stack):
    return stack.top == -1

function size(stack):
    return stack.top + 1
```

**計算量**:

| 操作 | 時間計算量 | 備考 |
|------|-----------|------|
| push | O(1) 償却 | 動的配列の場合、リサイズ時に O(n) かかるが、償却では O(1)（第1章 1.7節参照） |
| pop | O(1) | |
| peek | O(1) | |
| isEmpty | O(1) | |

空間計算量は O(n) である（n は格納されている要素数）。ただし、動的配列では実際に確保されるメモリが要素数より大きくなることがある。たとえば容量を2倍に拡張する戦略では、最悪で要素数の約2倍のメモリを使用する。

**配列ベースの利点**:
- メモリの局所性が高い（要素が連続したメモリ領域に配置される）ため、キャッシュ効率がよい
- ポインタを格納する追加メモリが不要

**配列ベースの欠点**:
- 固定サイズの配列を使う場合、容量の上限を事前に決める必要がある
- 動的配列を使う場合、リサイズ時に一時的に大きなメモリが必要になる

### 連結リストベースの実装

単方向連結リストの先頭をスタックのトップとして使う。

```
structure Node:
    value
    next

structure LinkedListStack:
    topNode = null  // スタックが空の状態
    count = 0

function push(stack, x):
    newNode = new Node
    newNode.value = x
    newNode.next = stack.topNode  // 現在のトップを新しいノードの次に繋ぐ
    stack.topNode = newNode       // 新しいノードをトップにする
    stack.count = stack.count + 1

function pop(stack):
    if isEmpty(stack):
        error "Stack is empty"
    x = stack.topNode.value
    stack.topNode = stack.topNode.next  // トップを次のノードに移す
    stack.count = stack.count - 1
    return x

function peek(stack):
    if isEmpty(stack):
        error "Stack is empty"
    return stack.topNode.value

function isEmpty(stack):
    return stack.topNode == null

function size(stack):
    return stack.count
```

```mermaid
graph LR
    TOP["topNode"] --> C["C | next"] --> B["B | next"] --> A["A | next"] --> NULL["null"]
```

**計算量**:

| 操作 | 時間計算量 |
|------|-----------|
| push | O(1) |
| pop | O(1) |
| peek | O(1) |
| isEmpty | O(1) |

空間計算量は O(n) だが、各要素がノードとして個別に確保され、次のノードへのポインタ（参照）を保持するため、配列ベースと比較して要素あたりのメモリ使用量が大きい。

**連結リストベースの利点**:
- 容量の上限がない（メモリが許す限り追加できる）
- push が常に最悪 O(1) である（リサイズが発生しない）

**連結リストベースの欠点**:
- ポインタ分の追加メモリが必要
- ノードがメモリ上で離散的に配置されるため、キャッシュ効率が劣る

### どちらを選ぶか

実用上は、配列ベースの実装が選ばれることが多い。理由は以下の通りである。

1. **キャッシュ効率**: 連続したメモリ領域へのアクセスは、現代のCPUのキャッシュ階層と相性がよい
2. **メモリ効率**: ポインタのオーバーヘッドがない
3. **償却 O(1)**: 動的配列のリサイズは頻度が低く、実用上は十分に高速

リアルタイムシステムなど、個々の操作が厳密に O(1) であることが求められる場面では、連結リストベースが適する場合がある。

---

## 3.3 キュー

### 概念

キューは、要素の追加が一方の端（**リア** / rear）から、取り出しがもう一方の端（**フロント** / front）から行われるデータ構造である。

日常的な例として、レジの行列を考えるとわかりやすい。新しい人は列の最後尾に並び、サービスを受けるのは列の先頭の人からである。これが FIFO（First In, First Out）の原則である。最初に追加された要素が最初に取り出される。

```mermaid
graph LR
    subgraph "キューの概念"
        direction LR
        FRONT["フロント（取り出し側）"]
        A["要素A"]
        B["要素B"]
        C["要素C"]
        REAR["リア（追加側）"]
        FRONT --> A --> B --> C --> REAR
    end
```

### 基本操作

キューは以下の3つの基本操作を提供する。

| 操作 | 説明 |
|------|------|
| **enqueue(x)** | 要素 x をリアに追加する |
| **dequeue()** | フロントの要素を取り出して返す（要素は削除される） |
| **peek()** | フロントの要素を返す（要素は削除しない） |

スタックと同様に、**isEmpty()** と **size()** も一般的に提供される。空のキューに対する dequeue や peek はエラーである。

なお、言語やライブラリによっては enqueue を offer / add / push、dequeue を poll / remove / shift と呼ぶこともある。名前は異なるが、FIFO の操作であることに変わりはない。

### 操作の流れ

| 操作 | 返り値 | キューの状態（左がフロント、右がリア） |
|------|--------|--------------------------------------|
| enqueue(A) | -- | [A] |
| enqueue(B) | -- | [A, B] |
| enqueue(C) | -- | [A, B, C] |
| peek() | A | [A, B, C] |
| dequeue() | A | [B, C] |
| dequeue() | B | [C] |
| enqueue(D) | -- | [C, D] |
| dequeue() | C | [D] |

---

## 3.4 キューの実装

### 連結リストベースの実装

単方向連結リストの先頭をフロント、末尾をリアとして使う。末尾への追加を O(1) にするために、リアへのポインタを保持する。

```
structure Node:
    value
    next

structure LinkedListQueue:
    frontNode = null
    rearNode = null
    count = 0

function enqueue(queue, x):
    newNode = new Node
    newNode.value = x
    newNode.next = null
    if isEmpty(queue):
        queue.frontNode = newNode
        queue.rearNode = newNode
    else:
        queue.rearNode.next = newNode  // 現在のリアの次に新ノードを繋ぐ
        queue.rearNode = newNode       // リアを新ノードに更新
    queue.count = queue.count + 1

function dequeue(queue):
    if isEmpty(queue):
        error "Queue is empty"
    x = queue.frontNode.value
    queue.frontNode = queue.frontNode.next  // フロントを次のノードに移す
    if queue.frontNode == null:
        queue.rearNode = null  // キューが空になった場合
    queue.count = queue.count - 1
    return x

function peek(queue):
    if isEmpty(queue):
        error "Queue is empty"
    return queue.frontNode.value

function isEmpty(queue):
    return queue.frontNode == null

function size(queue):
    return queue.count
```

```mermaid
graph LR
    FRONT["frontNode"] --> A["A | next"] --> B["B | next"] --> C["C | next"] --> NULL["null"]
    REAR["rearNode"] --> C
```

**計算量**:

| 操作 | 時間計算量 |
|------|-----------|
| enqueue | O(1) |
| dequeue | O(1) |
| peek | O(1) |
| isEmpty | O(1) |

### 配列ベースの実装（素朴な方法とその問題）

配列でキューを素朴に実装すると、深刻な問題が生じる。

フロントを配列の先頭（インデックス 0）、リアを末尾とする素朴な実装を考えてみよう。enqueue は配列の末尾に追加すればよいので O(1) だが、dequeue でフロントの要素を取り除くと、残りの全要素を1つ前にずらす必要があり O(n) かかる。

逆に、フロントのインデックスをずらすだけにすると dequeue は O(1) になるが、配列の先頭部分が使われないまま無駄になる。dequeue を繰り返すとフロントのインデックスがどんどん後ろに移動し、配列の前半が空き領域として残る。

```mermaid
graph TB
    subgraph "素朴な実装の問題"
        direction TB
        subgraph "初期状態"
            I0["A | B | C | D | _ | _ | _ | _"]
            I0F["front=0, rear=3"]
        end
        subgraph "dequeue 2回後"
            I1["_ | _ | C | D | _ | _ | _ | _"]
            I1F["front=2, rear=3"]
        end
        subgraph "enqueue 4回後"
            I2["_ | _ | C | D | E | F | G | H"]
            I2F["front=2, rear=7 → これ以上追加できない！"]
        end
    end
```

配列にはまだ空き（インデックス 0, 1）があるにもかかわらず、リアが配列の末尾に達したため追加できなくなる。この問題を解決するのが**循環バッファ**（circular buffer / ring buffer）である。

### 配列ベースの実装（循環バッファ）

循環バッファでは、配列の末尾に達したら先頭に戻ることで、配列を論理的にリング状に扱う。具体的には、インデックスの更新に**剰余演算**（mod）を使う。

```mermaid
graph TB
    subgraph "循環バッファの概念"
        direction TB
        A0["[0]"] --- A1["[1]"] --- A2["[2]"] --- A3["[3]"] --- A4["[4]"] --- A5["[5]"] --- A6["[6]"] --- A7["[7]"] --- A0
    end
```

```
structure CircularArrayQueue:
    array = new Array[INITIAL_CAPACITY]
    front = 0      // フロントのインデックス
    rear = 0       // 次に追加する位置のインデックス
    count = 0      // 現在の要素数
    capacity = INITIAL_CAPACITY

function enqueue(queue, x):
    if queue.count == queue.capacity:
        resize(queue)  // 容量拡張
    queue.array[queue.rear] = x
    queue.rear = (queue.rear + 1) mod queue.capacity  // 剰余で循環
    queue.count = queue.count + 1

function dequeue(queue):
    if isEmpty(queue):
        error "Queue is empty"
    x = queue.array[queue.front]
    queue.front = (queue.front + 1) mod queue.capacity  // 剰余で循環
    queue.count = queue.count - 1
    return x

function peek(queue):
    if isEmpty(queue):
        error "Queue is empty"
    return queue.array[queue.front]

function isEmpty(queue):
    return queue.count == 0

function size(queue):
    return queue.count
```

**循環のしくみ**: `(index + 1) mod capacity` により、インデックスが `capacity - 1` の次は `0` に戻る。たとえば capacity が 8 のとき、`(7 + 1) mod 8 = 0` である。

**満杯と空の判定**: front と rear が同じ位置にある場合、キューが空なのか満杯なのかが区別できない。この問題にはいくつかの解決方法がある。

1. **要素数を別途管理する**（上の擬似コードの方法）: count 変数で要素数を追跡する。最もわかりやすい
2. **1つ分の空き領域を常に残す**: 要素数が `capacity - 1` に達したら満杯とする。`front == rear` なら空、`(rear + 1) mod capacity == front` なら満杯
3. **フラグを持つ**: 最後の操作が enqueue だったか dequeue だったかを記録する

**リサイズ**: 容量拡張時は、循環を解消して新しい配列に先頭から順にコピーし直す必要がある。

```
function resize(queue):
    newCapacity = queue.capacity * 2
    newArray = new Array[newCapacity]
    for i = 0 to queue.count - 1:
        newArray[i] = queue.array[(queue.front + i) mod queue.capacity]
    queue.array = newArray
    queue.front = 0
    queue.rear = queue.count
    queue.capacity = newCapacity
```

**計算量**:

| 操作 | 時間計算量 | 備考 |
|------|-----------|------|
| enqueue | O(1) 償却 | リサイズ時に O(n) |
| dequeue | O(1) | |
| peek | O(1) | |
| isEmpty | O(1) | |

### 実装方式の比較

| 観点 | 配列ベース（循環バッファ） | 連結リストベース |
|------|--------------------------|----------------|
| enqueue | O(1) 償却 | O(1) 最悪 |
| dequeue | O(1) | O(1) |
| メモリ効率 | 高い（ポインタ不要） | 低い（ノード毎にポインタ） |
| キャッシュ効率 | 高い（連続メモリ） | 低い（離散メモリ） |
| 容量制限 | リサイズ可能だが一時的にメモリを多く使う | なし |

スタックと同様、実用上は配列ベース（循環バッファ）の方がキャッシュ効率とメモリ効率の点で有利なことが多い。

---

## 3.5 両端キュー（deque）

### 概念

**両端キュー**（deque: double-ended queue、「デック」と読む）は、**両方の端**から要素の追加と取り出しができるデータ構造である。スタックとキューの両方の機能を兼ね備えている。

```mermaid
graph LR
    subgraph "両端キューの概念"
        direction LR
        LOP["← 追加/取り出し"]
        A["要素A"]
        B["要素B"]
        C["要素C"]
        ROP["追加/取り出し →"]
        LOP --- A --- B --- C --- ROP
    end
```

### 基本操作

| 操作 | 説明 |
|------|------|
| **pushFront(x)** | 先頭に要素 x を追加する |
| **pushBack(x)** | 末尾に要素 x を追加する |
| **popFront()** | 先頭の要素を取り出して返す |
| **popBack()** | 末尾の要素を取り出して返す |
| **peekFront()** | 先頭の要素を返す（削除しない） |
| **peekBack()** | 末尾の要素を返す（削除しない） |

### 実装

**循環バッファ**: キューの循環バッファを拡張し、front 側へも追加・削除できるようにする。front を後退させるには `(front - 1 + capacity) mod capacity` とすればよい。すべての操作が O(1) 償却で実現できる。

**双方向連結リスト**: 各ノードが前後両方のノードへのポインタを持つ。先頭・末尾の両方で追加・削除が O(1) で行える。

| 操作 | 配列ベース（循環バッファ） | 双方向連結リストベース |
|------|--------------------------|---------------------|
| pushFront / pushBack | O(1) 償却 | O(1) |
| popFront / popBack | O(1) 償却 / O(1) | O(1) |
| メモリ効率 | 高い | 低い（ポインタ2つ分のオーバーヘッド） |

### スタック・キューとの関係

deque は汎用的なデータ構造であり、操作を制限することでスタックやキューとして使える。

- **スタックとして使う**: pushBack と popBack のみを使用（または pushFront と popFront のみ）
- **キューとして使う**: pushBack と popFront を使用（または pushFront と popBack）

多くの標準ライブラリでは、deque がスタックやキューの内部実装に利用されている。たとえば C++ の `std::stack` や `std::queue` のデフォルトの内部コンテナは `std::deque` である。

---

## 3.6 応用例

### コールスタック

プログラムの実行において、関数の呼び出しと復帰は**コールスタック**（call stack）によって管理される。これはスタックの最も重要な応用例の一つである。

関数が呼び出されると、その関数の**スタックフレーム**（戻りアドレス、引数、ローカル変数などを含む）がコールスタックに push される。関数が終了すると、スタックフレームが pop され、呼び出し元に制御が戻る。

```
function main():
    x = funcA(5)
    print(x)

function funcA(n):
    return funcB(n + 1)

function funcB(n):
    return n * 2
```

この実行の流れにおけるコールスタックの変化は以下の通りである。

```mermaid
graph TB
    subgraph "①main 実行中"
        S1["main"]
    end
    subgraph "②funcA 呼び出し"
        S2A["funcA(5)"]
        S2B["main"]
        S2A --- S2B
    end
    subgraph "③funcB 呼び出し"
        S3A["funcB(6)"]
        S3B["funcA(5)"]
        S3C["main"]
        S3A --- S3B --- S3C
    end
    subgraph "④funcB 終了"
        S4A["funcA(5)"]
        S4B["main"]
        S4A --- S4B
    end
    subgraph "⑤funcA 終了"
        S5["main"]
    end

    S1 --> S2A --> S3A --> S4A --> S5
```

再帰呼び出しが深くなりすぎると、コールスタックの容量を超えて**スタックオーバーフロー**（stack overflow）が発生する。これが「スタック」オーバーフローと呼ばれる所以は、まさにこのコールスタックが溢れることに由来している。

### タスクキュー・メッセージキュー

OS のプロセススケジューリングやイベント駆動システムでは、キューが広く使われている。

**タスクキュー**: OS は実行待ちのプロセスやスレッドをキューで管理する。CPU が空くと、キューのフロントからタスクを取り出して実行する。これにより到着順にタスクが処理される（厳密には、優先度付きキューを使った優先度ベースのスケジューリングなど、より複雑な方式が用いられることも多い）。

**メッセージキュー**: 分散システムやマイクロサービス間の通信において、メッセージキュー（RabbitMQ、Apache Kafka など）が使われる。送信側がメッセージを enqueue し、受信側が dequeue することで、非同期かつ疎結合な通信が実現される。

**イベントループ**: 多くの GUI フレームワークや JavaScript の実行環境では、イベントやコールバックがキューに追加され、イベントループがフロントから順に取り出して処理する。

### 括弧の対応チェック

スタックの古典的な応用例として、数式やプログラムコードにおける括弧の対応チェックがある。

問題: 文字列に含まれる括弧 `(`、`)`、`[`、`]`、`{`、`}` が正しく対応しているかを判定する。

アルゴリズム:
1. 文字列を先頭から1文字ずつ走査する
2. 開き括弧が現れたらスタックに push する
3. 閉じ括弧が現れたら、スタックから pop して対応する開き括弧かどうかを確認する
4. 対応しなければ不正
5. 走査終了時にスタックが空であれば正しい対応

```
function isBalanced(s):
    stack = new Stack

    for each char in s:
        if char is '(' or '[' or '{':
            stack.push(char)
        else if char is ')' or ']' or '}':
            if stack.isEmpty():
                return false          // 対応する開き括弧がない
            open = stack.pop()
            if not isMatchingPair(open, char):
                return false          // 括弧の種類が一致しない

    return stack.isEmpty()            // スタックが空なら全て対応済み

function isMatchingPair(open, close):
    return (open == '(' and close == ')')
        or (open == '[' and close == ']')
        or (open == '{' and close == '}')
```

**なぜスタックが適しているのか**: 括弧の対応は「最も内側の括弧から先に閉じる」という LIFO の構造を持っている。たとえば `({[]})` では、`[` が最後に開かれ、最初に閉じられる。この入れ子構造がスタックの LIFO 原則と一致する。

**計算量**: 文字列の長さを n とすると、時間計算量 O(n)、空間計算量 O(n)（最悪の場合、全て開き括弧のとき）。

### 幅優先探索（BFS）

グラフやツリーの**幅優先探索**（BFS: Breadth-First Search）は、キューを使って実現される。これはキューの最も重要な応用例の一つであり、第6章（グラフ）で詳しく扱うが、ここではキューとの関係に焦点を当てて概要を説明する。

BFS は、開始ノードに近い順（同じ深さのノードを全て訪問してから、次の深さに進む）にグラフを探索するアルゴリズムである。

```
function bfs(graph, startNode):
    queue = new Queue
    visited = new Set

    queue.enqueue(startNode)
    visited.add(startNode)

    while not queue.isEmpty():
        current = queue.dequeue()
        process(current)             // 現在のノードを処理

        for each neighbor in graph.neighbors(current):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.enqueue(neighbor)
```

```mermaid
graph TB
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    B --- E((E))
    C --- F((F))
```

上のグラフで A から BFS を実行すると、訪問順序は A → B → C → D → E → F のように、深さが浅いノードから順に処理される。

**なぜキューが適しているのか**: BFS では、現在の深さの全ノードを処理してから次の深さに進む。先に発見された（キューに追加された）ノードを先に処理する FIFO の性質が、この「層ごとの探索」を自然に実現する。

厳密には、BFS の訪問順序は同じ深さのノード間では追加順に依存し、グラフの隣接リストの順序によって変わる。上の例は一つの可能な訪問順序である。

なお、対照的にスタックを使うと**深さ優先探索**（DFS: Depth-First Search）になる。こちらは一つの枝を深く進んでから戻る探索方法であり、再帰（コールスタック）を使った実装が一般的である。

---

## 3.7 スタックとキューの比較

| 観点 | スタック（LIFO） | キュー（FIFO） |
|------|----------------|---------------|
| 追加位置 | トップ（一方の端） | リア（一方の端） |
| 取り出し位置 | トップ（追加と同じ端） | フロント（追加と反対の端） |
| 典型的な応用 | 関数呼び出し管理、括弧チェック、DFS、Undo操作 | タスクスケジューリング、BFS、メッセージキュー |
| 配列実装 | 単純（末尾操作のみ） | 循環バッファが必要 |
| 連結リスト実装 | 単方向（先頭操作のみ） | 単方向（先頭・末尾ポインタ） |

---

## まとめ

- **スタック**は LIFO（後入れ先出し）のデータ構造であり、push、pop、peek の3つの基本操作を持つ。配列ベースでも連結リストベースでも、すべての基本操作を O(1) で実現できる（配列ベースの push は償却 O(1)）
- **キュー**は FIFO（先入れ先出し）のデータ構造であり、enqueue、dequeue、peek の3つの基本操作を持つ。配列ベースでは**循環バッファ**を用いることで、素朴な配列実装の空間浪費の問題を解決する
- **両端キュー（deque）**は両端から追加・取り出しが可能な汎用データ構造であり、スタックとキューの両方の機能を兼ね備える
- スタックは**コールスタック**や**括弧の対応チェック**、**深さ優先探索**などで使われ、キューは**タスクスケジューリング**や**幅優先探索**などで使われる
- 配列ベースと連結リストベースの実装にはそれぞれ利点と欠点があるが、実用上はキャッシュ効率とメモリ効率に優れる配列ベースの実装が広く用いられている
