# 第19章: 暗号化の基礎

## この章で学ぶこと

情報セキュリティの根幹を支える**暗号技術**（cryptography）の基礎を学ぶ。共通鍵暗号と公開鍵暗号の仕組み、ハッシュ関数の性質、デジタル署名の検証の流れ、そして公開鍵基盤（PKI）による信頼の構築まで、現代のインターネット通信を支える暗号技術の全体像を理解することを目指す。

---

## 19.1 暗号化の目的

暗号技術は単に「データを読めなくする」ための技術ではない。暗号技術が提供するセキュリティ上の性質は、大きく4つに分類される。

### 機密性（Confidentiality）

データの内容を、正当な受信者以外が読めないようにする性質。暗号化（encryption）によって実現される。ネットワーク上を流れるデータを第三者が傍受しても、暗号化されていれば内容を知ることはできない。

### 完全性（Integrity）

データが送信途中で改ざんされていないことを検証できる性質。ハッシュ関数やメッセージ認証コード（MAC）によって実現される。完全性が保証されていなければ、受信したデータが本当に送信されたものと同一であるかを確認できない。

### 認証（Authentication）

通信相手が本当に主張している本人であることを確認できる性質。デジタル署名や証明書によって実現される。認証がなければ、攻撃者が正当な通信相手になりすまして通信を行う「中間者攻撃」（man-in-the-middle attack）が可能になる。

### 否認防止（Non-repudiation）

メッセージの送信者が、後からそのメッセージを送ったことを否認できないようにする性質。デジタル署名によって実現される。たとえば、電子契約において署名者が「自分は署名していない」と主張することを防ぐ。

これら4つの性質は独立しており、用途に応じて必要な性質の組み合わせが異なる。たとえば、Webブラウジングにおける HTTPS 通信では、機密性・完全性・認証の3つが求められる。電子署名のシステムでは、否認防止が特に重要になる。

---

## 19.2 共通鍵暗号

**共通鍵暗号**（symmetric-key cryptography）は、暗号化と復号に**同じ鍵**を使う方式である。送信者と受信者が事前に同じ秘密鍵を共有している必要がある。

```mermaid
sequenceDiagram
    participant A as 送信者（Alice）
    participant B as 受信者（Bob）
    Note over A,B: 事前に共通の秘密鍵を共有
    A->>A: 平文を秘密鍵で暗号化
    A->>B: 暗号文を送信
    B->>B: 暗号文を同じ秘密鍵で復号
    Note over B: 平文を取得
```

共通鍵暗号は公開鍵暗号と比較して処理が高速であり、大量のデータの暗号化に適している。一方で、「どうやって安全に鍵を共有するか」という**鍵配送問題**（key distribution problem）を抱えている。この問題は後述する公開鍵暗号や鍵交換プロトコルによって解決される。

### 19.2.1 ブロック暗号とストリーム暗号

共通鍵暗号は、データの処理方法によって大きく2つに分類される。

**ブロック暗号**（block cipher）は、データを固定長のブロック（たとえば128ビット）に分割し、ブロック単位で暗号化を行う。同じ鍵と同じ平文ブロックからは常に同じ暗号文ブロックが生成される（決定的な変換）。代表的なアルゴリズムに AES がある。

**ストリーム暗号**（stream cipher）は、鍵から擬似乱数列（キーストリーム）を生成し、平文と1ビットまたは1バイトずつ XOR 演算を行って暗号化する。代表的なアルゴリズムに ChaCha20 がある。

ストリーム暗号は逐次的にデータを処理できるため、データの全体長が事前にわからない場合やリアルタイムの通信に適している。ブロック暗号は後述する暗号利用モードと組み合わせることで、ストリーム暗号的な振る舞いをさせることもできる（CTRモードなど）。

### 19.2.2 AES（Advanced Encryption Standard）

**AES** は現在最も広く使用されているブロック暗号であり、2001年に NIST（米国立標準技術研究所）によって標準化された（FIPS 197）。

AES の主な特徴は以下のとおりである。

- **ブロックサイズ**: 128ビット固定
- **鍵長**: 128ビット、192ビット、256ビットの3種類（それぞれ AES-128、AES-192、AES-256 と呼ばれる）
- **ラウンド数**: 鍵長に応じて10、12、14ラウンド

AES の暗号化処理は、以下の4つの操作をラウンドごとに繰り返すことで行われる。

1. **SubBytes**: 各バイトを S-Box（置換表）を使って非線形に変換する。暗号の安全性に不可欠な非線形性を提供する
2. **ShiftRows**: 行単位でバイトを循環シフトする。異なる列のバイトを混合する効果がある
3. **MixColumns**: 列単位でバイトを線形変換する。各列内のバイトを拡散する（最終ラウンドでは省略される）
4. **AddRoundKey**: ラウンド鍵と XOR 演算を行う。秘密鍵の情報を暗号化処理に注入する

```
function AES_Encrypt(plaintext, key):
    state = plaintext                    // 128ビットの状態行列
    roundKeys = KeyExpansion(key)        // 鍵からラウンド鍵を生成

    state = AddRoundKey(state, roundKeys[0])

    for round = 1 to Nr - 1:            // Nr: ラウンド数（10/12/14）
        state = SubBytes(state)
        state = ShiftRows(state)
        state = MixColumns(state)
        state = AddRoundKey(state, roundKeys[round])

    // 最終ラウンド（MixColumns なし）
    state = SubBytes(state)
    state = ShiftRows(state)
    state = AddRoundKey(state, roundKeys[Nr])

    return state                         // 128ビットの暗号文
```

AES は設計時点から、ソフトウェアとハードウェアの両方で効率的に実装できるよう考慮されている。現代の多くのCPUは AES 専用の命令セット（Intel の AES-NI など）を備えており、ハードウェアレベルで高速な暗号化・復号が可能である。

### 19.2.3 暗号利用モード

ブロック暗号は固定長のブロック（AES では128ビット）しか暗号化できない。任意の長さのデータを暗号化するには、**暗号利用モード**（block cipher mode of operation）を使ってブロック暗号を繰り返し適用する方法を定める必要がある。

暗号利用モードの選択は暗号システムの安全性に直結するため、その特性を正しく理解することが極めて重要である。

#### ECB（Electronic Codebook）モード

最も単純なモードで、各ブロックを独立に暗号化する。

```
function ECB_Encrypt(plaintext, key):
    blocks = SplitIntoBlocks(plaintext)  // 128ビットずつ分割
    ciphertext = []

    for each block in blocks:
        encryptedBlock = AES_Encrypt(block, key)
        ciphertext.append(encryptedBlock)

    return ciphertext
```

ECBモードは**実用上使ってはならない**。同じ平文ブロックが常に同じ暗号文ブロックになるため、平文のパターンが暗号文に漏洩する。たとえば、画像データをECBモードで暗号化すると、同じ色のピクセルが同じ暗号文になり、暗号化後の画像にも元の画像の輪郭が残ってしまう。

#### CBC（Cipher Block Chaining）モード

各ブロックの暗号化前に、直前の暗号文ブロックと XOR をとることで、同じ平文ブロックでも異なる暗号文を生成する。最初のブロックには**初期化ベクトル**（Initialization Vector, IV）を使う。

```
function CBC_Encrypt(plaintext, key, iv):
    blocks = SplitIntoBlocks(plaintext)
    ciphertext = []
    previousBlock = iv                   // 最初は IV を使用

    for each block in blocks:
        xored = XOR(block, previousBlock)
        encryptedBlock = AES_Encrypt(xored, key)
        ciphertext.append(encryptedBlock)
        previousBlock = encryptedBlock   // 次のブロックとの連鎖

    return ciphertext
```

CBCモードは ECB の問題を解決するが、以下の制約がある。

- **IV はメッセージごとに一意でなければならない**。同じ鍵で同じ IV を再利用すると、安全性が損なわれる
- 各ブロックの暗号化が前のブロックに依存するため、**並列化できない**（復号は並列化可能）
- **パディングオラクル攻撃**（padding oracle attack）に対して脆弱になりうる。この攻撃は、復号時のパディング検証エラーの有無を観察することで平文を復元するものであり、CBCモードを使う場合はパディング検証のタイミングに注意が必要である

#### CTR（Counter）モード

カウンター値を暗号化してキーストリームを生成し、平文と XOR する。ブロック暗号をストリーム暗号のように使えるモードである。

```
function CTR_Encrypt(plaintext, key, nonce):
    blocks = SplitIntoBlocks(plaintext)
    ciphertext = []

    for i = 0 to length(blocks) - 1:
        counterBlock = nonce || i        // nonce とカウンター値を結合
        keyStream = AES_Encrypt(counterBlock, key)
        encryptedBlock = XOR(blocks[i], keyStream)
        ciphertext.append(encryptedBlock)

    return ciphertext
```

CTRモードの利点は以下のとおりである。

- **暗号化・復号ともに並列化可能**: 各ブロックの処理が独立している
- **暗号化と復号の処理が同じ**: XOR は自身が逆演算であるため、暗号化関数のみを実装すればよい
- **パディング不要**: 最終ブロックが端数でも、キーストリームの対応する部分だけを使えばよい

ただし、**同じ鍵で同じ nonce を絶対に再利用してはならない**。nonce が再利用されると、2つの暗号文を XOR することで2つの平文の XOR が得られ、平文が復元される危険がある。

#### GCM（Galois/Counter Mode）

CTRモードによる暗号化に加え、**認証タグ**（authentication tag）を生成して完全性と認証を同時に提供するモードである。このように暗号化と認証を一体化した方式を **AEAD**（Authenticated Encryption with Associated Data）と呼ぶ。

```
function GCM_Encrypt(plaintext, key, nonce, associatedData):
    // CTRモードで暗号化
    ciphertext = CTR_Encrypt(plaintext, key, nonce)

    // GHASH（ガロア体上のハッシュ）で認証タグを計算
    // associatedData と ciphertext の両方を認証の対象にする
    tag = GHASH(key, nonce, associatedData, ciphertext)

    return (ciphertext, tag)

function GCM_Decrypt(ciphertext, key, nonce, associatedData, tag):
    // まず認証タグを検証
    expectedTag = GHASH(key, nonce, associatedData, ciphertext)

    if tag != expectedTag:
        return ERROR                     // 改ざん検出: 復号を拒否

    // 認証に成功した場合のみ復号
    plaintext = CTR_Decrypt(ciphertext, key, nonce)
    return plaintext
```

GCM は以下の特性を持つ。

- **暗号化と完全性保証を同時に実現**: 暗号文が改ざんされた場合、認証タグの検証で検出できる
- **Associated Data の認証**: 暗号化はしないが改ざんを検知したいデータ（ヘッダ情報など）も認証の対象に含められる
- **高速**: CTRモードの並列性を活かしつつ、GHASH もハードウェア支援（PCLMULQDQ 命令など）により高速に計算できる

現在の TLS 1.3 では AES-128-GCM と AES-256-GCM が必須の暗号スイートとして規定されており（RFC 8446）、事実上の標準となっている。

**暗号利用モードの選択指針**: 新しいシステムを設計する場合、特別な理由がない限り **GCM** または同等の AEAD モードを使用すべきである。ECB は決して使用してはならない。CBC は AEAD が使えない環境でのみ検討し、その場合も別途 MAC による完全性検証を組み合わせる必要がある（後述する「Encrypt-then-MAC」の構成）。

---

## 19.3 公開鍵暗号

**公開鍵暗号**（public-key cryptography、非対称暗号とも呼ばれる）は、暗号化と復号に**異なる鍵のペア**を使う方式である。1976年に Whitfield Diffie と Martin Hellman が概念を発表し、暗号技術に革命をもたらした。

公開鍵暗号では、各ユーザーが**公開鍵**（public key）と**秘密鍵**（private key / secret key）のペアを持つ。公開鍵は誰にでも公開でき、秘密鍵は本人だけが保持する。

```mermaid
sequenceDiagram
    participant A as 送信者（Alice）
    participant B as 受信者（Bob）
    Note over B: 鍵ペアを生成<br/>公開鍵 + 秘密鍵
    B->>A: 公開鍵を送付（公開情報）
    A->>A: Bobの公開鍵で平文を暗号化
    A->>B: 暗号文を送信
    B->>B: 自分の秘密鍵で暗号文を復号
    Note over B: 平文を取得
    Note over A,B: 秘密鍵を知らない第三者は復号できない
```

公開鍵暗号は鍵配送問題を解決する。送信者は受信者の公開鍵さえ入手すれば暗号化できるため、事前に秘密の鍵を共有する必要がない。ただし、公開鍵暗号は共通鍵暗号と比較して処理が非常に遅い（一般に100倍から1000倍程度）。そのため、実際の通信では公開鍵暗号で共通鍵を安全に交換し、データの暗号化自体は共通鍵暗号で行う**ハイブリッド暗号**方式が広く用いられている。

### 19.3.1 RSA

**RSA** は1977年に Ron Rivest、Adi Shamir、Leonard Adleman によって発表された公開鍵暗号アルゴリズムであり、最も広く知られた公開鍵暗号の一つである。

RSA の安全性は、**大きな合成数の素因数分解が計算上困難である**という仮定に基づいている。

#### 鍵生成の流れ

```
function RSA_KeyGeneration(bitLength):
    // 1. 大きな素数 p, q をランダムに生成
    p = GenerateLargePrime(bitLength / 2)
    q = GenerateLargePrime(bitLength / 2)

    // 2. n = p × q を計算（これが公開鍵の一部になる）
    n = p * q

    // 3. φ(n) = (p - 1)(q - 1) を計算（オイラーのトーシェント関数）
    phi_n = (p - 1) * (q - 1)

    // 4. 公開指数 e を選ぶ（一般的に e = 65537 が使用される）
    e = 65537

    // 5. e の φ(n) を法とする逆元 d を計算
    //    d × e ≡ 1 (mod φ(n))
    d = ModularInverse(e, phi_n)

    publicKey = (n, e)
    privateKey = (n, d)
    return (publicKey, privateKey)
```

#### 暗号化と復号

```
function RSA_Encrypt(message, publicKey):
    (n, e) = publicKey
    // message は n 未満の整数として表現される
    ciphertext = ModPow(message, e, n)   // message^e mod n
    return ciphertext

function RSA_Decrypt(ciphertext, privateKey):
    (n, d) = privateKey
    message = ModPow(ciphertext, d, n)   // ciphertext^d mod n
    return message
```

RSA が正しく動作する数学的根拠は、フェルマーの小定理の一般化であるオイラーの定理に基づく。すなわち、`(m^e)^d ≡ m (mod n)` が成り立つ。

#### RSA の鍵長と安全性

RSA の安全性は鍵長（n のビット数）に依存する。現在の推奨は以下のとおりである。

- **2048ビット**: 現時点では安全とされるが、長期的な保護には不十分とする見方もある
- **3072ビット以上**: NIST は2030年以降も使用する鍵として3072ビット以上を推奨している（NIST SP 800-57）
- **4096ビット**: 高い安全性が求められる用途で使用される

なお、RSA を暗号化に使用する場合は、平文をそのまま累乗するのではなく、**OAEP**（Optimal Asymmetric Encryption Padding）などのパディング方式を適用する必要がある。パディングなしの「教科書的RSA」（textbook RSA）は、いくつかの攻撃に対して脆弱である。

### 19.3.2 楕円曲線暗号（ECC）

**楕円曲線暗号**（Elliptic Curve Cryptography, ECC）は、楕円曲線上の離散対数問題の困難性に基づく公開鍵暗号の体系である。

楕円曲線とは、一般に `y² = x³ + ax + b`（ただし判別式が0でない）で表される曲線であり、暗号では有限体上のこの曲線が使われる。楕円曲線上の点には「加法」を定義でき、この加法に基づいて「スカラー倍」（点 P を k 回加算して kP を求める操作）が定義される。

ECC の安全性は、**楕円曲線離散対数問題**（ECDLP）に基づいている。すなわち、点 P と点 Q = kP が与えられたとき、整数 k を求めることが計算上困難であるという性質を利用する。

ECC の最大の利点は、RSA と同等の安全性をはるかに短い鍵長で実現できることである。

| セキュリティレベル（ビット） | RSA 鍵長 | ECC 鍵長 |
|---|---|---|
| 128 | 3072 | 256 |
| 192 | 7680 | 384 |
| 256 | 15360 | 521 |

鍵長が短いことは、鍵の生成・署名・検証の処理速度、通信データ量、ストレージの面でも有利である。

**ECDSA**（Elliptic Curve Digital Signature Algorithm）は、楕円曲線暗号を用いたデジタル署名アルゴリズムである。Bitcoin のトランザクション署名や TLS の証明書署名など、広く使用されている。

**EdDSA**（Edwards-curve Digital Signature Algorithm）は、ECDSA の改良版ともいえる署名方式で、Ed25519（Curve25519 を使用）が特に普及している。SSH 鍵として `ssh-ed25519` が広く使われているのはこの方式である。EdDSA は ECDSA と比較して、実装がしやすく、サイドチャネル攻撃への耐性が高いという利点がある。

### 19.3.3 鍵交換: Diffie-Hellman

**Diffie-Hellman鍵交換**（DH）は、安全でない通信路上で2者が共通の秘密鍵を確立するためのプロトコルである。1976年に Diffie と Hellman が発表した、公開鍵暗号の概念の出発点となった技術である。

Diffie-Hellman の動作原理を以下に示す。

```
// 事前に合意されたパラメータ（公開）
// p: 大きな素数
// g: p の原始根（生成元）

function DiffieHellman():
    // Alice の処理
    a = RandomSecret()               // Alice の秘密値
    A = ModPow(g, a, p)              // g^a mod p（Alice の公開値）

    // Bob の処理
    b = RandomSecret()               // Bob の秘密値
    B = ModPow(g, b, p)              // g^b mod p（Bob の公開値）

    // 公開値を交換（盗聴されても問題ない）
    // Alice は B を受け取る
    // Bob は A を受け取る

    // 共通秘密の計算
    // Alice: s = B^a mod p = (g^b)^a mod p = g^(ab) mod p
    sharedSecret_Alice = ModPow(B, a, p)

    // Bob:   s = A^b mod p = (g^a)^b mod p = g^(ab) mod p
    sharedSecret_Bob = ModPow(A, b, p)

    // sharedSecret_Alice == sharedSecret_Bob
    // 盗聴者は g, p, A, B を知っているが、a も b も知らないため
    // g^(ab) mod p を計算できない（離散対数問題の困難性）
```

```mermaid
sequenceDiagram
    participant A as Alice
    participant E as 盗聴者（Eve）
    participant B as Bob
    Note over A,B: 公開パラメータ: 素数 p, 生成元 g
    A->>A: 秘密値 a を生成
    A->>B: A = g^a mod p を送信
    Note over E: A を傍受するが a は不明
    B->>B: 秘密値 b を生成
    B->>A: B = g^b mod p を送信
    Note over E: B を傍受するが b は不明
    A->>A: s = B^a mod p を計算
    B->>B: s = A^b mod p を計算
    Note over A,B: 同じ共通秘密 s = g^(ab) mod p を共有
    Note over E: g, p, A, B から s を<br/>計算することは困難
```

現代の TLS 1.3 では、従来の有限体上の DH に代わり、**ECDHE**（Elliptic Curve Diffie-Hellman Ephemeral）が主に使用される。ECDHE は楕円曲線上で Diffie-Hellman 鍵交換を行うもので、より短いパラメータで同等の安全性を実現できる。

「Ephemeral」（一時的）の名が示すとおり、ECDHE では接続ごとに新しい鍵ペアを生成する。これにより、秘密鍵が後から漏洩しても過去の通信内容は保護される。この性質を**前方秘匿性**（forward secrecy）と呼び、現代の暗号プロトコル設計において重要な要件とされている。

---

## 19.4 ハッシュ関数

**暗号学的ハッシュ関数**（cryptographic hash function）は、任意の長さのデータを固定長のハッシュ値（ダイジェスト）に変換する関数である。ハッシュ関数はデータの「指紋」のような役割を果たし、暗号技術の多くの場面で基盤として使われる。

暗号学的ハッシュ関数が満たすべき性質は以下の3つである。

### 原像攻撃耐性（Preimage Resistance）

ハッシュ値 h が与えられたとき、`H(m) = h` を満たすメッセージ m を求めることが計算上困難であること。つまり、ハッシュ値から元のデータを逆算できない。

### 第二原像攻撃耐性（Second Preimage Resistance）

メッセージ m₁ が与えられたとき、`H(m₂) = H(m₁)` かつ `m₂ ≠ m₁` を満たす m₂ を求めることが計算上困難であること。つまり、あるデータと同じハッシュ値を持つ別のデータを見つけることが困難である。

### 衝突耐性（Collision Resistance）

`H(m₁) = H(m₂)` かつ `m₁ ≠ m₂` を満たす任意の組 (m₁, m₂) を求めることが計算上困難であること。第二原像攻撃耐性との違いは、m₁ も自由に選べるという点である。

衝突耐性は第二原像攻撃耐性よりも強い性質である。衝突を見つけるには、**誕生日攻撃**（birthday attack）により、ハッシュ値が n ビットの場合に約 2^(n/2) 回のハッシュ計算で衝突が見つかる確率が高くなる。これは誕生日のパラドックス（23人の集団で同じ誕生日の人がいる確率が50%を超える）と同じ原理である。したがって、SHA-256（出力256ビット）の衝突耐性は 2^128 程度であり、128ビットのセキュリティレベルを提供する。

### SHA-256

**SHA-256** は SHA-2（Secure Hash Algorithm 2）ファミリーの一つで、256ビット（32バイト）のハッシュ値を生成する。NIST により標準化されており（FIPS 180-4）、現在最も広く使用されている暗号学的ハッシュ関数の一つである。

SHA-256 はメッセージを512ビットのブロックに分割し、Merkle-Damgard 構造に基づいて処理する。各ブロックに対して64ラウンドの圧縮関数を適用し、最終的な256ビットのハッシュ値を得る。

```
// SHA-256 のハッシュ値の例（16進数表記）
SHA-256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
SHA-256("Hello") = 185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969

// 1文字の違いでハッシュ値が全く異なる（雪崩効果）
```

上の例が示すように、入力のわずかな変化がハッシュ値の大幅な変化を引き起こす。この性質を**雪崩効果**（avalanche effect）と呼び、暗号学的ハッシュ関数の重要な特性である。

### ハッシュ関数の用途

暗号学的ハッシュ関数は以下のような場面で使われる。

- **データの完全性検証**: ダウンロードしたファイルのハッシュ値を公開されている値と比較し、改ざんがないか確認する
- **パスワードの保存**: パスワードそのものを保存せず、ハッシュ値を保存する（ただし単純なハッシュでは不十分で、bcrypt や Argon2 などの専用のパスワードハッシュ関数を使うべきである）
- **デジタル署名の前処理**: メッセージ全体に署名するのは計算コストが高いため、ハッシュ値に対して署名する
- **HMAC の構成要素**: 後述するメッセージ認証コードの内部でハッシュ関数が使われる

注意点として、**MD5** と **SHA-1** は現在では暗号学的に安全とは見なされていない。MD5 は2004年に現実的な時間で衝突を生成できることが示され、SHA-1 は2017年に Google が SHAttered 攻撃で具体的な衝突を実証した。新しいシステムでは SHA-256 以上を使用すべきである。

---

## 19.5 メッセージ認証コード（MAC）

**メッセージ認証コード**（Message Authentication Code, MAC）は、メッセージの**完全性**と**認証**を同時に保証する仕組みである。送信者と受信者が共有する秘密鍵を使って「認証タグ」を生成し、メッセージに付加する。

ハッシュ関数だけではメッセージの認証はできない。なぜなら、ハッシュ関数は公開のアルゴリズムであり、鍵を使わないため、攻撃者がメッセージを改ざんした後に新しいハッシュ値を計算し直すことが可能だからである。MAC は秘密鍵を用いることで、鍵を知らない攻撃者が正しい認証タグを偽造できないことを保証する。

### HMAC（Hash-based MAC）

**HMAC** は、ハッシュ関数を用いた MAC の標準的な構成方法であり、RFC 2104 で定義されている。

```
function HMAC(key, message):
    // ハッシュ関数のブロックサイズに合わせて鍵を調整
    if length(key) > blockSize:
        key = Hash(key)
    key = PadToBlockSize(key)        // 0で右詰めパディング

    // 2つのパディング定数
    opad = 0x5c5c5c...5c             // ブロックサイズ分の 0x5c
    ipad = 0x3636...36               // ブロックサイズ分の 0x36

    // 内側ハッシュと外側ハッシュの二重構造
    innerHash = Hash(XOR(key, ipad) || message)
    outerHash = Hash(XOR(key, opad) || innerHash)

    return outerHash
```

HMAC の二重ハッシュ構造は、ハッシュ関数の内部状態に対する**長さ拡張攻撃**（length extension attack）を防ぐために設計されている。SHA-256 のような Merkle-Damgard 構造のハッシュ関数は、`Hash(secret || message)` という単純な構成では長さ拡張攻撃に対して脆弱である。HMAC はこの問題を回避する安全な構成として広く使われている。

### Encrypt-then-MAC vs MAC-then-Encrypt

暗号化と MAC を組み合わせる場合、その順序が安全性に影響する。

- **Encrypt-then-MAC**: 平文を暗号化した後、暗号文に対して MAC を計算する。受信者はまず MAC を検証し、正当な場合のみ復号する。**推奨される構成**である
- **MAC-then-Encrypt**: 平文に対して MAC を計算した後、平文と MAC をまとめて暗号化する。CBCモードとの組み合わせでパディングオラクル攻撃の原因となりうる

前述の GCM のような AEAD モードは、暗号化と認証を一体化して提供するため、この順序の問題を設計レベルで回避している。

---

## 19.6 デジタル署名

**デジタル署名**（digital signature）は、公開鍵暗号の技術を応用して、メッセージの**認証**、**完全性**、**否認防止**を実現する仕組みである。

現実世界の手書き署名と同様に、「この文書は確かに本人が作成した」ということを第三者が検証できる。ただし手書き署名とは異なり、デジタル署名は署名対象のデータに依存するため、他の文書にコピーして流用することはできない。

### デジタル署名の仕組み

デジタル署名は以下の3つの処理から構成される。

```
// 1. 鍵生成: 署名者が公開鍵と秘密鍵のペアを生成
function GenerateKeyPair():
    (publicKey, privateKey) = KeyGen()
    // publicKey を公開、privateKey を秘密に保持
    return (publicKey, privateKey)

// 2. 署名: 署名者が秘密鍵でメッセージに署名
function Sign(message, privateKey):
    hash = SHA256(message)           // メッセージのハッシュ値を計算
    signature = SignWithKey(hash, privateKey)  // ハッシュ値に対して署名
    return signature

// 3. 検証: 検証者が公開鍵で署名を検証
function Verify(message, signature, publicKey):
    hash = SHA256(message)           // メッセージのハッシュ値を再計算
    isValid = VerifyWithKey(hash, signature, publicKey)
    return isValid                   // true or false
```

重要な点は、署名対象はメッセージそのものではなく、メッセージの**ハッシュ値**であるということだ。これには2つの理由がある。

1. **効率性**: 公開鍵暗号の演算は遅いため、固定長のハッシュ値に対して署名することで処理を高速化する
2. **サイズの制約**: RSA では署名できるデータのサイズが鍵長以下に制限されるため、ハッシュ値を介することで任意のサイズのメッセージに署名できる

### デジタル署名の検証フロー

```mermaid
flowchart TB
    subgraph 署名者
        M1[メッセージ] --> H1[SHA-256でハッシュ化]
        H1 --> HASH1[ハッシュ値]
        HASH1 --> SIGN[秘密鍵で署名]
        SK[秘密鍵] --> SIGN
        SIGN --> SIG[署名]
    end

    M1 -.->|メッセージ送信| M2
    SIG -.->|署名送信| SIG2

    subgraph 検証者
        M2[受信メッセージ] --> H2[SHA-256でハッシュ化]
        H2 --> HASH2[ハッシュ値]
        SIG2[受信した署名] --> VERIFY[公開鍵で署名を検証]
        PK[公開鍵] --> VERIFY
        HASH2 --> VERIFY
        VERIFY --> RESULT{一致?}
        RESULT -->|Yes| VALID[署名は有効:<br/>改ざんなし・本人の署名]
        RESULT -->|No| INVALID[署名は無効:<br/>改ざんまたは偽造]
    end
```

### MAC との違い

デジタル署名と MAC はどちらもメッセージの完全性と認証を提供するが、重要な違いがある。

| 性質 | MAC（HMAC など） | デジタル署名 |
|---|---|---|
| 使用する鍵 | 共通の秘密鍵 | 公開鍵と秘密鍵のペア |
| 検証できる人 | 秘密鍵を共有している人のみ | 公開鍵を持つ誰でも |
| 否認防止 | なし（秘密鍵は共有されているため、送信者・受信者どちらも生成可能） | あり（秘密鍵は署名者のみが保持） |
| 処理速度 | 高速 | 低速 |

否認防止が不要で、通信する2者間の完全性・認証のみが必要な場合は、処理が高速な MAC が適している。否認防止が必要な場合や、第三者による検証が必要な場合はデジタル署名を使う。

---

## 19.7 公開鍵基盤（PKI）

ここまでの議論では、「公開鍵が本当にその人のものである」ということを暗黙に仮定していた。しかし現実には、攻撃者が自分の公開鍵を他人のものと偽って配布する可能性がある。公開鍵の正当性をどのように保証するかという問題を解決するのが、**公開鍵基盤**（Public Key Infrastructure, PKI）である。

### 19.7.1 デジタル証明書

**デジタル証明書**（digital certificate）は、公開鍵とその所有者の情報を結びつけ、信頼できる第三者がその結びつきを保証するデータ構造である。最も広く使われている形式は **X.509** 証明書であり、以下の情報を含む。

- **サブジェクト（Subject）**: 証明書の所有者の情報（ドメイン名、組織名など）
- **公開鍵**: 所有者の公開鍵
- **発行者（Issuer）**: 証明書を発行した認証局の情報
- **有効期間**: 証明書の有効開始日と有効終了日
- **シリアル番号**: 証明書を一意に識別する番号
- **署名アルゴリズム**: 発行者が署名に使用したアルゴリズム
- **発行者の署名**: 上記のすべての情報に対する、発行者（認証局）による**デジタル署名**

認証局のデジタル署名があることで、証明書の内容が改ざんされていないこと、および認証局がその公開鍵の所有者を確認したことが保証される。

### 19.7.2 認証局（CA）

**認証局**（Certificate Authority, CA）は、デジタル証明書を発行する信頼された第三者機関である。認証局は以下の役割を担う。

- **身元の確認**: 証明書の申請者が本当にそのドメインの所有者であるか（あるいは組織の実在性など）を確認する
- **証明書の発行**: 確認後、申請者の公開鍵に対してデジタル署名を付与した証明書を発行する
- **証明書の失効管理**: 秘密鍵の漏洩などの理由で証明書を無効にする必要がある場合、**証明書失効リスト**（CRL）や **OCSP**（Online Certificate Status Protocol）を通じて失効情報を公開する

### 19.7.3 証明書チェーン

実際の PKI では、認証局は階層構造を形成する。この階層を**証明書チェーン**（certificate chain）と呼ぶ。

```mermaid
flowchart TB
    ROOT[ルート認証局<br/>Root CA<br/>自己署名証明書]
    ROOT -->|署名| INT[中間認証局<br/>Intermediate CA<br/>ルートCAが署名した証明書]
    INT -->|署名| LEAF[エンドエンティティ証明書<br/>End-Entity Certificate<br/>中間CAが署名した証明書<br/>例: www.example.com]

    style ROOT fill:#1b4332,color:#fff
    style INT fill:#2d6a4f,color:#fff
    style LEAF fill:#40916c,color:#fff
```

- **ルート認証局（Root CA）**: 証明書チェーンの最上位に位置する。ルート CA の証明書は自分自身の秘密鍵で署名された**自己署名証明書**（self-signed certificate）である。ルート CA の証明書は、OS やブラウザに「トラストストア」（trust store）として事前にインストールされている
- **中間認証局（Intermediate CA）**: ルート CA から証明書を発行されたCAであり、エンドエンティティ（サーバーなど）に対して証明書を発行する。中間 CA が存在する理由は、ルート CA の秘密鍵をオフラインで厳重に管理するためである。ルート CA は中間 CA の証明書を発行するときだけ使い、日常的な証明書発行は中間 CA が行う
- **エンドエンティティ証明書**: 実際の Web サーバーなどに発行される証明書。ブラウザが HTTPS サイトに接続する際に受け取るのはこの証明書である

### 19.7.4 証明書の検証

ブラウザが HTTPS サイトに接続するとき、以下の手順で証明書チェーンを検証する。

```
function VerifyCertificateChain(serverCert, intermediateCerts, trustStore):
    currentCert = serverCert

    // チェーンを辿って検証
    while true:
        // 1. 有効期間の確認
        if currentDate < currentCert.notBefore OR currentDate > currentCert.notAfter:
            return INVALID("証明書の有効期限外")

        // 2. 失効していないか確認（CRL または OCSP）
        if IsRevoked(currentCert):
            return INVALID("証明書は失効済み")

        // 3. 発行者を特定
        issuer = FindIssuer(currentCert, intermediateCerts, trustStore)

        if issuer is in trustStore:
            // トラストアンカーに到達：チェーンの検証完了
            if VerifySignature(currentCert, issuer.publicKey):
                return VALID
            else:
                return INVALID("署名の検証に失敗")

        if issuer is not found:
            return INVALID("信頼チェーンが構築できない")

        // 4. 発行者の署名を検証
        if NOT VerifySignature(currentCert, issuer.publicKey):
            return INVALID("署名の検証に失敗")

        // 5. チェーンを1段上へ
        currentCert = issuer

    // ここに到達することはない
```

### 19.7.5 PKI の課題と発展

PKI は広く機能しているが、いくつかの課題がある。

**CA の信頼問題**: トラストストアに含まれるすべての CA を信頼する「全か無か」のモデルであるため、1つの CA が侵害されるとシステム全体の信頼が揺らぐ。実際に、2011年の DigiNotar 事件では、攻撃者が不正な証明書を発行し、google.com になりすますことに成功した。

**Certificate Transparency（CT）**: CA の信頼問題に対する対策の一つで、発行されたすべての証明書を公開ログに記録し、不正な証明書の発行を検知可能にする仕組みである（RFC 6962）。現在の主要ブラウザは CT ログへの登録を証明書の要件としている。

**Let's Encrypt**: 2016年に正式運用が開始された無料の認証局であり、ACME プロトコル（RFC 8555）によるドメイン認証の自動化を実現した。証明書の発行・更新を自動化することで、HTTPS の普及に大きく貢献している。

---

## 19.8 暗号技術の組み合わせ: TLS の例

ここまで個別に解説した暗号技術が、実際にどのように組み合わされているかを TLS 1.3（RFC 8446）を例に示す。TLS はインターネット上の安全な通信を支える最も重要なプロトコルの一つであり、HTTPS の基盤である（TLS の通信フロー全体については第20章で詳しく扱う）。

TLS 1.3 のハンドシェイクにおける暗号技術の使われ方を簡略化して示す。

1. **鍵交換（ECDHE）**: クライアントとサーバーが楕円曲線 Diffie-Hellman 鍵交換を行い、共通秘密を確立する。前方秘匿性が保証される
2. **サーバー認証（デジタル署名 + PKI）**: サーバーは自身の証明書をクライアントに提示する。クライアントは証明書チェーンを検証し、サーバーの公開鍵が正当であることを確認する。サーバーはハンドシェイクのトランスクリプト（通信記録のハッシュ）に対してデジタル署名を付与し、秘密鍵の所有を証明する
3. **鍵導出（HKDF）**: 共通秘密から、HMAC ベースの鍵導出関数（HKDF, RFC 5869）を用いて、暗号化や MAC に使う複数の鍵を導出する
4. **データの暗号化（AES-GCM など）**: 導出した鍵を使い、AEAD（AES-128-GCM、AES-256-GCM、ChaCha20-Poly1305 など）でアプリケーションデータを暗号化・認証する

このように、単一の暗号アルゴリズムだけでは安全な通信は実現できず、複数の暗号技術を適切に組み合わせることで、機密性・完全性・認証・前方秘匿性のすべてを達成している。

---

## まとめ

- **暗号技術の4つの目的**: 機密性（データを秘匿する）、完全性（改ざんを検知する）、認証（通信相手を確認する）、否認防止（送信の事実を否認させない）
- **共通鍵暗号**: 暗号化と復号に同じ鍵を使う方式。AES が事実上の標準であり、暗号利用モードとして GCM などの AEAD モードを使うべきである。ECB は使ってはならない
- **公開鍵暗号**: 暗号化と復号に異なる鍵のペアを使う方式。RSA は素因数分解の困難性、ECC は楕円曲線離散対数問題の困難性に基づく。ECC は RSA より短い鍵長で同等の安全性を実現できる
- **Diffie-Hellman 鍵交換**: 安全でない通信路上で共通秘密を確立するプロトコル。ECDHE は前方秘匿性を提供する
- **暗号学的ハッシュ関数**: 原像攻撃耐性、第二原像攻撃耐性、衝突耐性の3つの性質が必要。SHA-256 が現在の標準。MD5 と SHA-1 は安全ではない
- **HMAC**: ハッシュ関数と秘密鍵を組み合わせてメッセージの完全性と認証を保証する。単純なハッシュでは認証にならない
- **デジタル署名**: 秘密鍵で署名し公開鍵で検証する。MAC とは異なり否認防止を提供し、第三者が検証できる
- **PKI**: 認証局（CA）が証明書を発行し、公開鍵の正当性を保証する階層的な信頼の仕組み。証明書チェーンにより、ルート CA から末端の証明書まで信頼を連鎖させる
- **実際のプロトコル（TLS 1.3）**: 鍵交換、デジタル署名、PKI、AEAD などの暗号技術を組み合わせて、安全な通信を実現している
