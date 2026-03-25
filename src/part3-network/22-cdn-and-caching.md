# 第22章: CDNとキャッシュ戦略

## この章で学ぶこと

Webコンテンツを高速かつ効率的にユーザへ届けるための仕組みである**CDN**（Content Delivery Network）と、ネットワーク通信の負荷を削減する**キャッシュ戦略**について学ぶ。CDNの物理的・論理的なアーキテクチャ、ルーティングの仕組み、HTTPキャッシュの制御方法、そしてキャッシュの無効化手法を理解し、実際のシステム設計でこれらを正しく使い分けられるようになることを目指す。

---

## 22.1 CDNとは何か

CDN（Content Delivery Network）は、世界各地に分散配置されたサーバ群を利用して、ユーザに地理的に近い場所からコンテンツを配信する仕組みである。CDNを使わない場合、たとえば東京にあるオリジンサーバに対してニューヨークのユーザがアクセスすると、リクエストとレスポンスは太平洋を横断する必要があり、物理的な距離に起因するレイテンシが発生する。光ファイバー中の光の速度は約 200,000 km/s であり、東京-ニューヨーク間（約 10,800 km）の片道伝搬遅延だけで約 54 ms、往復で約 108 ms かかる。これはネットワーク機器での処理遅延を含まない理論値であり、実際にはさらに大きくなる。

CDNは、この物理的な距離による遅延を短縮することを主目的として設計されている。

### CDNの基本構成要素

CDNは以下の3つの主要コンポーネントで構成される。

**オリジンサーバ（Origin Server）**: コンテンツの原本を保持するサーバ。CDNはオリジンサーバの「前段」に位置し、オリジンへのリクエストを代理で処理する。オリジンサーバは1箇所（または少数のリージョン）に配置されるのが一般的である。

**エッジサーバ（Edge Server）**: ユーザに最も近い位置に配置されるキャッシュサーバ。オリジンから取得したコンテンツのコピーを保持し、以降の同一リクエストに対してキャッシュから直接応答する。CDNプロバイダによっては数百から数千箇所にエッジサーバが配置されている。

**POP（Point of Presence）**: エッジサーバが物理的に設置されているデータセンター拠点のこと。1つのPOPには通常、複数のエッジサーバが配置される。POPはISP（Internet Service Provider）のネットワークとの接続点に設置されることが多く、ユーザからのネットワークホップ数を最小化する。

```mermaid
graph TB
    subgraph "POP: 東京"
        E1["エッジサーバ 1"]
        E2["エッジサーバ 2"]
    end
    subgraph "POP: ロンドン"
        E3["エッジサーバ 3"]
        E4["エッジサーバ 4"]
    end
    subgraph "POP: ニューヨーク"
        E5["エッジサーバ 5"]
        E6["エッジサーバ 6"]
    end

    U1["ユーザ（日本）"] --> E1
    U2["ユーザ（欧州）"] --> E3
    U3["ユーザ（北米）"] --> E5

    E1 --> O["オリジンサーバ"]
    E3 --> O
    E5 --> O

    style O fill:#d62828,color:#fff
    style E1 fill:#2d6a4f,color:#fff
    style E2 fill:#2d6a4f,color:#fff
    style E3 fill:#2d6a4f,color:#fff
    style E4 fill:#2d6a4f,color:#fff
    style E5 fill:#2d6a4f,color:#fff
    style E6 fill:#2d6a4f,color:#fff
```

### CDNが提供する価値

CDNの導入によって得られる効果は、レイテンシの短縮だけではない。

**レイテンシの短縮**: ユーザに地理的に近いエッジサーバからコンテンツを配信することで、ネットワークの往復時間（RTT: Round-Trip Time）を削減する。

**オリジンサーバの負荷軽減**: キャッシュヒットしたリクエストはエッジサーバで処理されるため、オリジンサーバへのトラフィックが大幅に減少する。

**可用性の向上**: オリジンサーバに障害が発生しても、エッジサーバのキャッシュからコンテンツを提供し続けられる場合がある（staleコンテンツの配信）。

**DDoS攻撃の緩和**: CDNの分散されたインフラが大量のトラフィックを吸収できるため、オリジンサーバが直接攻撃を受けにくくなる。

---

## 22.2 CDNのルーティング

CDNが機能するためには、ユーザのリクエストを最適なエッジサーバへ誘導する仕組みが必要である。主に2つのルーティング方式が使われている。

### DNSベースのルーティング

最も広く使われているルーティング方式である。CDNのドメイン名に対するDNSクエリに対して、ユーザの地理的位置やネットワーク状況に応じて異なるエッジサーバのIPアドレスを返す。

具体的な仕組みは以下の通りである。

1. ユーザが `www.example.com` にアクセスする
2. `www.example.com` のDNSレコードは、CDNプロバイダのドメイン（例: `www.example.com.cdn.provider.net`）へのCNAMEレコードとして設定されている
3. CDNプロバイダの権威DNSサーバが、リクエスト元のDNSリゾルバのIPアドレスをもとにユーザのおおよその位置を推定する
4. 最も近い（または最も負荷の低い）POPのエッジサーバのIPアドレスを応答として返す

```mermaid
sequenceDiagram
    participant User as ユーザ
    participant Resolver as DNSリゾルバ
    participant Auth as CDN権威DNS
    participant Edge as エッジサーバ
    participant Origin as オリジン

    User->>Resolver: www.example.com の名前解決
    Resolver->>Auth: www.example.com.cdn.provider.net を問い合わせ
    Note over Auth: リゾルバのIPから<br/>ユーザの位置を推定
    Auth->>Resolver: 最寄りエッジのIP（例: 203.0.113.10）
    Resolver->>User: 203.0.113.10
    User->>Edge: HTTPリクエスト
    Edge->>User: キャッシュヒット時はここで応答
    Edge->>Origin: キャッシュミス時のみオリジンに転送
    Origin->>Edge: レスポンス
    Edge->>User: レスポンス
```

DNSベースのルーティングには注意すべき制約がある。CDNの権威DNSサーバが見るのはユーザ自身のIPアドレスではなく、**DNSリゾルバのIPアドレス**である。ユーザが地理的に遠いDNSリゾルバを使用している場合、最適でないエッジサーバに誘導される可能性がある。この問題を緩和するために、EDNS Client Subnet（ECS、RFC 7871）という拡張が策定されている。ECSを使うと、DNSリゾルバがクエリにユーザのIPアドレスのサブネット情報を付加できるため、CDNの権威DNSサーバがユーザの実際の位置をより正確に推定できる。

### Anycastルーティング

Anycastは、**複数の異なる物理的な場所にあるサーバに同一のIPアドレスを割り当てる**ルーティング手法である。ネットワーク層（BGP: Border Gateway Protocol）のルーティングにより、パケットは自動的にネットワーク的に最も近いサーバに到達する。

通常のユニキャスト通信では、1つのIPアドレスは1つの物理的なネットワークインターフェースに対応する。Anycastでは同じIPアドレスを世界中の複数のPOPで広告（announce）し、BGPのルーティングテーブルの更新によって各ネットワークからのトラフィックが最寄りのPOPに自動的に振り分けられる。

Anycastの利点は以下の通りである。

- DNSの解決を待たずにネットワーク層で最適なルーティングが行われる
- DDoS攻撃のトラフィックが自動的に分散される
- BGPの収束によるフェイルオーバーが自動で行われる

一方、Anycastの制約としては、BGPのルーティングテーブルの更新には時間がかかる（秒〜分単位）ため、リアルタイムな負荷分散には向かない点がある。また、TCP通信においてはBGPの経路変更が発生するとコネクションが別のサーバに到達してしまい、既存のTCPセッションが切断される可能性がある。ただし、現代のCDNプロバイダはこの問題に対処するための技術（例: ECMP - Equal-Cost Multi-Path routingの安定化）を実装している。

### 実際のCDNにおけるルーティング

多くのCDNプロバイダは、DNSベースのルーティングとAnycastを組み合わせて使用している。たとえば、DNS解決にはAnycastを使い（権威DNSサーバ自体をAnycast化）、コンテンツ配信にはDNSベースのルーティングでエッジサーバを選択するといった構成がある。また、一部のCDNはHTTPレイヤーでのリダイレクト（302応答）やHTTP/2のALTSVC（Alternative Services）を補助的に使用して、より細かいルーティング制御を行う。

---

## 22.3 エッジキャッシュの動作

エッジサーバの中核的な機能はキャッシュである。ここでは、エッジサーバがリクエストを受けたときの具体的な動作を詳しく見ていく。

### キャッシュヒットとキャッシュミス

エッジサーバがリクエストを受信すると、まず自身のキャッシュストレージに該当するコンテンツが存在するかを確認する。

**キャッシュヒット（Cache Hit）**: 要求されたコンテンツがキャッシュに存在し、かつ有効期限内である場合。エッジサーバはオリジンサーバに問い合わせることなく、キャッシュされたコンテンツをユーザに直接返す。

**キャッシュミス（Cache Miss）**: 要求されたコンテンツがキャッシュに存在しない、または有効期限が切れている場合。エッジサーバはオリジンサーバにリクエストを転送し、受け取ったレスポンスをユーザに返すと同時にキャッシュに保存する。

CDNの性能指標として**キャッシュヒット率**（Cache Hit Ratio）がよく用いられる。これはエッジサーバで処理されたリクエストのうち、キャッシュヒットした割合である。一般的に、静的コンテンツ（画像、CSS、JavaScriptファイルなど）を中心に配信するサイトでは90%以上のキャッシュヒット率を達成できることが多い。

```mermaid
flowchart TD
    A["リクエスト受信"] --> B{"キャッシュに<br/>コンテンツが存在するか？"}
    B -->|存在しない| C["キャッシュミス"]
    C --> D["オリジンサーバに<br/>リクエストを転送"]
    D --> E["レスポンスを受信"]
    E --> F{"レスポンスは<br/>キャッシュ可能か？"}
    F -->|可能| G["キャッシュに保存"]
    F -->|不可| H["キャッシュに保存しない"]
    G --> I["ユーザにレスポンスを返す"]
    H --> I
    B -->|存在する| J{"有効期限内か？"}
    J -->|期限内| K["キャッシュヒット"]
    K --> I
    J -->|期限切れ| L["条件付きリクエストで<br/>オリジンに検証"]
    L --> M{"304 Not Modified?"}
    M -->|304| N["キャッシュの有効期限を更新"]
    N --> I
    M -->|200| O["新しいコンテンツで<br/>キャッシュを更新"]
    O --> I

    style K fill:#2d6a4f,color:#fff
    style C fill:#e76f51,color:#fff
```

### キャッシュキー

エッジサーバがキャッシュを検索する際に使用する識別子を**キャッシュキー**と呼ぶ。デフォルトでは、リクエストのURLがキャッシュキーとして使われる。ただし、以下の要素がキャッシュキーに含められることがある。

- **ホスト名 + パス + クエリ文字列**: 基本的なキャッシュキー
- **Varyヘッダで指定されたリクエストヘッダの値**: たとえば `Vary: Accept-Encoding` が設定されている場合、`Accept-Encoding: gzip` のリクエストと `Accept-Encoding: br` のリクエストは別々のキャッシュエントリとして扱われる
- **Cookie や認証情報**: CDNの設定によっては、特定のCookieの値をキャッシュキーに含めることがある

`Vary` ヘッダの使い方には注意が必要である。`Vary: User-Agent` のように値のバリエーションが非常に多いヘッダをキャッシュキーに含めると、事実上キャッシュが機能しなくなる。ユーザエージェント文字列は無数のバリエーションがあるため、キャッシュヒット率が極端に低下するためだ。

### キャッシュの階層構造

大規模なCDNでは、エッジサーバとオリジンサーバの間に**ミッドティアキャッシュ**（Mid-Tier Cache、シールドサーバとも呼ばれる）を配置することがある。

```mermaid
graph TB
    U1["ユーザ"] --> E1["エッジサーバ<br/>（東京POP）"]
    U2["ユーザ"] --> E2["エッジサーバ<br/>（大阪POP）"]
    E1 --> M1["ミッドティアキャッシュ<br/>（アジア太平洋）"]
    E2 --> M1
    U3["ユーザ"] --> E3["エッジサーバ<br/>（ロンドンPOP）"]
    U4["ユーザ"] --> E4["エッジサーバ<br/>（フランクフルトPOP）"]
    E3 --> M2["ミッドティアキャッシュ<br/>（欧州）"]
    E4 --> M2
    M1 --> O["オリジンサーバ"]
    M2 --> O

    style O fill:#d62828,color:#fff
    style M1 fill:#f4a261,color:#fff
    style M2 fill:#f4a261,color:#fff
    style E1 fill:#2d6a4f,color:#fff
    style E2 fill:#2d6a4f,color:#fff
    style E3 fill:#2d6a4f,color:#fff
    style E4 fill:#2d6a4f,color:#fff
```

この階層構造の目的は以下の通りである。

- **オリジンへのリクエスト数をさらに削減する**: 同一リージョン内の複数エッジサーバが同じコンテンツのキャッシュミスを起こしても、ミッドティアキャッシュにヒットすればオリジンにはリクエストが到達しない
- **Thundering Herd問題の緩和**: 人気コンテンツのキャッシュが一斉に期限切れになった場合、ミッドティアキャッシュが1つのリクエストにまとめて（request collapsing / request coalescing）オリジンに転送できる

### Request Collapsing

キャッシュミスが発生した際に、同じコンテンツに対する複数の同時リクエストを1つにまとめてオリジンに転送する手法を**Request Collapsing**（またはRequest Coalescing）と呼ぶ。

たとえば、人気のある画像ファイルのキャッシュが期限切れになり、100人のユーザがほぼ同時にリクエストした場合、Request Collapsingなしでは100回のオリジンへのリクエストが発生する。Request Collapsingを有効にすると、最初の1リクエストだけがオリジンに転送され、残りの99リクエストはオリジンからのレスポンスを待って、同じレスポンスが返される。

---

## 22.4 HTTPキャッシュの制御

CDNのキャッシュ動作は、HTTPの仕様に基づいて制御される。ここではHTTPキャッシュの制御メカニズムを詳細に解説する。キャッシュの仕様はRFC 9111（HTTP Caching、2022年）で定義されている。以前のHTTP/1.1仕様であるRFC 7234を置き換えるものである。

### Cache-Controlヘッダ

`Cache-Control` ヘッダは、HTTPキャッシュの動作を制御する最も重要なヘッダである。レスポンスヘッダとして使用される場合の主要なディレクティブを解説する。

#### max-age

キャッシュがレスポンスを「新鮮（fresh）」とみなせる最大秒数を指定する。

```
Cache-Control: max-age=3600
```

この例では、レスポンスが生成されてから3600秒（1時間）の間、キャッシュはオリジンに再検証することなくこのレスポンスを使用できる。

厳密には、「新鮮さ」はレスポンスの `Age` ヘッダ（CDNがキャッシュしてからの経過秒数を示す）も考慮して判定される。クライアントが受け取ったレスポンスの残り有効期間は `max-age - Age` で計算できる。

#### s-maxage

共有キャッシュ（CDNやプロキシサーバなど、複数のユーザで共有されるキャッシュ）に対してのみ適用される `max-age` である。`s-maxage` が存在する場合、共有キャッシュは `max-age` ではなく `s-maxage` の値を使用する。プライベートキャッシュ（ブラウザのキャッシュ）は `s-maxage` を無視する。

```
Cache-Control: max-age=60, s-maxage=3600
```

この設定は「ブラウザキャッシュは60秒、CDNキャッシュは3600秒」という意味になる。CDNには長時間キャッシュさせつつ、ブラウザには短時間で再検証させたい場合に有用である。

#### no-cache

`no-cache` は「キャッシュするな」という意味ではない。これは、「キャッシュに保存してもよいが、使用する前に必ずオリジンサーバに再検証（revalidation）しなければならない」という意味である。

```
Cache-Control: no-cache
```

名前が紛らわしいが、RFC 9111 の仕様上、`no-cache` はキャッシュストレージへの保存を禁止しない。保存されたキャッシュを使用する際に、毎回オリジンに条件付きリクエスト（後述）を送信して、コンテンツが変更されていないことを確認する必要があるという意味である。

#### no-store

こちらが「キャッシュに保存するな」という意味のディレクティブである。キャッシュはレスポンスをいかなる形でも保存してはならない。

```
Cache-Control: no-store
```

ユーザの個人情報や機密データを含むレスポンスに使用する。ただし、`no-store` を指定しても中間のプロキシやCDNが必ずしも厳密に従う保証はないため、機密性の高いデータには `no-store` に加えて `private` も併用し、さらにTLS（HTTPS）で通信を暗号化することが推奨される。

#### public

レスポンスが共有キャッシュに保存されてもよいことを明示する。

```
Cache-Control: public, max-age=86400
```

通常、`Authorization` ヘッダを含むリクエストに対するレスポンスは共有キャッシュに保存されないが、`public` を指定するとこの制限を上書きして共有キャッシュへの保存を許可する。ただし、認証が必要なリソースに `public` を指定する場合は、他のユーザに認証済みコンテンツが漏洩しないか慎重に検討する必要がある。

#### private

レスポンスが特定のユーザ向けであり、共有キャッシュ（CDNやプロキシ）には保存してはならないことを示す。ブラウザのプライベートキャッシュには保存できる。

```
Cache-Control: private, max-age=600
```

ユーザのダッシュボード画面のHTMLなど、ユーザ固有のコンテンツに使用する。CDNにキャッシュされると、あるユーザのコンテンツが別のユーザに配信されるリスクがあるため、ユーザ固有のレスポンスには必ず `private` を指定すべきである。

#### ディレクティブの組み合わせ

以下に代表的な組み合わせとその用途を示す。

| Cache-Control 値 | 用途 |
|---|---|
| `public, max-age=31536000, immutable` | 永続的に変更されない静的アセット（フィンガープリント付きCSS/JSファイルなど） |
| `public, s-maxage=3600, max-age=60` | CDNで1時間キャッシュ、ブラウザでは1分でrevalidation |
| `no-cache` | 常に再検証が必要だが、304応答で帯域を節約したいリソース |
| `private, max-age=600` | ユーザ固有のコンテンツ（CDNにはキャッシュさせない） |
| `no-store` | 機密データ（一切キャッシュに保存させない） |

`immutable` ディレクティブは、リソースが有効期限内に変更されないことをキャッシュに通知する。これにより、ブラウザがページリロード時に行う不要な条件付きリクエストを抑制できる。RFC 8246 で定義されている。

---

## 22.5 ETagと条件付きリクエスト

キャッシュの有効期限が切れた場合でも、コンテンツが実際には変更されていないことがある。その場合、コンテンツ全体を再度転送するのは帯域の無駄である。HTTPの**条件付きリクエスト**（conditional request）は、この問題を解決する仕組みである。

### ETag（Entity Tag）

ETagは、レスポンスの特定のバージョンを識別する不透明な文字列である。オリジンサーバがレスポンスに `ETag` ヘッダを付加して返す。

```
HTTP/1.1 200 OK
Content-Type: text/html
ETag: "a1b2c3d4e5f6"
Cache-Control: max-age=3600

<!DOCTYPE html>...
```

ETagの値はサーバが自由に決定できる。一般的には、コンテンツのハッシュ値（例: SHA-256の先頭数バイト）やファイルの最終更新タイムスタンプとサイズの組み合わせなどが使われる。

ETagには**強いETag**と**弱いETag**の2種類がある。

- **強いETag**: `"a1b2c3d4e5f6"` のように通常の文字列で表す。バイト単位でコンテンツが完全に一致することを保証する
- **弱いETag**: `W/"a1b2c3d4e5f6"` のように `W/` プレフィックスを付ける。コンテンツが「意味的に等価」であることを示す。たとえば、空白文字の違いや日付フォーマットの違いなど、機能的には同一とみなせる場合に使う

### If-None-Match による条件付きリクエスト

キャッシュの有効期限が切れた後、クライアント（またはエッジサーバ）は、キャッシュされているレスポンスのETagを `If-None-Match` ヘッダに含めてリクエストを送信する。

```
GET /page.html HTTP/1.1
Host: www.example.com
If-None-Match: "a1b2c3d4e5f6"
```

サーバ側でコンテンツが変更されていなければ、ボディなしの **304 Not Modified** レスポンスを返す。これにより、コンテンツ全体の再送信を回避できる。

```
HTTP/1.1 304 Not Modified
ETag: "a1b2c3d4e5f6"
Cache-Control: max-age=3600
```

コンテンツが変更されていれば、新しいETagとともに **200 OK** と完全なレスポンスボディを返す。

### If-Modified-Since による条件付きリクエスト

ETagの代わりに、コンテンツの最終更新日時を使って条件付きリクエストを行うこともできる。サーバが `Last-Modified` ヘッダを返している場合に使用できる。

```
GET /page.html HTTP/1.1
Host: www.example.com
If-Modified-Since: Wed, 25 Mar 2026 10:00:00 GMT
```

サーバは、リソースの最終更新日時が `If-Modified-Since` の値よりも新しければ 200 OK を、そうでなければ 304 Not Modified を返す。

ETagと `Last-Modified` の両方が利用可能な場合、ETagの方が精度が高い。`Last-Modified` は秒単位の精度しかなく、1秒以内に複数回更新されたファイルを区別できない。また、ファイルの内容が変わらずにタイムスタンプだけが変わるケース（ビルドの再実行など）にも対応できない。RFC 9110 では、`If-None-Match` と `If-Modified-Since` が両方存在する場合、サーバは `If-None-Match` を優先して評価しなければならないと規定している。

### 条件付きリクエストのフロー

```mermaid
sequenceDiagram
    participant Client as クライアント
    participant Edge as エッジサーバ
    participant Origin as オリジン

    Note over Client,Edge: 初回リクエスト
    Client->>Edge: GET /style.css
    Edge->>Origin: GET /style.css
    Origin->>Edge: 200 OK, ETag: "abc123", max-age=3600
    Edge->>Client: 200 OK, ETag: "abc123"
    Note over Edge: キャッシュに保存

    Note over Client,Edge: 3600秒後（キャッシュ期限切れ）
    Client->>Edge: GET /style.css
    Note over Edge: キャッシュ期限切れ → 再検証
    Edge->>Origin: GET /style.css<br/>If-None-Match: "abc123"
    Origin->>Edge: 304 Not Modified
    Note over Edge: キャッシュの有効期限を更新
    Edge->>Client: 200 OK, ETag: "abc123"（キャッシュから）

    Note over Client,Edge: さらに3600秒後（コンテンツ変更済み）
    Client->>Edge: GET /style.css
    Edge->>Origin: GET /style.css<br/>If-None-Match: "abc123"
    Origin->>Edge: 200 OK, ETag: "def456", 新しいボディ
    Note over Edge: キャッシュを新しいコンテンツで更新
    Edge->>Client: 200 OK, ETag: "def456"
```

---

## 22.6 キャッシュ無効化

> "There are only two hard things in Computer Science: cache invalidation and naming things."
> -- Phil Karlton

キャッシュされたコンテンツをTTL（Time To Live、つまり `max-age`）の期限前に更新する必要が生じることがある。これを**キャッシュ無効化**（cache invalidation）と呼ぶ。キャッシュ無効化は分散システムにおける難問の一つであり、いくつかの異なるアプローチがある。

### パージ（Purge）

CDNプロバイダが提供するAPIを使って、特定のURLまたはURLパターンのキャッシュを明示的に削除する方法。

```
// 擬似コード: CDNのパージAPIの呼び出し
function purgeCache(urls):
    for url in urls:
        // CDNプロバイダのAPIに対してパージリクエストを送信
        sendPurgeRequest(cdn_api_endpoint, url)
```

パージの課題は以下の通りである。

- **伝搬遅延**: 数百〜数千のPOPすべてにパージが伝搬するまでに時間がかかる（通常は数秒〜数十秒だが、保証はされない）
- **一貫性の欠如**: パージが伝搬している間、一部のPOPでは古いコンテンツが、別のPOPでは新しいコンテンツが配信される
- **パージの対象指定**: URLの完全一致、プレフィックス一致、サロゲートキーによる一致など、CDNプロバイダによって対応する方式が異なる

### バージョニング（URL Versioning）

URLにバージョン番号やビルド番号を含めることで、コンテンツの更新時に新しいURLを使用する方法。

```
// v1 のリソース
/api/v1/styles.css

// 更新後: v2 の新しいURL
/api/v2/styles.css
```

古いURLのキャッシュはそのまま残るが、新しいURLへのリクエストは別のキャッシュエントリとして扱われるため、必ずオリジンにリクエストが到達する。キャッシュの無効化をそもそも行わなくてよいという点で、最も確実な方法である。

### フィンガープリント（Content Hashing）

バージョニングの一種だが、ファイルの内容のハッシュ値をファイル名に埋め込む方法である。現代のフロントエンドのビルドツール（webpack、Vite、esbuildなど）が標準的にサポートしている。

```
// ファイルの内容からハッシュを計算し、ファイル名に含める
styles.a1b2c3d4.css
main.e5f6a7b8.js
logo.c9d0e1f2.png
```

この方式の利点は以下の通りである。

- **コンテンツが変更された場合のみURLが変わる**: 変更のないファイルは同じハッシュ、同じURLを維持するため、キャッシュが無駄に無効化されない
- **非常に長いmax-ageを設定できる**: ファイル名にハッシュが含まれているため、コンテンツの変更は必ず新しいURLになる。`Cache-Control: public, max-age=31536000, immutable`（1年）のような設定が安全に使える
- **デプロイとキャッシュの整合性**: 新しいHTMLが新しいハッシュ付きURLを参照するため、古いキャッシュと新しいキャッシュが混在する問題が発生しない

```
// 擬似コード: フィンガープリント付きファイル名の生成
function generateFingerprint(fileContent):
    hash = sha256(fileContent)
    shortHash = hash[0..7]  // 先頭8文字を使用
    return shortHash

function buildAsset(filePath):
    content = readFile(filePath)
    fingerprint = generateFingerprint(content)
    baseName = getFileNameWithoutExtension(filePath)
    extension = getFileExtension(filePath)
    // 例: "styles" + "." + "a1b2c3d4" + ".css"
    outputFileName = baseName + "." + fingerprint + "." + extension
    writeFile(outputFileName, content)
    return outputFileName
```

ただし、フィンガープリント方式にはHTMLファイル自体には適用しにくいという制約がある。HTMLファイルのURLは通常固定（例: `/index.html` や `/`）であり、ファイル名を変更するとブックマークや外部リンクが壊れてしまう。そのため、HTMLファイルには `no-cache` や短い `max-age` を設定し、HTMLから参照される静的アセット（CSS、JavaScript、画像など）にはフィンガープリントと長い `max-age` を設定するのが一般的なパターンである。

```mermaid
flowchart LR
    HTML["index.html<br/>Cache-Control: no-cache"] --> CSS["styles.a1b2c3d4.css<br/>Cache-Control: max-age=31536000"]
    HTML --> JS["main.e5f6a7b8.js<br/>Cache-Control: max-age=31536000"]
    HTML --> IMG["logo.c9d0e1f2.png<br/>Cache-Control: max-age=31536000"]

    style HTML fill:#f4a261,color:#fff
    style CSS fill:#2d6a4f,color:#fff
    style JS fill:#2d6a4f,color:#fff
    style IMG fill:#2d6a4f,color:#fff
```

### サロゲートキー（Surrogate Key / Cache Tag）

一部のCDNプロバイダ（Fastly、Cloudflareなど）は、レスポンスにタグを付与し、そのタグに基づいてキャッシュをパージする機能を提供している。

```
HTTP/1.1 200 OK
Content-Type: text/html
Surrogate-Key: product-123 category-electronics homepage
Cache-Control: public, s-maxage=86400
```

この例では、商品123のページに `product-123`、`category-electronics`、`homepage` の3つのタグが付与されている。商品123の情報が更新された場合、`product-123` タグでパージすることで、この商品に関連するすべてのキャッシュ（商品詳細ページ、カテゴリ一覧ページ、ホームページなど）を一括で無効化できる。

---

## 22.7 stale-while-revalidate パターン

`stale-while-revalidate` は、Cache-Controlヘッダのディレクティブの一つであり、キャッシュの有効期限が切れた直後にコンテンツの「鮮度」とレスポンス速度のバランスを取るための仕組みである。RFC 5861 で定義され、RFC 9111 にも取り込まれている。

### 基本的な動作

```
Cache-Control: max-age=600, stale-while-revalidate=300
```

この設定は以下のように動作する。

1. **0〜600秒**: キャッシュは新鮮（fresh）。キャッシュからそのまま応答する
2. **600〜900秒**: キャッシュは古い（stale）が、`stale-while-revalidate` の期間内。キャッシュから**即座に古いコンテンツを応答**しつつ、**バックグラウンドでオリジンに再検証リクエストを送信**する
3. **900秒以降**: `stale-while-revalidate` の期間も超過。通常のキャッシュミスとして扱い、オリジンからのレスポンスを待ってから応答する

```mermaid
flowchart TD
    A["リクエスト受信"] --> B{"キャッシュの経過時間は？"}
    B -->|"max-age 以内<br/>（例: 600秒以内）"| C["新鮮なキャッシュを返す"]
    B -->|"max-age 超過 かつ<br/>stale-while-revalidate 以内<br/>（例: 600〜900秒）"| D["古いキャッシュを<br/>即座に返す"]
    D --> E["バックグラウンドで<br/>オリジンに再検証"]
    E --> F["キャッシュを更新<br/>（次のリクエストに備える）"]
    B -->|"両方の期間を超過<br/>（例: 900秒超）"| G["オリジンに問い合わせ<br/>レスポンスを待って返す"]

    style C fill:#2d6a4f,color:#fff
    style D fill:#f4a261,color:#fff
    style G fill:#e76f51,color:#fff
```

### stale-while-revalidate の利点

このパターンの最大の利点は、**ユーザが感じるレイテンシを最小化しながら、コンテンツの更新頻度も維持できる**点にある。

キャッシュの有効期限が切れた直後のリクエストでも、ユーザにはキャッシュされたコンテンツが即座に返される。オリジンへの問い合わせはバックグラウンドで行われるため、ユーザはオリジンのレスポンスを待つ必要がない。一方で、バックグラウンドの再検証によりキャッシュは速やかに更新されるため、次のリクエストからは新しいコンテンツが配信される。

### stale-if-error

関連するディレクティブとして `stale-if-error` がある。

```
Cache-Control: max-age=600, stale-if-error=86400
```

これは、オリジンサーバがエラー（5xx応答やネットワーク障害）を返した場合に、`stale-if-error` で指定された期間内であれば古いキャッシュをユーザに返してもよいことを示す。オリジンの障害時にもコンテンツの配信を継続できるため、システムの可用性向上に寄与する。

---

## 22.8 キャッシュ戦略の設計指針

ここまでに解説したHTTPキャッシュの仕組みを組み合わせて、リソースの特性に応じた適切なキャッシュ戦略を設計する方法を示す。

### リソースの種類ごとのキャッシュ戦略

以下の擬似コードは、リソースの種類に基づいてCache-Controlヘッダを決定するロジックの一例である。

```
function determineCachePolicy(resource):
    if resource.containsSensitiveData:
        // 個人情報や認証トークンを含むレスポンス
        return "no-store"

    if resource.isUserSpecific:
        // ユーザ固有のコンテンツ（マイページ、設定画面など）
        return "private, no-cache"

    if resource.hasContentFingerprint:
        // フィンガープリント付きの静的アセット
        // コンテンツが変わればURLも変わるため、長期間のキャッシュが安全
        return "public, max-age=31536000, immutable"

    if resource.isStaticAsset:
        // フィンガープリントなしの静的アセット
        // 更新時にキャッシュが古い可能性があるため、中程度のTTL
        return "public, max-age=86400"

    if resource.isAPIResponse:
        // APIレスポンス（変更頻度が高い）
        return "public, s-maxage=60, stale-while-revalidate=300"

    if resource.isHTMLPage:
        // HTMLページ（参照するアセットのURLが変わる可能性がある）
        return "no-cache"

    // デフォルト
    return "public, max-age=300"
```

### キャッシュ判定のフローチャート

リソースに対するキャッシュ戦略を決定する際の判断フローを図示する。

```mermaid
flowchart TD
    A["リソースの<br/>キャッシュ戦略を決定"] --> B{"機密データを<br/>含むか？"}
    B -->|はい| C["no-store"]
    B -->|いいえ| D{"ユーザ固有の<br/>コンテンツか？"}
    D -->|はい| E["private, no-cache"]
    D -->|いいえ| F{"フィンガープリント<br/>付きか？"}
    F -->|はい| G["public,<br/>max-age=31536000,<br/>immutable"]
    F -->|いいえ| H{"変更頻度は？"}
    H -->|ほぼ変更なし| I["public,<br/>max-age=86400"]
    H -->|時々変更| J["public,<br/>s-maxage=3600,<br/>stale-while-revalidate=600"]
    H -->|頻繁に変更| K["no-cache<br/>（ETagで再検証）"]

    style C fill:#d62828,color:#fff
    style E fill:#e76f51,color:#fff
    style G fill:#2d6a4f,color:#fff
    style I fill:#40916c,color:#fff
    style J fill:#f4a261,color:#fff
    style K fill:#f4a261,color:#fff
```

---

## 22.9 実世界での応用例

### 静的サイトのCDN配信

静的サイトジェネレータで生成されたサイトをCDNから配信する場合、すべてのファイルがオリジンサーバのファイルシステム上に存在する静的ファイルである。この場合の典型的な構成は以下の通りである。

- HTMLファイル: `Cache-Control: no-cache` を設定。ブラウザは毎回ETagベースの再検証を行うが、304応答で帯域を節約できる
- CSS/JS/画像（フィンガープリント付き）: `Cache-Control: public, max-age=31536000, immutable` を設定。ファイル内容が変われば自動的にURLが変わるため、長期キャッシュが安全
- favicon、robots.txt: `Cache-Control: public, max-age=86400` のような中程度のTTLを設定

### 動的APIレスポンスのキャッシュ

APIレスポンスをCDNでキャッシュする場合は、より慎重な設計が必要である。

- 認証が不要な公開API: `Cache-Control: public, s-maxage=60, stale-while-revalidate=300` のようにCDNでの短いTTLと stale-while-revalidate を組み合わせる
- 認証が必要なAPI: `Cache-Control: private, no-cache` でCDNにはキャッシュさせず、ブラウザにのみETagベースの再検証を許可する
- クエリパラメータによって結果が変わるAPI: キャッシュキーにクエリ文字列を含める設定が必要。不要なクエリパラメータ（トラッキング用パラメータなど）はキャッシュキーから除外するようCDNを設定すると、キャッシュヒット率が向上する

### マルチCDN構成

大規模なサービスでは、可用性やパフォーマンスの向上を目的として複数のCDNプロバイダを併用する**マルチCDN**構成を採用することがある。DNSレベルでトラフィックを複数のCDNに振り分け、一方のCDNに障害が発生した場合には自動的にもう一方にフェイルオーバーする。マルチCDN構成では、キャッシュの無効化を複数のCDNに対して同時に行う必要があるため、運用の複雑さが増す点に注意が必要である。

---

## まとめ

- **CDN**は、世界中に分散配置されたエッジサーバを使って、ユーザに地理的に近い場所からコンテンツを配信する仕組みである。主要な構成要素はオリジンサーバ、エッジサーバ、POPの3つである
- CDNのルーティングには**DNSベースのルーティング**と**Anycast**があり、多くのCDNプロバイダはこれらを組み合わせて使用している
- エッジサーバのキャッシュ動作は**キャッシュヒット**と**キャッシュミス**に分けられ、キャッシュヒット率がCDNの性能指標となる。ミッドティアキャッシュやRequest Collapsingによってオリジンへの負荷をさらに削減できる
- **Cache-Controlヘッダ**はHTTPキャッシュの制御における最も重要な仕組みである。`max-age`、`s-maxage`、`no-cache`、`no-store`、`public`、`private` の各ディレクティブの正確な意味を理解することが、適切なキャッシュ戦略の設計に不可欠である
- **ETag**と**条件付きリクエスト**（`If-None-Match`、`If-Modified-Since`）により、キャッシュの再検証時にコンテンツ全体の再送信を回避できる
- キャッシュ無効化の方法として**パージ**、**バージョニング**、**フィンガープリント**がある。フィンガープリント方式は、コンテンツのハッシュ値をURLに埋め込むことで、キャッシュの無効化を不要にする最も堅牢なアプローチである
- **stale-while-revalidate** パターンにより、キャッシュの有効期限切れ直後でもユーザに古いコンテンツを即座に返しつつ、バックグラウンドでキャッシュを更新できる
- キャッシュ戦略は、リソースの特性（機密性、ユーザ固有性、変更頻度、フィンガープリントの有無）に応じて設計すべきである
