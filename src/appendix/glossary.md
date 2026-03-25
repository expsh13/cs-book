# 用語集

本書で登場する主要な用語をアルファベット順に示す。括弧内は初出の章番号。

---

## A

- **ACID** (26章) -- Atomicity（原子性）、Consistency（一貫性）、Isolation（分離性）、Durability（永続性）。トランザクションが満たすべき4つの特性。
- **ALU** (10章) -- Arithmetic Logic Unit。算術演算と論理演算を実行するCPUの構成要素。
- **AST** (17章) -- Abstract Syntax Tree（抽象構文木）。ソースコードの構造を表現する木構造で、構文的な冗長性を除去したもの。
- **async/await** (16章) -- コルーチンベースの非同期処理を同期的な見た目で記述するための構文。
- **AVL木** (5章) -- 任意のノードにおいて左右の部分木の高さの差が1以下である平衡二分探索木。

## B

- **B木 / B+木** (26章) -- 多分岐の平衡探索木。ディスクI/Oを最小化するためデータベースのインデックスに広く使われる。
- **BFS** (5章, 6章) -- Breadth-First Search（幅優先探索）。キューを用いてグラフや木を層ごとに探索するアルゴリズム。
- **Big O記法** (1章) -- アルゴリズムの計算量の上界を表す漸近記法。入力サイズに対する増加率を表現する。
- **BST** (5章) -- Binary Search Tree（二分探索木）。各ノードの左部分木の値がすべて小さく、右部分木の値がすべて大きい二分木。

## C

- **CAP定理** (27章) -- 分散システムは一貫性（Consistency）、可用性（Availability）、分断耐性（Partition Tolerance）の3つを同時に満たすことができないという定理。
- **CDN** (22章) -- Content Delivery Network。地理的に分散したエッジサーバによりコンテンツを配信するネットワーク。
- **CORS** (24章) -- Cross-Origin Resource Sharing。異なるオリジン間でのリソース共有を制御するHTTPの仕組み。
- **CPU** (10章) -- Central Processing Unit（中央処理装置）。命令の実行を担うコンピュータの中核部品。
- **CSRF** (24章) -- Cross-Site Request Forgery。ユーザーの認証済みセッションを悪用して意図しないリクエストを送信させる攻撃。
- **CSP** (24章) -- Content Security Policy。Webページが読み込めるリソースのソースを制限するセキュリティメカニズム。

## D

- **DFS** (5章, 6章) -- Depth-First Search（深さ優先探索）。スタックまたは再帰を用いてグラフや木を深さ方向に探索するアルゴリズム。
- **DNS** (21章) -- Domain Name System。ドメイン名をIPアドレスに変換する分散型階層データベース。
- **DP** (8章) -- Dynamic Programming（動的計画法）。重複する部分問題を持つ問題を、部分問題の解を記録して効率的に解く手法。

## E

- **ETag** (22章) -- HTTPレスポンスに含まれるリソースの識別子。条件付きリクエストでキャッシュの有効性を検証するために使用される。

## F

- **FIFO** (3章) -- First In, First Out。最初に入れた要素を最初に取り出すデータ構造の方式。キューの動作原理。

## G

- **GC** (13章) -- Garbage Collection（ガベージコレクション）。不要になったメモリを自動的に回収する仕組み。

## H

- **HMAC** (19章) -- Hash-based Message Authentication Code。ハッシュ関数を用いたメッセージ認証コード。
- **HTTP** (20章) -- HyperText Transfer Protocol。Webにおけるクライアントとサーバ間の通信プロトコル。

## I

- **IEEE 754** (9章) -- 浮動小数点数の表現と演算に関する国際標準規格。
- **IPC** (15章) -- Inter-Process Communication（プロセス間通信）。プロセス同士がデータを交換するための仕組みの総称。

## J

- **JIT** (17章) -- Just-In-Time compilation。実行時にコードをコンパイルする方式。プロファイル情報に基づく最適化が可能。

## K

- **KVS** (27章) -- Key-Value Store。キーと値のペアでデータを管理するNoSQLデータベースの一形態。

## L

- **LIFO** (3章) -- Last In, First Out。最後に入れた要素を最初に取り出すデータ構造の方式。スタックの動作原理。
- **LRU** (11章) -- Least Recently Used。最も長く使われていない要素を置換対象とするキャッシュ置換アルゴリズム。

## M

- **MAC** (19章) -- Message Authentication Code。メッセージの完全性と送信者の認証を提供する短い情報。
- **MVCC** (26章) -- Multi-Version Concurrency Control。データの複数バージョンを保持することで読み取りと書き込みを並行に実行する手法。

## N

- **NAT** (18章) -- Network Address Translation。プライベートIPアドレスとグローバルIPアドレスを変換する技術。
- **NoSQL** (27章) -- Not Only SQL。リレーショナルモデル以外のデータモデルを持つデータベースの総称。

## O

- **OS** (14章) -- Operating System（オペレーティングシステム）。ハードウェアの抽象化と資源管理を担うソフトウェア。

## P

- **PCB** (15章) -- Process Control Block。プロセスの状態を管理するためにOSが保持するデータ構造。
- **PKI** (19章) -- Public Key Infrastructure（公開鍵基盤）。公開鍵暗号の信頼性を支える認証局・証明書の仕組み。

## Q

- **QUIC** (20章) -- UDPをベースとしたトランスポートプロトコル。HTTP/3の基盤。接続確立の高速化とストリーム単位のフロー制御を提供する。

## R

- **RDBMS** (25章) -- Relational Database Management System。リレーショナルモデルに基づくデータベース管理システム。
- **RSA** (19章) -- 素因数分解の困難性に基づく公開鍵暗号方式。

## S

- **SOP** (24章) -- Same-Origin Policy（同一オリジンポリシー）。異なるオリジンのリソースへのアクセスを制限するブラウザのセキュリティ機構。
- **SQL** (25章) -- Structured Query Language。リレーショナルデータベースを操作するための宣言型言語。
- **SSE** (23章) -- Server-Sent Events。サーバからクライアントへの一方向イベントストリームを提供するHTTPベースの技術。

## T

- **TCP** (18章) -- Transmission Control Protocol。信頼性のあるストリーム型の通信を提供するトランスポート層プロトコル。
- **TLB** (12章) -- Translation Lookaside Buffer。仮想アドレスから物理アドレスへの変換をキャッシュするハードウェアバッファ。
- **TLS** (20章) -- Transport Layer Security。通信の暗号化・認証・完全性を提供するプロトコル。
- **TTL** (21章) -- Time To Live。DNSレコードやパケットの有効期限を示す値。

## U

- **UDP** (18章) -- User Datagram Protocol。信頼性保証のない軽量なトランスポート層プロトコル。
- **UTF-8** (9章) -- Unicodeの可変長符号化方式。ASCIIと後方互換性を持つ。

## W

- **WebRTC** (23章) -- Web Real-Time Communication。ブラウザ間のP2P通信（音声・映像・データ）を可能にする技術群。
- **WebSocket** (23章) -- HTTPアップグレードにより確立される、全二重の双方向通信プロトコル。

## X

- **XSS** (24章) -- Cross-Site Scripting。悪意のあるスクリプトをWebページに注入する攻撃手法。
