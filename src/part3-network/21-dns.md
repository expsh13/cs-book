# 第21章: DNS

## この章で学ぶこと

インターネット上の通信において、人間が覚えやすいドメイン名（例: `example.com`）を、コンピュータが通信に使うIPアドレス（例: `93.184.216.34`）に変換する仕組みである**DNS**（Domain Name System）について学ぶ。DNSの階層構造、名前解決の仕組み、主要なレコード種別、キャッシュの役割、そしてセキュリティ上の課題と対策を理解することを目指す。

---

## 21.1 DNSの役割

インターネット上の通信は、最終的にはIPアドレスを使って行われる。しかし、`93.184.216.34` のような数値の羅列を人間が記憶し、日常的に使うのは現実的ではない。DNSは、人間にとって意味のある文字列であるドメイン名を、コンピュータが理解できるIPアドレスに変換する**名前解決**（name resolution）を担うシステムである。

DNSはしばしば「インターネットの電話帳」に例えられる。電話帳で相手の名前から電話番号を引くように、DNSではドメイン名からIPアドレスを引く。ただし、この比喩は単純化しすぎている。実際のDNSは単一の電話帳ではなく、世界中に分散配置された階層的なデータベースであり、名前解決以外にもメールの配送先の指定やドメインの所有権の証明など、多様な役割を果たしている。

DNSの仕様は、RFC 1034（ドメイン名の概念と機能）およびRFC 1035（ドメイン名の実装と仕様）で定義されており、その後も多くのRFCによって拡張されている。

### DNSが解決する問題

DNSが存在しなかった初期のインターネット（ARPANET）では、`HOSTS.TXT` という単一のファイルにすべてのホスト名とIPアドレスの対応が記録されていた。このファイルはSRI-NIC（Stanford Research Institute's Network Information Center）が一元管理し、各ホストが定期的にダウンロードして利用していた。

この方式には明らかな限界があった。

- **スケーラビリティ**: ホスト数の増加に伴い、ファイルサイズが増大し、更新・配布のコストが膨大になる
- **名前の衝突**: 一元管理のため、同じ名前を使いたい組織間の調整が困難になる
- **一貫性**: ファイルの更新から配布までにタイムラグがあり、古い情報を参照し続けるホストが発生する

DNSは、これらの問題を**分散型の階層データベース**という設計で解決した。各組織が自分のドメインの情報を自分で管理し、問い合わせに応じてその情報を提供する仕組みにすることで、単一障害点を排除し、スケーラビリティを確保している。

---

## 21.2 ドメイン名の階層構造

DNSの最も重要な設計上の特徴は、ドメイン名が**木構造**（ツリー構造）をなしているという点である。この階層構造により、管理責任を分散させることが可能になっている。

### ドメイン名の構造

ドメイン名 `www.example.com` を例にとると、右から左に向かって階層が深くなる。

```
www.example.com.
 │    │      │  │
 │    │      │  └─ ルート（空文字列、通常は省略される）
 │    │      └──── TLD（トップレベルドメイン）
 │    └─────────── SLD（セカンドレベルドメイン）
 └──────────────── サブドメイン
```

厳密には、ドメイン名の末尾にはルートを表すドット（`.`）が存在する。つまり `www.example.com` の完全修飾ドメイン名（FQDN: Fully Qualified Domain Name）は `www.example.com.` である。通常このルートドットは省略されるが、DNS設定ファイル（ゾーンファイル）などでは明示的に記述することがある。

### 階層の各レベル

```mermaid
graph TD
    Root[".(ルート)"]
    Root --> com[".com"]
    Root --> org[".org"]
    Root --> jp[".jp"]
    com --> example["example.com"]
    com --> google["google.com"]
    org --> wikipedia["wikipedia.org"]
    jp --> cojp[".co.jp"]
    jp --> acjp[".ac.jp"]
    example --> www["www.example.com"]
    example --> mail["mail.example.com"]
    cojp --> company["company.co.jp"]

    style Root fill:#1b263b,color:#fff
    style com fill:#415a77,color:#fff
    style org fill:#415a77,color:#fff
    style jp fill:#415a77,color:#fff
    style example fill:#778da9,color:#fff
    style google fill:#778da9,color:#fff
    style wikipedia fill:#778da9,color:#fff
    style cojp fill:#778da9,color:#fff
    style acjp fill:#778da9,color:#fff
    style www fill:#a8c5da,color:#000
    style mail fill:#a8c5da,color:#000
    style company fill:#a8c5da,color:#000
```

**ルート（Root）**: 階層の最上位。ルートゾーンを管理するのは**ルートサーバー**であり、世界に13のルートサーバー群（A〜Mの名前が付けられている）が存在する。ただし「13台」という表現は正確ではなく、各ルートサーバーはAnycastと呼ばれる技術により世界中の多数の物理サーバーに分散されている。2026年現在、ルートサーバーのインスタンスは合計で1,700以上存在する。

**TLD（Top-Level Domain）**: ルートの直下に位置する。TLDは大きく以下の種類に分類される。

- **gTLD（generic TLD）**: `.com`、`.org`、`.net` など、用途別の汎用TLD。近年は `.app`、`.dev`、`.io` など多数のgTLDが追加されている
- **ccTLD（country code TLD）**: `.jp`（日本）、`.uk`（イギリス）、`.de`（ドイツ）など、国・地域に割り当てられたTLD。ISO 3166-1の2文字国コードに基づく
- **sTLD（sponsored TLD）**: `.edu`（教育機関）、`.gov`（米国政府）、`.mil`（米国軍）など、特定の組織・コミュニティがスポンサーとなるTLD

TLDの管理はICANN（Internet Corporation for Assigned Names and Numbers）が統括し、各TLDの運用はレジストリと呼ばれる組織に委任されている。たとえば `.com` のレジストリはVerisign、`.jp` のレジストリはJPRS（Japan Registry Services）である。

**SLD（Second-Level Domain）**: TLDの直下に位置する。`example.com` の `example` がSLDにあたる。ドメイン名の登録者（レジストラント）が、レジストラを通じて取得するのがこのレベルである。日本の `.jp` ドメインでは `.co.jp`、`.ac.jp`、`.go.jp` のように、SLDがさらに組織種別を表す場合がある。

**サブドメイン**: SLDより下の階層。`www.example.com` の `www` はサブドメインである。サブドメインはドメインの管理者が自由に作成できる。`api.example.com`、`mail.example.com`、`staging.api.example.com` のように、用途に応じて任意の深さまで設定可能である。

### ゾーンと委任

DNSの階層構造において、**ゾーン**（zone）は管理責任の単位である。ゾーンとは、ある名前空間の連続した部分に対する管理権限の範囲を指す。

たとえば `example.com` のゾーンは、`example.com` およびそのサブドメインの情報を含む。ただし、サブドメインの一部（例: `subdomain.example.com`）を別のゾーンとして**委任**（delegation）することもできる。委任が行われると、そのサブドメイン以下の管理責任は委任先のネームサーバーに移る。

この委任の仕組みが、DNSの分散管理を支える核心である。ルートゾーンはTLDのネームサーバーに委任し、TLDのゾーンはSLDのネームサーバーに委任する。各組織は自分のゾーンだけを管理すればよく、インターネット全体の名前空間を単一の組織が管理する必要がない。

---

## 21.3 DNSの問い合わせ

ドメイン名からIPアドレスを取得する名前解決のプロセスには、**再帰問い合わせ**（recursive query）と**反復問い合わせ**（iterative query）の2つの方式がある。

### 名前解決の全体像

ユーザーがWebブラウザに `www.example.com` と入力してから、そのIPアドレスが得られるまでの流れを見てみよう。

```mermaid
sequenceDiagram
    participant Client as クライアント<br>(スタブリゾルバ)
    participant Full as フルリゾルバ<br>(キャッシュDNSサーバー)
    participant Root as ルートサーバー
    participant TLD as TLDサーバー<br>(.com)
    participant Auth as 権威サーバー<br>(example.com)

    Client->>Full: www.example.com の<br>IPアドレスは？（再帰問い合わせ）
    Full->>Root: www.example.com の<br>IPアドレスは？（反復問い合わせ）
    Root-->>Full: .com のNSは<br>ns1.verisign.com（参照応答）
    Full->>TLD: www.example.com の<br>IPアドレスは？（反復問い合わせ）
    TLD-->>Full: example.com のNSは<br>ns1.example.com（参照応答）
    Full->>Auth: www.example.com の<br>IPアドレスは？（反復問い合わせ）
    Auth-->>Full: 93.184.216.34（最終応答）
    Full-->>Client: 93.184.216.34
```

### スタブリゾルバとフルリゾルバ

名前解決に関与するリゾルバ（resolver）には2種類ある。

**スタブリゾルバ**（stub resolver）: クライアント側のOSに組み込まれた簡易的なリゾルバ。名前解決の要求をフルリゾルバに転送し、その応答を受け取るだけの役割を持つ。自分自身で階層をたどる処理は行わない。LinuxやmacOSでは、`/etc/resolv.conf` に設定されたDNSサーバー（フルリゾルバ）に問い合わせを送る。

**フルリゾルバ**（full resolver / recursive resolver）: スタブリゾルバからの再帰問い合わせを受け付け、ルートサーバーから順に階層をたどって最終的な回答を取得するサーバー。**キャッシュDNSサーバー**とも呼ばれる。ISP（インターネットサービスプロバイダ）が提供するDNSサーバーや、Google Public DNS（`8.8.8.8`）、Cloudflare DNS（`1.1.1.1`）などがこれにあたる。

### 再帰問い合わせ（Recursive Query）

スタブリゾルバがフルリゾルバに対して行う問い合わせの方式。「最終的な回答を返してほしい」というリクエストであり、フルリゾルバは完全な回答が得られるまで他のサーバーへの問い合わせを代行する義務を負う。

再帰問い合わせでは、問い合わせを受けたサーバーが回答を得る全責任を負う点が重要である。クライアントは1回の問い合わせで最終的な回答を受け取れる。

### 反復問い合わせ（Iterative Query）

フルリゾルバが権威サーバーに対して行う問い合わせの方式。「知っていれば回答を、知らなければ次に問い合わせるべきサーバーの情報を返してほしい」というリクエストである。

反復問い合わせでは、問い合わせを受けたサーバーは自分が知っている範囲で最善の回答（参照応答を含む）を返すだけで、他のサーバーへの問い合わせは行わない。フルリゾルバは、参照応答で得た次のサーバーに再度問い合わせるという手順を繰り返し、最終的な回答にたどり着く。

### 名前解決の詳細な手順

`www.example.com` のAレコード（IPv4アドレス）を解決する場合の手順を、擬似コードで示す。

```
function resolve(domain, recordType):
    // ステップ1: ローカルキャッシュを確認
    cachedResult = cache.lookup(domain, recordType)
    if cachedResult is not expired:
        return cachedResult

    // ステップ2: ルートサーバーから反復問い合わせを開始
    nameserver = selectRootServer()  // 13群のうち1つを選択

    while true:
        // 現在のネームサーバーに問い合わせ
        response = query(nameserver, domain, recordType)

        if response.isAnswer:
            // 最終的な回答が得られた
            cache.store(domain, recordType, response, response.ttl)
            return response

        if response.isReferral:
            // 参照応答: より詳しいネームサーバーが示された
            // 参照先のネームサーバーもキャッシュする
            nameserver = response.referredNameserver
            cache.store(referredZone, NS, nameserver, response.ttl)
            continue

        if response.isNXDOMAIN:
            // ドメインが存在しない
            cache.storeNegative(domain, response.ttl)
            return DOMAIN_NOT_FOUND

        if response.isError:
            // エラー: 別のネームサーバーを試行
            nameserver = selectAlternativeServer()
```

この擬似コードにはいくつかの簡略化がある。実際のフルリゾルバの実装では、参照応答に含まれるネームサーバーのIPアドレスがAdditionalセクションに含まれていない場合、そのネームサーバーのIPアドレスを解決するための追加の問い合わせ（**グルーレコード**が必要な場合）が発生する。また、複数のネームサーバーが返された場合の選択アルゴリズム（応答時間に基づくランキングなど）や、タイムアウト時のリトライ処理なども実装には含まれる。

### 権威サーバー（Authoritative Server）

ゾーンの情報を正式に保持するサーバーを**権威サーバー**（authoritative name server）と呼ぶ。権威サーバーは、自分が管理するゾーンに関する問い合わせに対して、キャッシュではなくゾーンデータに基づいた**権威ある応答**（authoritative answer）を返す。

応答のヘッダにはAAフラグ（Authoritative Answer）が含まれており、その応答が権威サーバーからのものかどうかを識別できる。

---

## 21.4 DNSレコード種別

DNSのゾーンデータは、**リソースレコード**（resource record、RR）の集合として構成される。各リソースレコードは以下の形式を持つ。

```
名前    TTL    クラス    タイプ    データ
```

クラスはほぼすべてのケースで `IN`（Internet）が使われる。以下に主要なレコードタイプを解説する。

### Aレコード（Address Record）

ドメイン名をIPv4アドレスに対応付ける、最も基本的なレコード。

```
example.com.    300    IN    A    93.184.216.34
```

1つのドメイン名に対して複数のAレコードを設定できる。これにより、DNSラウンドロビンと呼ばれる簡易的な負荷分散が可能になる。問い合わせのたびにレコードの返却順序がローテーションされ、クライアントは通常最初に返されたアドレスに接続するためだ。ただし、DNSラウンドロビンはヘルスチェック機能を持たないため、本格的な負荷分散にはロードバランサーの利用が推奨される。

### AAAAレコード（Quad-A Record）

ドメイン名をIPv6アドレスに対応付けるレコード。Aレコードの4倍のアドレス長（128ビット）を扱うことから、Aを4つ重ねてAAAAと名付けられた。

```
example.com.    300    IN    AAAA    2606:2800:220:1:248:1893:25c8:1946
```

### CNAMEレコード（Canonical Name Record）

ドメイン名の**別名**（エイリアス）を定義するレコード。CNAMEレコードが設定されたドメイン名への問い合わせは、指定された正規名（canonical name）に対する問い合わせとして処理される。

```
www.example.com.    300    IN    CNAME    example.com.
```

この場合、`www.example.com` への問い合わせは `example.com` のレコードを参照して解決される。

CNAMEレコードにはいくつかの重要な制約がある。

- **CNAMEレコードが存在する名前には、他のレコードタイプを共存させてはならない**（RFC 1034 セクション3.6.2）。たとえば、`example.com` にCNAMEレコードを設定すると、同じ `example.com` にMXレコードやNSレコードを設定できなくなる。このため、ゾーンの頂点（zone apex、例: `example.com` そのもの）にはCNAMEを使えないケースが多い
- この制約を回避するために、一部のDNSプロバイダは**ALIASレコード**や**ANAMEレコード**といった独自の拡張を提供している。これらは標準のDNSプロトコルではなく、プロバイダ側で内部的にCNAMEの解決を行い、結果をAレコードとして返す仕組みである

### MXレコード（Mail Exchange Record）

ドメイン宛のメールを受け取るメールサーバーを指定するレコード。優先度（preference）の数値が小さいほど優先的に使用される。

```
example.com.    300    IN    MX    10    mail1.example.com.
example.com.    300    IN    MX    20    mail2.example.com.
```

この例では、メールはまず `mail1.example.com`（優先度10）に配送が試みられ、それが失敗した場合に `mail2.example.com`（優先度20）が使われる。

MXレコードのデータ部にはドメイン名を指定する必要があり、IPアドレスを直接指定することはできない。また、MXレコードが指すドメイン名はCNAMEであってはならない（RFC 2181 セクション10.3）。

### NSレコード（Name Server Record）

ゾーンの権威サーバーを指定するレコード。ゾーンの委任に使用される。

```
example.com.    86400    IN    NS    ns1.example.com.
example.com.    86400    IN    NS    ns2.example.com.
```

冗長性のため、通常は2つ以上のNSレコードを設定する。1つのネームサーバーが応答不能になっても、他のネームサーバーが応答を返せるようにするためである。

### TXTレコード（Text Record）

任意のテキストデータを格納できるレコード。当初はドメインに関する人間向けの情報を記録する目的だったが、現在では機械が読み取るデータの格納に広く使われている。

```
example.com.    300    IN    TXT    "v=spf1 include:_spf.google.com ~all"
```

主な用途：

- **SPF（Sender Policy Framework）**: そのドメインからのメール送信を許可するサーバーのリストを定義する。メールのなりすまし防止に使用される
- **DKIM（DomainKeys Identified Mail）**: メールの電子署名に使う公開鍵を公開する
- **DMARC（Domain-based Message Authentication, Reporting and Conformance）**: SPFおよびDKIMの認証結果に基づくメール処理ポリシーを定義する
- **ドメイン所有権の検証**: Google Search ConsoleやSSL証明書の発行などで、ドメインの所有者であることを証明するために使用される

### SOAレコード（Start of Authority Record）

ゾーンに関するメタ情報を定義するレコード。各ゾーンに必ず1つ存在する。

```
example.com.    86400    IN    SOA    ns1.example.com. admin.example.com. (
                                        2024010101  ; シリアル番号
                                        3600        ; リフレッシュ間隔（秒）
                                        900         ; リトライ間隔（秒）
                                        604800      ; 有効期限（秒）
                                        86400       ; ネガティブキャッシュTTL（秒）
                                     )
```

各フィールドの意味：

- **MNAME**（`ns1.example.com.`）: プライマリネームサーバー
- **RNAME**（`admin.example.com.`）: 管理者のメールアドレス。`@` の代わりに `.` が使われる。つまり `admin.example.com.` は `admin@example.com` を意味する
- **シリアル番号**: ゾーンデータのバージョン番号。慣習的に `YYYYMMDDnn` の形式が使われる。セカンダリネームサーバーはこの番号を比較して、ゾーン転送が必要かどうかを判断する
- **リフレッシュ間隔**: セカンダリがプライマリに更新確認を行う間隔
- **リトライ間隔**: リフレッシュに失敗した場合の再試行間隔
- **有効期限**: セカンダリがプライマリに到達できない場合に、ゾーンデータを有効とみなす最大期間
- **ネガティブキャッシュTTL**: 存在しないドメイン（NXDOMAIN）の応答をキャッシュする時間（RFC 2308で定義）

### PTRレコード（Pointer Record）

IPアドレスからドメイン名への**逆引き**（reverse lookup）に使用されるレコード。Aレコードとは逆方向の対応付けを行う。

```
34.216.184.93.in-addr.arpa.    300    IN    PTR    example.com.
```

IPv4の逆引きでは、IPアドレスのオクテットを逆順に並べ、`in-addr.arpa.` ドメインの下に配置する。`93.184.216.34` の逆引きは `34.216.184.93.in-addr.arpa.` となる。IPv6の場合は `ip6.arpa.` ドメインが使用され、各ニブル（4ビット）を逆順に並べる。

逆引きは、メールサーバーの正当性確認（送信元IPアドレスに対応するドメイン名を検証する）やネットワークのトラブルシューティングなどに使われる。

### レコード種別の一覧

| タイプ | 目的 | データの例 |
|--------|------|-----------|
| A | ドメイン名 → IPv4アドレス | `93.184.216.34` |
| AAAA | ドメイン名 → IPv6アドレス | `2606:2800:220:1:...` |
| CNAME | ドメイン名のエイリアス | `example.com.` |
| MX | メール配送先サーバー | `10 mail.example.com.` |
| NS | ゾーンの権威サーバー | `ns1.example.com.` |
| TXT | 任意のテキストデータ | `"v=spf1 ..."` |
| SOA | ゾーンのメタ情報 | シリアル番号、TTLなど |
| PTR | IPアドレス → ドメイン名（逆引き） | `example.com.` |

---

## 21.5 TTLとDNSキャッシュ

### TTL（Time To Live）

各リソースレコードには**TTL**（Time To Live）が設定されている。TTLは、そのレコードをキャッシュしてよい最大時間（秒単位）を指定する。

```
example.com.    300    IN    A    93.184.216.34
                 ↑
              TTL = 300秒（5分間キャッシュ可能）
```

TTLの設定は、**応答速度**と**情報の鮮度**のトレードオフである。

- **TTLが長い場合**（例: 86400秒 = 24時間）: キャッシュヒット率が高くなり、名前解決が高速化する。権威サーバーへの問い合わせも減少する。ただし、IPアドレスの変更がインターネット全体に反映されるまでに最大でTTLの時間がかかる
- **TTLが短い場合**（例: 60秒 = 1分）: 変更が素早く反映される。CDNやロードバランサーなど、動的にIPアドレスが変わるサービスで使用される。ただし、権威サーバーへの問い合わせ頻度が増加し、名前解決のレイテンシも増加する

### DNSキャッシュの階層

名前解決の結果は複数の場所でキャッシュされる。

```mermaid
graph LR
    App["アプリケーション<br>（ブラウザキャッシュ）"] --> OS["OS<br>（スタブリゾルバキャッシュ）"]
    OS --> Full["フルリゾルバ<br>（ISP等のキャッシュ）"]
    Full --> Auth["権威サーバー<br>（キャッシュなし、正データ）"]

    style App fill:#2d6a4f,color:#fff
    style OS fill:#40916c,color:#fff
    style Full fill:#52b788,color:#fff
    style Auth fill:#778da9,color:#fff
```

1. **ブラウザキャッシュ**: Webブラウザは独自のDNSキャッシュを持つ。ChromeやFirefoxなどのブラウザには、OSのDNSキャッシュとは別のキャッシュ層がある
2. **OSのキャッシュ**: OSのスタブリゾルバがキャッシュを保持する。macOSでは `mDNSResponder`、Linuxではsystemd-resolvedやnscdなどがこの役割を担う
3. **フルリゾルバのキャッシュ**: ISPや組織のDNSサーバー、あるいはパブリックDNSサーバーが保持するキャッシュ。多数のクライアントからの問い合わせを集約するため、キャッシュヒット率が高い
4. **権威サーバー**: キャッシュではなく、ゾーンデータそのもの（正データ）を保持する。ここに到達するのは、キャッシュにデータがない場合のみである

### ネガティブキャッシュ

存在しないドメイン名に対する応答（NXDOMAIN）もキャッシュされる。これを**ネガティブキャッシュ**と呼ぶ。ネガティブキャッシュがなければ、存在しないドメインへの問い合わせのたびに権威サーバーまで問い合わせが到達してしまい、無駄なトラフィックが発生する。

ネガティブキャッシュのTTLは、SOAレコードの最後のフィールド（Minimum TTL）で制御される（RFC 2308）。

---

## 21.6 DNSメッセージの構造

DNSの問い合わせと応答はどちらも同じメッセージフォーマットを使用する。通常はUDPポート53番で通信が行われるが、応答サイズが512バイトを超える場合（EDNS0拡張がない場合）やゾーン転送（AXFR/IXFR）ではTCPが使用される。

EDNS0（Extension Mechanisms for DNS、RFC 6891）が有効な場合、UDPでも最大4096バイト程度のメッセージを扱えるため、現代のDNS通信ではUDPで十分なケースが多い。

### メッセージの各セクション

DNSメッセージは以下の5つのセクションで構成される。

```
+---------------------+
|       Header        |  フラグ、各セクションのレコード数
+---------------------+
|      Question       |  問い合わせの内容（ドメイン名、タイプ、クラス）
+---------------------+
|       Answer        |  問い合わせに対する回答レコード
+---------------------+
|     Authority       |  権威サーバーの情報（NSレコード）
+---------------------+
|     Additional      |  補足情報（NSのAレコードなど）
+---------------------+
```

- **Header**: 問い合わせIDやフラグ（QR, AA, TC, RD, RAなど）を含む。問い合わせIDはクライアントが問い合わせと応答を対応付けるために使用する16ビットの値である
- **Question**: 問い合わせるドメイン名、レコードタイプ、クラスを指定する
- **Answer**: 問い合わせに対する直接の回答レコードを含む
- **Authority**: 回答の権威情報（通常はNSレコード）を含む
- **Additional**: 追加の関連情報を含む。たとえば、NSレコードで指定されたネームサーバーのIPアドレス（グルーレコード）がここに含まれることがある

---

## 21.7 DNSのセキュリティ

DNSは1983年に設計されたプロトコルであり、当初はセキュリティがほとんど考慮されていなかった。問い合わせと応答は平文で送受信され、応答の改ざんを検知する仕組みも持たない。この設計上の弱点を突く攻撃が複数知られている。

### DNSキャッシュポイズニング

**DNSキャッシュポイズニング**（DNS cache poisoning）は、フルリゾルバのキャッシュに偽のレコードを注入する攻撃である。

```mermaid
sequenceDiagram
    participant Client as クライアント
    participant Resolver as フルリゾルバ
    participant Attacker as 攻撃者
    participant Auth as 正規の権威サーバー

    Client->>Resolver: www.example.com は？
    Resolver->>Auth: www.example.com は？
    Note right of Attacker: 正規の応答より先に<br>偽の応答を送信
    Attacker-->>Resolver: 偽応答: www.example.com<br>= 悪意あるIPアドレス
    Auth-->>Resolver: 正規応答（遅れて到着、破棄される）
    Resolver-->>Client: 悪意あるIPアドレス<br>（キャッシュにも保存）
```

攻撃が成功する条件は以下の通りである。

1. **問い合わせIDの推測**: DNSメッセージのヘッダに含まれる16ビットのトランザクションIDを正しく推測する必要がある
2. **送信元ポートの推測**: フルリゾルバが問い合わせに使用するUDPの送信元ポート番号を推測する必要がある
3. **タイミング**: 正規の権威サーバーからの応答より先に、偽の応答をフルリゾルバに到達させる必要がある

#### カミンスキー攻撃

2008年にDan Kaminskyが発表した攻撃手法は、従来のキャッシュポイズニングよりも格段に効率的な攻撃を可能にした。

従来の攻撃では、攻撃対象のドメイン名（例: `www.example.com`）がキャッシュに存在する間は攻撃が成功しない。TTLが切れるまで待つ必要があった。

カミンスキー攻撃では、ランダムなサブドメイン（例: `random12345.example.com`）を問い合わせることで、キャッシュに存在しないことが確実なドメインを対象にする。そして偽の応答のAuthorityセクションに `example.com` のNSレコードとして攻撃者のサーバーを注入する。これが成功すると、`example.com` ゾーン全体の名前解決が攻撃者のサーバーに向けられてしまう。

この攻撃への対策として、フルリゾルバが問い合わせに使用する**送信元ポートのランダム化**（source port randomization）が広く実装された。これにより、攻撃者が推測すべき情報量が16ビット（トランザクションID）+ 約16ビット（ポート番号）= 約32ビットに増加し、攻撃の成功確率が大幅に低下した。

### DNSスプーフィング

**DNSスプーフィング**（DNS spoofing）は、より広い概念で、DNS応答を偽装する攻撃全般を指す。キャッシュポイズニングもDNSスプーフィングの一種である。他には、中間者攻撃（MITM）によりネットワーク経路上でDNS応答を書き換える手法や、マルウェアがクライアントのDNS設定を変更して悪意あるDNSサーバーを参照させる手法などがある。

### DNSSEC（DNS Security Extensions）

**DNSSEC**は、DNS応答の**完全性**（改ざんされていないこと）と**真正性**（正当な権威サーバーからの応答であること）を暗号学的に検証可能にするための拡張である。RFC 4033〜4035で定義されている。

DNSSECは公開鍵暗号を使い、ゾーンデータに電子署名を付与する仕組みである。

#### DNSSECの仕組み

1. **ゾーン署名**: 権威サーバーの管理者は、ゾーン内の各レコードセット（同じ名前・タイプのレコードの集合）に対して電子署名を生成する。署名には**ZSK**（Zone Signing Key）の秘密鍵が使われる
2. **鍵の公開**: ZSKの公開鍵はDNSKEYレコードとしてゾーンに公開される。ZSK自体は**KSK**（Key Signing Key）で署名される
3. **信頼の連鎖**: 子ゾーンのKSKのハッシュが、親ゾーンの**DSレコード**（Delegation Signer）として登録される。これにより、ルートゾーンから各ゾーンまでの**信頼の連鎖**（chain of trust）が形成される
4. **検証**: フルリゾルバは、受け取った応答に含まれるRRSIGレコード（署名）をDNSKEYレコード（公開鍵）で検証し、さらにDNSKEYがDSレコードで親ゾーンに認められていることを確認する

```mermaid
graph TD
    RootKSK["ルートゾーンKSK<br>（トラストアンカー）"]
    RootZSK["ルートゾーンZSK"]
    ComDS[".com DSレコード"]
    ComKSK[".com KSK"]
    ComZSK[".com ZSK"]
    ExDS["example.com DSレコード"]
    ExKSK["example.com KSK"]
    ExZSK["example.com ZSK"]
    ExA["example.com Aレコード<br>+ RRSIG"]

    RootKSK -->|"署名"| RootZSK
    RootZSK -->|"署名"| ComDS
    ComDS -->|"ハッシュで検証"| ComKSK
    ComKSK -->|"署名"| ComZSK
    ComZSK -->|"署名"| ExDS
    ExDS -->|"ハッシュで検証"| ExKSK
    ExKSK -->|"署名"| ExZSK
    ExZSK -->|"署名"| ExA

    style RootKSK fill:#1b263b,color:#fff
    style RootZSK fill:#415a77,color:#fff
    style ComDS fill:#778da9,color:#fff
    style ComKSK fill:#415a77,color:#fff
    style ComZSK fill:#778da9,color:#fff
    style ExDS fill:#778da9,color:#fff
    style ExKSK fill:#415a77,color:#fff
    style ExZSK fill:#778da9,color:#fff
    style ExA fill:#a8c5da,color:#000
```

信頼の連鎖の起点（**トラストアンカー**）はルートゾーンのKSKであり、フルリゾルバにあらかじめ設定されている。

#### DNSSECの限界

DNSSECはDNS応答の改ざんを防ぐが、以下の点は保護しない。

- **通信の機密性**: DNSSECは署名による完全性の保証であり、問い合わせや応答の内容を暗号化するものではない。通信内容の盗聴は防げない
- **可用性**: DNSSECはDoS攻撃（サービス拒否攻撃）に対する防御にはならない
- **最終的なデータの正しさ**: 権威サーバーの管理者が意図的に虚偽のレコードを設定した場合、DNSSECはそれを検知できない。DNSSECが保証するのは「署名した主体から改ざんなく届いた」ということだけである

また、DNSSECの普及には課題もある。署名の検証に伴う計算コストの増大、DNSメッセージサイズの増大（UDPの制限を超えやすくなる）、鍵の管理・ローテーションの運用負荷などが挙げられる。

### DNS over HTTPS（DoH）とDNS over TLS（DoT）

DNSSECが通信の機密性を保護しない問題に対し、DNS通信自体を暗号化するプロトコルが策定されている。

- **DNS over TLS（DoT）**: RFC 7858で定義。DNSの問い合わせと応答をTLSで暗号化し、TCPポート853番で通信する
- **DNS over HTTPS（DoH）**: RFC 8484で定義。DNSの問い合わせと応答をHTTPSで暗号化する。TCPポート443番（通常のHTTPS通信と同じ）を使用するため、ファイアウォールによるブロックが難しい

これらのプロトコルは、スタブリゾルバとフルリゾルバの間の通信を暗号化するものであり、ISPやネットワーク管理者によるDNS問い合わせの盗聴や改ざんを防止する。ただし、フルリゾルバから権威サーバーへの通信は依然として平文のDNSプロトコルが使われることが多い。

---

## 21.8 実世界での応用

### DNSを利用した負荷分散

前述のDNSラウンドロビンに加え、より高度な負荷分散手法が実用されている。

**GeoDNS**（地理的DNS）: クライアントのIPアドレスの地理的位置に基づいて、最も近いサーバーのIPアドレスを返す。CDN（Content Delivery Network）で広く使用されている技術である。たとえば、日本のユーザーには東京のサーバーのIPアドレスを、ヨーロッパのユーザーにはフランクフルトのサーバーのIPアドレスを返すことで、レイテンシを低減する。

**ヘルスチェック付きDNS**: AWS Route 53やCloudflare DNSなどのマネージドDNSサービスは、バックエンドサーバーのヘルスチェック機能を備えており、障害が検知されたサーバーをDNS応答から自動的に除外する。

### DNSとメール配送

メールの配送はDNSに強く依存している。`user@example.com` 宛のメールを送信する場合、送信側のメールサーバーは以下の手順でMXレコードを参照する。

```
function resolveMailServer(domain):
    // MXレコードを問い合わせ
    mxRecords = dnsQuery(domain, MX)

    if mxRecords is empty:
        // MXレコードがない場合、Aレコードにフォールバック（RFC 5321）
        return dnsQuery(domain, A)

    // 優先度（preference値）の昇順でソート
    sort(mxRecords, by: preference, ascending)

    return mxRecords
```

さらに現代のメール運用では、TXTレコードに設定されたSPF、DKIM、DMARCの情報が参照され、送信元の正当性が検証される。これらの仕組みにより、なりすましメール（フィッシング）の被害を軽減している。

### DNSのトラブルシューティング

DNSの問題を調査するための代表的なコマンドラインツールを紹介する。

**dig**（Domain Information Groper）: DNS問い合わせの詳細な結果を表示する。最も広く使われるDNS調査ツールである。

```
# example.com のAレコードを問い合わせ
dig example.com A

# 特定のDNSサーバー（8.8.8.8）に対して問い合わせ
dig @8.8.8.8 example.com A

# 名前解決の過程をルートから追跡
dig +trace example.com A
```

**nslookup**: digより簡易的なDNS問い合わせツール。多くのOSに標準搭載されている。

**host**: ドメイン名の各種レコードを簡潔に表示するツール。

これらのツールを使って、TTLの残り時間の確認、権威サーバーの応答内容の確認、名前解決の経路の追跡など、DNS関連の問題の原因を特定できる。

---

## まとめ

- **DNS**はドメイン名をIPアドレスに変換する名前解決を担う、インターネットの基盤システムである
- ドメイン名は**木構造**の階層を持ち、ルート、TLD、SLD、サブドメインの順に構成される。各階層の管理はゾーンの**委任**により分散されている
- 名前解決には**再帰問い合わせ**（スタブリゾルバ→フルリゾルバ）と**反復問い合わせ**（フルリゾルバ→権威サーバー）の2つの方式がある
- DNSレコードにはA、AAAA、CNAME、MX、NS、TXT、SOA、PTRなど多様な種別があり、名前解決だけでなくメール配送やドメイン所有権の証明にも使用される
- **TTL**はキャッシュの有効期間を制御し、応答速度と情報の鮮度のトレードオフを調整する。キャッシュはブラウザ、OS、フルリゾルバの複数階層に存在する
- **DNSキャッシュポイズニング**はフルリゾルバのキャッシュに偽のレコードを注入する攻撃であり、**DNSSEC**は電子署名による信頼の連鎖でDNS応答の完全性と真正性を検証可能にする
- **DoH**や**DoT**はDNS通信自体を暗号化し、盗聴や改ざんを防止する
