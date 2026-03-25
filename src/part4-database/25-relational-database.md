# 第25章: リレーショナルデータベース

## この章で学ぶこと

データを構造化して永続的に管理するための基盤である**リレーショナルデータベース**（relational database）について学ぶ。具体的には、E.F. Coddが提唱したリレーショナルモデルの理論的基礎を理解し、SQL（Structured Query Language）による基本的なデータ操作、キーの概念、正規化理論、そしてER図によるデータモデリングの手法を身につけることを目指す。

---

## 25.1 リレーショナルモデルとは

### リレーショナルモデルの誕生

1970年、IBM San Jose Research Laboratoryの研究者であったEdgar F. Coddは、論文 "A Relational Model of Data for Large Shared Data Banks"（Communications of the ACM, Vol.13, No.6）において、**リレーショナルモデル**を提唱した。それ以前のデータベースは階層型モデルやネットワーク型モデルが主流であり、データ間の関係がポインタや物理的な格納構造に強く依存していた。Coddの革新は、データを数学的な**関係**（relation）として抽象化し、物理的な格納構造から論理的なデータ構造を分離した点にある。

### リレーショナルモデルの基本概念

リレーショナルモデルは、集合論と述語論理に基づいた厳密な数学的モデルである。その中核をなす概念を順に見ていく。

#### リレーション（関係）

リレーションとは、直感的には「表」（テーブル）のことである。ただし厳密には、リレーションは数学的な集合として定義される。

> **定義**: リレーション R は、見出し（heading）と本体（body）からなる。見出しは属性名と型名のペアの集合であり、本体はその見出しに適合するタプルの集合である。

日常的にはリレーション＝テーブルと読み替えて差し支えないが、両者には微妙な違いがある。リレーションは集合であるため重複するタプルを含まないが、SQLのテーブルは重複行を許容する（明示的にDISTINCTを使わない限り）。この違いは、SQLが純粋なリレーショナルモデルの実装ではなく、実用上の妥協を含んでいることを示している。

#### タプル（組）

タプルとは、リレーションの1行に相当する。厳密には、タプルは属性名と属性値のペアの集合である。

たとえば「社員」リレーションのひとつのタプルは以下のように表現できる：

```
{ 社員ID: 1001, 名前: "田中太郎", 部門ID: 10, 給与: 450000 }
```

リレーショナルモデルにおいて、タプル内の属性に順序はない。つまり上の表現と `{ 名前: "田中太郎", 社員ID: 1001, 給与: 450000, 部門ID: 10 }` は同一のタプルである。ただし、SQLでは列に定義順があり、`SELECT *` の結果は列の定義順に従う。これもリレーショナルモデルとSQLの差異のひとつである。

#### 属性（アトリビュート）

属性とは、リレーションの「列」に相当する。各属性は**属性名**と**ドメイン**（定義域）を持つ。

#### ドメイン（定義域）

ドメインとは、ある属性が取りうる値の集合である。たとえば「年齢」のドメインは「0以上の整数」、「メールアドレス」のドメインは「RFC 5321に準拠した文字列の集合」と定義できる。

ドメインの概念は、単なるデータ型（整数、文字列など）よりも意味的に豊かである。「社員ID」と「部門ID」はどちらも整数型だが、異なるドメインに属する。意味的に異なるドメインの値同士を比較すること（たとえば社員IDと部門IDの等価比較）は、型としては合法でも論理的には無意味である。Coddのモデルでは、こうしたドメインレベルの整合性チェックが想定されていたが、現実のRDBMSではドメインのサポートは限定的である。

### リレーショナルモデルの視覚的理解

以下に、リレーショナルモデルの各概念がテーブル表現にどう対応するかを示す。

```
リレーション（関係） = テーブル全体

    属性（列）    属性（列）    属性（列）    属性（列）
    社員ID        名前          部門ID        給与
    ─────────────────────────────────────────────────
    1001          田中太郎      10            450000    ← タプル（行）
    1002          鈴木花子      20            520000    ← タプル（行）
    1003          佐藤一郎      10            480000    ← タプル（行）

    ↑ドメイン:    ↑ドメイン:    ↑ドメイン:    ↑ドメイン:
    正の整数      文字列        正の整数      非負整数
```

---

## 25.2 キー

リレーショナルモデルにおいて、**キー**はタプルの一意性を保証し、リレーション間の関連付けを実現する根幹の概念である。

### スーパーキー（Super Key）

> **定義**: スーパーキーとは、リレーション内のタプルを一意に識別できる属性の集合である。

たとえば「社員」リレーションにおいて、`{社員ID}` が各タプルを一意に識別できるなら、`{社員ID}` はスーパーキーである。さらに `{社員ID, 名前}` や `{社員ID, 名前, 部門ID}` もスーパーキーである。スーパーキーに余分な属性を追加しても、一意性は失われないためだ。極端に言えば、全属性の集合は必ずスーパーキーとなる（リレーションは集合であり、重複タプルが存在しないため）。

### 候補キー（Candidate Key）

> **定義**: 候補キーとは、極小のスーパーキーである。すなわち、そこからいかなる属性を取り除いても一意性を失うようなスーパーキーを指す。

`{社員ID}` 単独でタプルを一意に識別でき、かつそれ以上属性を減らせないなら、`{社員ID}` は候補キーである。一方、`{社員ID, 名前}` は社員IDだけで十分なので候補キーではない（極小でないため）。

ひとつのリレーションに候補キーが複数存在することもある。たとえばメールアドレスも一意であれば、`{社員ID}` と `{メールアドレス}` がともに候補キーとなる。

### 主キー（Primary Key）

> **定義**: 主キーとは、候補キーの中からリレーションの代表として選ばれた1つである。

複数の候補キーがある場合、設計者がその中から1つを主キーとして選択する。選択されなかった候補キーは**代替キー**（alternate key）と呼ばれる。

主キーには以下の性質が求められる：

- **一意性**: 同じ値を持つタプルが2つ以上存在しない
- **非NULL性**: 主キーを構成する属性にNULLは許容されない（エンティティ整合性制約）

### 外部キー（Foreign Key）

> **定義**: 外部キーとは、あるリレーションの属性（の集合）が、別のリレーションの候補キー（通常は主キー）を参照する制約である。

外部キーはリレーション間の関連を表現する。たとえば「社員」リレーションの `部門ID` が「部門」リレーションの `部門ID`（主キー）を参照する場合、「社員.部門ID」は外部キーである。

```mermaid
erDiagram
    DEPARTMENT {
        int department_id PK
        string department_name
    }
    EMPLOYEE {
        int employee_id PK
        string name
        int department_id FK
        int salary
    }
    DEPARTMENT ||--o{ EMPLOYEE : "所属"
```

外部キーに対しては**参照整合性制約**（referential integrity constraint）が適用される。これは、外部キーの値が参照先リレーションの候補キー値として実際に存在するか、NULLであることを要求する。たとえば、「部門」リレーションに存在しない部門IDを「社員」リレーションに挿入しようとすると、参照整合性制約に違反するためエラーとなる。

### キーの関係の整理

```mermaid
graph TD
    A["スーパーキー<br>(タプルを一意に識別する属性集合)"]
    B["候補キー<br>(極小のスーパーキー)"]
    C["主キー<br>(候補キーから1つ選択)"]
    D["代替キー<br>(主キー以外の候補キー)"]
    E["外部キー<br>(他リレーションの候補キーを参照)"]

    A -->|"極小のもの"| B
    B -->|"1つを選択"| C
    B -->|"残り"| D
    E -.-|"参照先"| B

    style A fill:#264653,color:#fff
    style B fill:#2a9d8f,color:#fff
    style C fill:#e9c46a,color:#000
    style D fill:#f4a261,color:#000
    style E fill:#e76f51,color:#fff
```

---

## 25.3 SQL基礎

SQL（Structured Query Language）は、リレーショナルデータベースを操作するための標準言語である。SQLはISO/IEC 9075として標準化されており、最新の規格はSQL:2023である。ただし、各RDBMSは標準に独自の拡張を加えているため、RDBMS間で完全な互換性があるわけではない。

SQLの命令は大きく以下のカテゴリに分類される。

- **DDL**（Data Definition Language）: データ構造の定義（CREATE, ALTER, DROP）
- **DML**（Data Manipulation Language）: データの操作（SELECT, INSERT, UPDATE, DELETE）
- **DCL**（Data Control Language）: アクセス権の制御（GRANT, REVOKE）
- **TCL**（Transaction Control Language）: トランザクション制御（COMMIT, ROLLBACK）

本章ではDDLとDMLの基礎を扱う。トランザクションについては第26章で詳しく扱う。

### 25.3.1 DDL -- テーブルの定義

#### CREATE TABLE

テーブルを新規に作成する。

```sql
CREATE TABLE department (
    department_id   INTEGER      PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL,
    location        VARCHAR(200)
);

CREATE TABLE employee (
    employee_id   INTEGER      PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    department_id INTEGER,
    salary        INTEGER      CHECK (salary >= 0),
    hire_date     DATE         NOT NULL,
    FOREIGN KEY (department_id) REFERENCES department(department_id)
);
```

この定義には以下の制約が含まれている：

- `PRIMARY KEY`: 主キー制約（一意性 + 非NULL）
- `NOT NULL`: NULL値の禁止
- `CHECK`: 値の範囲制約（ここでは給与が0以上）
- `FOREIGN KEY ... REFERENCES`: 外部キー制約（参照整合性）

#### ALTER TABLE

既存のテーブル構造を変更する。

```sql
-- 列の追加
ALTER TABLE employee ADD COLUMN email VARCHAR(255);

-- 列の削除
ALTER TABLE employee DROP COLUMN email;
```

#### DROP TABLE

テーブルを削除する。

```sql
DROP TABLE employee;
```

外部キーで参照されているテーブルを削除しようとすると、参照整合性制約に違反するためエラーとなる。参照先テーブルを先に削除するか、`CASCADE` オプション（RDBMS依存）を使う必要がある。

### 25.3.2 DML -- データの操作

以下の例では、次のデータが格納されているものとする。

**departmentテーブル**:

| department_id | department_name | location |
|---------------|-----------------|----------|
| 10            | 開発部          | 東京     |
| 20            | 営業部          | 大阪     |
| 30            | 人事部          | 東京     |

**employeeテーブル**:

| employee_id | name     | department_id | salary | hire_date  |
|-------------|----------|---------------|--------|------------|
| 1001        | 田中太郎 | 10            | 450000 | 2020-04-01 |
| 1002        | 鈴木花子 | 20            | 520000 | 2019-07-15 |
| 1003        | 佐藤一郎 | 10            | 480000 | 2021-01-10 |
| 1004        | 山田次郎 | NULL          | 400000 | 2022-03-01 |

山田次郎の `department_id` がNULLであることに注目されたい。これは「まだ部門が未配属」という状態を表している。NULLは「値が不明」または「該当なし」を表すリレーショナルモデルの特殊な概念であり、0や空文字列とは本質的に異なる。

#### SELECT -- データの検索

SELECTはリレーショナルデータベースの最も中核的な操作である。

**基本的な検索**:

```sql
-- 全列を取得
SELECT * FROM employee;

-- 特定の列を取得
SELECT name, salary FROM employee;

-- 条件付き検索（WHERE句）
SELECT name, salary FROM employee WHERE department_id = 10;
```

最後のクエリの結果：

| name     | salary |
|----------|--------|
| 田中太郎 | 450000 |
| 佐藤一郎 | 480000 |

**ソートと制限**:

```sql
-- 給与の高い順にソート
SELECT name, salary FROM employee ORDER BY salary DESC;

-- 上位2件のみ取得（SQL標準のFETCH FIRST構文）
SELECT name, salary FROM employee ORDER BY salary DESC FETCH FIRST 2 ROWS ONLY;
```

厳密には `LIMIT` はSQL標準ではなく、MySQLやPostgreSQLの独自拡張である。SQL:2008以降の標準では `FETCH FIRST n ROWS ONLY` が規定されている。ただし、実用上は `LIMIT` が広く使われている。

**集約関数**:

```sql
-- 社員数を数える
SELECT COUNT(*) FROM employee;

-- 部門ごとの平均給与
SELECT department_id, AVG(salary) AS avg_salary
FROM employee
WHERE department_id IS NOT NULL
GROUP BY department_id;
```

結果：

| department_id | avg_salary |
|---------------|------------|
| 10            | 465000     |
| 20            | 520000     |

`GROUP BY` は指定した列の値が同じタプルをグループ化し、各グループに対して集約関数を適用する。`AVG` の他に `SUM`, `MIN`, `MAX`, `COUNT` などがある。

NULLの扱いについて注意が必要である。`COUNT(*)` は行数を数えるが、`COUNT(department_id)` はNULLでない値の数を数える。`AVG` や `SUM` もNULL値を無視して計算する。

**HAVING句**:

`WHERE` はグループ化前の個々のタプルに対する条件だが、`HAVING` はグループ化後の集約結果に対する条件である。

```sql
-- 平均給与が470000以上の部門
SELECT department_id, AVG(salary) AS avg_salary
FROM employee
WHERE department_id IS NOT NULL
GROUP BY department_id
HAVING AVG(salary) >= 470000;
```

結果：

| department_id | avg_salary |
|---------------|------------|
| 20            | 520000     |

#### INSERT -- データの挿入

```sql
-- 全列を指定して挿入
INSERT INTO employee (employee_id, name, department_id, salary, hire_date)
VALUES (1005, '高橋美咲', 20, 430000, '2023-04-01');

-- 複数行を一度に挿入（SQL標準）
INSERT INTO employee (employee_id, name, department_id, salary, hire_date)
VALUES
    (1006, '渡辺健', 30, 460000, '2023-04-01'),
    (1007, '伊藤裕子', 10, 440000, '2023-10-01');
```

#### UPDATE -- データの更新

```sql
-- 特定の社員の給与を更新
UPDATE employee SET salary = 500000 WHERE employee_id = 1001;

-- 部門10の全社員の給与を10%増加
UPDATE employee SET salary = salary * 1.1 WHERE department_id = 10;
```

`WHERE` 句を省略すると全行が更新されるため、十分な注意が必要である。

#### DELETE -- データの削除

```sql
-- 特定の社員を削除
DELETE FROM employee WHERE employee_id = 1004;

-- 部門30の全社員を削除
DELETE FROM employee WHERE department_id = 30;
```

`UPDATE` と同様、`WHERE` 句を省略すると全行が削除される。

### 25.3.3 JOIN -- テーブルの結合

JOINは、複数のテーブルを関連する列に基づいて結合する操作であり、リレーショナルデータベースの最も強力な機能のひとつである。リレーショナルモデルにおける**結合**（join）演算に対応する。

以下の例で各JOINの動作を説明する。

#### INNER JOIN（内部結合）

両方のテーブルで結合条件を満たすタプルのみを返す。

```sql
SELECT e.name, e.salary, d.department_name
FROM employee e
INNER JOIN department d ON e.department_id = d.department_id;
```

結果：

| name     | salary | department_name |
|----------|--------|-----------------|
| 田中太郎 | 450000 | 開発部          |
| 鈴木花子 | 520000 | 営業部          |
| 佐藤一郎 | 480000 | 開発部          |

山田次郎は `department_id` がNULLであり、どの部門とも結合条件を満たさないため、結果に含まれない。また、人事部（部門ID: 30）は該当する社員がいないため、やはり結果に含まれない。

#### LEFT JOIN（左外部結合）

左テーブル（FROMで指定したテーブル）の全タプルを保持し、右テーブルに一致するものがなければNULLで埋める。

```sql
SELECT e.name, e.salary, d.department_name
FROM employee e
LEFT JOIN department d ON e.department_id = d.department_id;
```

結果：

| name     | salary | department_name |
|----------|--------|-----------------|
| 田中太郎 | 450000 | 開発部          |
| 鈴木花子 | 520000 | 営業部          |
| 佐藤一郎 | 480000 | 開発部          |
| 山田次郎 | 400000 | NULL            |

山田次郎が結果に含まれるようになった。対応する部門がないため `department_name` はNULLとなる。

#### RIGHT JOIN（右外部結合）

LEFT JOINの逆で、右テーブルの全タプルを保持する。

```sql
SELECT e.name, e.salary, d.department_name
FROM employee e
RIGHT JOIN department d ON e.department_id = d.department_id;
```

結果：

| name     | salary | department_name |
|----------|--------|-----------------|
| 田中太郎 | 450000 | 開発部          |
| 佐藤一郎 | 480000 | 開発部          |
| 鈴木花子 | 520000 | 営業部          |
| NULL     | NULL   | 人事部          |

人事部が結果に含まれるようになった。該当する社員がいないため `name` と `salary` はNULLとなる。

#### FULL OUTER JOIN（完全外部結合）

両方のテーブルの全タプルを保持する。一致するものがなければNULLで埋める。

```sql
SELECT e.name, e.salary, d.department_name
FROM employee e
FULL OUTER JOIN department d ON e.department_id = d.department_id;
```

結果：

| name     | salary | department_name |
|----------|--------|-----------------|
| 田中太郎 | 450000 | 開発部          |
| 鈴木花子 | 520000 | 営業部          |
| 佐藤一郎 | 480000 | 開発部          |
| 山田次郎 | 400000 | NULL            |
| NULL     | NULL   | 人事部          |

LEFT JOINとRIGHT JOINの結果を合わせたものになる。

厳密には、MySQLはFULL OUTER JOINをサポートしていない。MySQLで同等の結果を得るにはLEFT JOINとRIGHT JOINをUNIONで結合する必要がある。PostgreSQL、SQL Server、Oracleなど他の主要なRDBMSではFULL OUTER JOINがサポートされている。

#### JOINの動作の図解

```mermaid
graph TD
    subgraph "INNER JOIN"
        A1["左テーブル ∩ 右テーブル<br>(両方に一致するもののみ)"]
    end

    subgraph "LEFT JOIN"
        B1["左テーブル全体 + 右テーブルの一致部分<br>(右に一致なければNULL)"]
    end

    subgraph "RIGHT JOIN"
        C1["右テーブル全体 + 左テーブルの一致部分<br>(左に一致なければNULL)"]
    end

    subgraph "FULL OUTER JOIN"
        D1["左テーブル全体 + 右テーブル全体<br>(一致なければNULL)"]
    end

    style A1 fill:#2a9d8f,color:#fff
    style B1 fill:#264653,color:#fff
    style C1 fill:#e9c46a,color:#000
    style D1 fill:#e76f51,color:#fff
```

---

## 25.4 正規化

### なぜ正規化するのか

**正規化**（normalization）は、リレーションの設計を改善してデータの冗長性を排除し、**更新時異常**（update anomaly）を防ぐための理論的枠組みである。

正規化されていないテーブル設計がどのような問題を引き起こすか、具体例で見てみよう。以下のような「受注」テーブルを考える。

| 受注ID | 顧客名   | 顧客住所     | 商品名       | 商品単価 | 数量 |
|--------|----------|-------------|-------------|---------|------|
| 001    | 田中太郎 | 東京都新宿区 | ノートPC     | 150000  | 1    |
| 002    | 田中太郎 | 東京都新宿区 | マウス       | 3000    | 2    |
| 003    | 鈴木花子 | 大阪府大阪市 | ノートPC     | 150000  | 1    |
| 004    | 田中太郎 | 東京都新宿区 | キーボード   | 8000    | 1    |

このテーブルには以下の3種類の更新時異常が存在する。

**挿入異常**（insertion anomaly）: まだ受注がない新しい顧客の情報を登録できない。顧客情報が受注と一体化しているため、受注が発生するまで顧客を登録する手段がない。

**更新異常**（update anomaly）: 田中太郎の住所が変更された場合、3つの行すべてを更新する必要がある。1つでも更新漏れがあると、同じ顧客に対して異なる住所が存在する矛盾状態になる。

**削除異常**（deletion anomaly）: 受注003を削除すると、鈴木花子の顧客情報（住所など）も一緒に失われてしまう。

正規化は、こうした異常を体系的に解消するためにリレーションを分解する手法である。

### 関数従属

正規化理論の土台となるのが**関数従属**（functional dependency）の概念である。

> **定義**: リレーション R の属性集合 X と Y について、X の値が決まれば Y の値が一意に決まるとき、「Y は X に関数従属する」と言い、X → Y と表記する。

先ほどの受注テーブルでは以下の関数従属が成り立つ：

- `受注ID → 顧客名, 顧客住所, 商品名, 商品単価, 数量`（受注IDが決まれば全ての情報が決まる）
- `顧客名 → 顧客住所`（顧客名が決まれば住所が決まる。ただし同姓同名がないと仮定）
- `商品名 → 商品単価`（商品名が決まれば単価が決まる）

ここで注目すべきは、`顧客名 → 顧客住所` や `商品名 → 商品単価` のような関数従属である。これらは主キー（受注ID）ではない属性が他の属性を決定しており、これが冗長性の原因となっている。

#### 完全関数従属と部分関数従属

> **定義**: X → Y が成り立ち、かつ X のいかなる真部分集合 X' に対しても X' → Y が成り立たないとき、Y は X に**完全関数従属**する。X の真部分集合で Y を決定できる場合、Y は X に**部分関数従属**する。

たとえば、主キーが `{受注ID, 商品名}` の複合キーであるテーブルで `商品名 → 商品単価` が成り立つなら、商品単価は主キーの一部（商品名）だけで決定されるため、部分関数従属である。

#### 推移的関数従属

> **定義**: X → Y かつ Y → Z が成り立ち（ただし Y → X は成り立たない）、結果として X → Z が成り立つとき、Z は X に**推移的関数従属**する。

先ほどの例では、`受注ID → 顧客名` かつ `顧客名 → 顧客住所` であるから、`顧客住所` は `受注ID` に推移的に関数従属している。

### 第1正規形（1NF）

> **定義**: リレーションが第1正規形であるとは、すべての属性値が**原子的**（atomic）である、すなわち各属性が繰り返しグループや多値属性を含まないことをいう。

以下は1NFを満たさないテーブルの例である。

| 受注ID | 顧客名   | 商品リスト                        |
|--------|----------|----------------------------------|
| 001    | 田中太郎 | ノートPC, マウス, キーボード      |
| 002    | 鈴木花子 | ノートPC                          |

「商品リスト」列に複数の値がカンマ区切りで格納されており、原子的でない。これを1NFに変換するには、繰り返しグループを別々の行に展開する。

| 受注ID | 顧客名   | 商品名       |
|--------|----------|-------------|
| 001    | 田中太郎 | ノートPC     |
| 001    | 田中太郎 | マウス       |
| 001    | 田中太郎 | キーボード   |
| 002    | 鈴木花子 | ノートPC     |

ただし「原子的」の解釈には議論がある。たとえば住所を「東京都新宿区西新宿1-2-3」としてひとつの属性に格納するか、都道府県・市区町村・番地に分割するかは、そのデータをどう使うか（都道府県で検索する必要があるか等）というアプリケーションの要件に依存する。1NFの判断は純粋に構造的なものではなく、ある程度設計上の判断を含む。

### 第2正規形（2NF）

> **定義**: リレーションが第2正規形であるとは、1NFを満たし、かつすべての非キー属性が候補キーに**完全関数従属**していることをいう。すなわち、部分関数従属が存在しない。

2NFの違反は、候補キーが複合キー（2つ以上の属性からなるキー）である場合にのみ発生する。候補キーが単一属性であれば、その真部分集合は空集合しかなく、部分関数従属は起こりえない。

以下のテーブルを考える。主キーは `{受注ID, 商品名}` とする。

| 受注ID | 商品名     | 商品単価 | 数量 | 顧客名   |
|--------|-----------|---------|------|----------|
| 001    | ノートPC   | 150000  | 1    | 田中太郎 |
| 001    | マウス     | 3000    | 2    | 田中太郎 |
| 002    | ノートPC   | 150000  | 1    | 鈴木花子 |

ここで `商品名 → 商品単価` が成り立つ。商品単価は主キー全体ではなくその一部（商品名）だけで決定されるため、部分関数従属である。また `受注ID → 顧客名` も部分関数従属である。

2NFに変換するには、部分関数従属する属性を別のリレーションに分離する。

**受注明細テーブル**（主キー: `{受注ID, 商品名}`）:

| 受注ID | 商品名     | 数量 |
|--------|-----------|------|
| 001    | ノートPC   | 1    |
| 001    | マウス     | 2    |
| 002    | ノートPC   | 1    |

**商品テーブル**（主キー: `{商品名}`）:

| 商品名     | 商品単価 |
|-----------|---------|
| ノートPC   | 150000  |
| マウス     | 3000    |

**受注テーブル**（主キー: `{受注ID}`）:

| 受注ID | 顧客名   |
|--------|----------|
| 001    | 田中太郎 |
| 002    | 鈴木花子 |

### 第3正規形（3NF）

> **定義**: リレーションが第3正規形であるとは、2NFを満たし、かつすべての非キー属性が候補キーに**非推移的に**関数従属していることをいう。すなわち、推移的関数従属が存在しない。

以下のテーブルを考える。主キーは `{社員ID}` とする。

| 社員ID | 名前     | 部門ID | 部門名 |
|--------|----------|--------|--------|
| 1001   | 田中太郎 | 10     | 開発部 |
| 1002   | 鈴木花子 | 20     | 営業部 |
| 1003   | 佐藤一郎 | 10     | 開発部 |

このテーブルは2NFを満たしている（主キーが単一属性のため部分関数従属は起こりえない）。しかし、`社員ID → 部門ID` かつ `部門ID → 部門名` であるため、`部門名` は `社員ID` に推移的に関数従属している。

3NFに変換するには、推移的関数従属を別のリレーションに分離する。

**社員テーブル**（主キー: `{社員ID}`）:

| 社員ID | 名前     | 部門ID |
|--------|----------|--------|
| 1001   | 田中太郎 | 10     |
| 1002   | 鈴木花子 | 20     |
| 1003   | 佐藤一郎 | 10     |

**部門テーブル**（主キー: `{部門ID}`）:

| 部門ID | 部門名 |
|--------|--------|
| 10     | 開発部 |
| 20     | 営業部 |

### 正規化の過程の図解

```mermaid
graph TD
    UNF["非正規形<br>繰り返しグループ、多値属性を含む"]
    NF1["第1正規形 (1NF)<br>全属性が原子的"]
    NF2["第2正規形 (2NF)<br>部分関数従属を除去"]
    NF3["第3正規形 (3NF)<br>推移的関数従属を除去"]
    BCNF["ボイス・コッド正規形 (BCNF)<br>すべての関数従属の決定項が<br>候補キー"]

    UNF -->|"繰り返しグループを排除"| NF1
    NF1 -->|"部分関数従属する属性を分離"| NF2
    NF2 -->|"推移的関数従属する属性を分離"| NF3
    NF3 -->|"候補キーでない決定項を分離"| BCNF

    style UNF fill:#d62828,color:#fff
    style NF1 fill:#e76f51,color:#fff
    style NF2 fill:#f4a261,color:#000
    style NF3 fill:#2a9d8f,color:#fff
    style BCNF fill:#264653,color:#fff
```

補足として、3NFの上位にはボイス・コッド正規形（BCNF）、さらに第4正規形（4NF）、第5正規形（5NF）が存在する。BCNFは「すべての非自明な関数従属 X → Y について、Xがスーパーキーである」という条件であり、3NFよりも厳密である。実務上は3NFまたはBCNFまで正規化すれば十分なケースが大半である。

### 非正規化のトレードオフ

正規化はデータの整合性を高めるが、万能ではない。正規化を進めるとテーブルが分割されるため、データを取得する際にJOINが増える。JOINは計算コストが高い操作であり、特に大量のデータに対する複雑なJOINはパフォーマンスのボトルネックになりうる。

**非正規化**（denormalization）とは、意図的に正規化の度合いを下げ、冗長なデータを持つことでクエリのパフォーマンスを向上させる手法である。

| 観点 | 正規化 | 非正規化 |
|------|--------|----------|
| データの冗長性 | 低い | 高い |
| 更新時の整合性 | 保ちやすい | 保ちにくい（複数箇所を更新） |
| ストレージ効率 | 高い | 低い |
| 読み取り性能 | JOINが増えて遅くなりうる | JOINが減って速くなりうる |
| 書き込み性能 | 更新対象が少なく速い | 冗長データの更新が必要 |
| 設計の明確さ | 論理構造が明確 | 冗長性の管理が必要 |

非正規化は「まず正規化し、パフォーマンス上の問題が実測で確認された場合に、影響範囲を理解した上で意図的に行う」のが原則である。最初から非正規化した設計を行うと、データの不整合が発生した際に原因の特定が困難になる。

---

## 25.5 ER図（Entity-Relationship Diagram）

### ER図とは

**ER図**（Entity-Relationship Diagram）は、1976年にPeter Chenが提唱したデータモデリング手法であり、データベースの概念設計に広く用いられている。ER図はリレーショナルモデルよりも抽象度の高いレベルでデータ構造を可視化するための道具である。

ER図の構成要素は以下の3つである。

### エンティティ（Entity）

エンティティとは、独立して識別可能な「もの」や「概念」である。リレーショナルモデルではテーブルに対応する。

エンティティには**強エンティティ**と**弱エンティティ**がある。強エンティティは自身の属性だけで一意に識別できるのに対し、弱エンティティは他のエンティティ（所有者エンティティ）との関連なしには一意に識別できない。たとえば「注文明細」は「注文」がなければ識別できないため、弱エンティティの例である。

### リレーションシップ（Relationship）

リレーションシップとは、エンティティ間の関連を表す。「社員は部門に所属する」「顧客が商品を注文する」といった関連がこれにあたる。

### カーディナリティ（Cardinality）

カーディナリティとは、リレーションシップにおいてエンティティが何個ずつ関連するかを示す制約である。主要なカーディナリティは以下の3種類である。

#### 1:1（1対1）

一方のエンティティの1つのインスタンスが、他方のエンティティの最大1つのインスタンスと関連する。

例: 「社員」と「パスポート」の関係。1人の社員が持つパスポートは1つであり、1つのパスポートは1人の社員に対応する。

```mermaid
erDiagram
    EMPLOYEE ||--|| PASSPORT : "保有する"
    EMPLOYEE {
        int employee_id PK
        string name
    }
    PASSPORT {
        string passport_number PK
        int employee_id FK
        date expiry_date
    }
```

#### 1:N（1対多）

一方のエンティティの1つのインスタンスが、他方のエンティティの複数のインスタンスと関連する。最も頻出するカーディナリティである。

例: 「部門」と「社員」の関係。1つの部門には複数の社員が所属するが、1人の社員が所属する部門は1つである。

```mermaid
erDiagram
    DEPARTMENT ||--o{ EMPLOYEE : "所属する"
    DEPARTMENT {
        int department_id PK
        string department_name
    }
    EMPLOYEE {
        int employee_id PK
        string name
        int department_id FK
    }
```

#### M:N（多対多）

両方のエンティティが互いに複数のインスタンスと関連する。

例: 「学生」と「講義」の関係。1人の学生は複数の講義を履修でき、1つの講義には複数の学生が参加する。

M:Nの関係はリレーショナルモデルでは直接表現できないため、**中間テーブル**（交差テーブル、関連テーブルとも呼ばれる）を用いて2つの1:Nの関係に分解する。

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : "履修する"
    COURSE ||--o{ ENROLLMENT : "履修される"
    STUDENT {
        int student_id PK
        string name
    }
    COURSE {
        int course_id PK
        string course_name
        string instructor
    }
    ENROLLMENT {
        int student_id FK
        int course_id FK
        int year
        string grade
    }
```

中間テーブル `ENROLLMENT` は `student_id` と `course_id` の組を主キー（複合キー）として持ち、それぞれが対応するテーブルへの外部キーとなる。また、中間テーブル自体が属性（ここでは `year` や `grade`）を持つこともできる。これは「履修」という関連自体に付随する情報を格納するためである。

### 実践的なER図の例

以下に、簡単なECサイトのデータモデルを示す。

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : "注文する"
    ORDER ||--|{ ORDER_ITEM : "含む"
    PRODUCT ||--o{ ORDER_ITEM : "注文される"
    CATEGORY ||--o{ PRODUCT : "分類する"

    CUSTOMER {
        int customer_id PK
        string name
        string email
        string address
    }
    ORDER {
        int order_id PK
        int customer_id FK
        date order_date
        string status
    }
    ORDER_ITEM {
        int order_id FK
        int product_id FK
        int quantity
        int unit_price
    }
    PRODUCT {
        int product_id PK
        string product_name
        int price
        int category_id FK
    }
    CATEGORY {
        int category_id PK
        string category_name
    }
```

このER図からは以下のことが読み取れる：

- 1人の顧客は0件以上の注文を持つ（1:N）
- 1つの注文は1件以上の注文明細を持つ（1:N、注文明細のない注文は存在しない）
- 商品と注文はM:Nの関係であり、注文明細が中間テーブルとなっている
- 1つのカテゴリには0件以上の商品が属する（1:N）
- `ORDER_ITEM` の `unit_price` は注文時点の商品価格を記録するためのものであり、`PRODUCT` テーブルの `price` とは独立している。これにより、商品の価格が変更されても過去の注文明細の金額は影響を受けない

### ER図からテーブル定義への変換

上記のER図をSQLのテーブル定義に変換すると以下のようになる。

```sql
CREATE TABLE category (
    category_id   INTEGER      PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL
);

CREATE TABLE product (
    product_id   INTEGER      PRIMARY KEY,
    product_name VARCHAR(200) NOT NULL,
    price        INTEGER      NOT NULL CHECK (price >= 0),
    category_id  INTEGER      NOT NULL,
    FOREIGN KEY (category_id) REFERENCES category(category_id)
);

CREATE TABLE customer (
    customer_id INTEGER      PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) NOT NULL UNIQUE,
    address     VARCHAR(500)
);

CREATE TABLE "order" (
    order_id    INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    order_date  DATE    NOT NULL,
    status      VARCHAR(50) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer(customer_id)
);

CREATE TABLE order_item (
    order_id   INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity   INTEGER NOT NULL CHECK (quantity >= 1),
    unit_price INTEGER NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id)   REFERENCES "order"(order_id),
    FOREIGN KEY (product_id) REFERENCES product(product_id)
);
```

`order` はSQLの予約語であるため、テーブル名としてそのまま使う場合は引用符で囲む必要がある（使用するRDBMSによって引用符の種類は異なり、SQL標準ではダブルクォート、MySQLではバッククォートを用いる）。実務上は `orders` のように複数形にして予約語との衝突を避けることが多い。

---

## 25.6 実世界での応用

### RDBMSの選択

リレーショナルモデルを実装したソフトウェアを**RDBMS**（Relational Database Management System）と呼ぶ。代表的なRDBMSには以下がある。

- **PostgreSQL**: オープンソース。SQL標準への準拠度が高く、高度な機能（JSONB、Window関数、CTEなど）を備える
- **MySQL**: オープンソース。Webアプリケーションでの採用実績が極めて多い
- **SQLite**: サーバープロセスを持たず、単一ファイルで動作する軽量なRDBMS。組み込み用途やプロトタイプに適する
- **Oracle Database**: 商用。大規模エンタープライズシステムで広く利用される
- **Microsoft SQL Server**: 商用。Windows環境との親和性が高い

### いつリレーショナルデータベースを選ぶか

リレーショナルデータベースは、以下のような特性を持つデータに特に適している。

- データ間に明確な関連（リレーションシップ）がある
- データの整合性（ACID特性）が重要である
- 複雑な条件での検索やJOINが必要である
- スキーマが比較的安定しており、事前に定義できる

一方、スキーマの柔軟性が求められる場合、大量のデータを分散して格納する必要がある場合、あるいは単純なキー・バリューのアクセスパターンが支配的な場合には、NoSQLデータベース（第27章で扱う）が適することもある。ただし、これは二者択一ではなく、同じシステム内で用途に応じてリレーショナルデータベースとNoSQLデータベースを併用することも一般的である。

---

## まとめ

- **リレーショナルモデル**は、E.F. Coddが1970年に提唱した数学的モデルであり、データをリレーション（テーブル）、タプル（行）、属性（列）として構造化する
- **キー**にはスーパーキー、候補キー、主キー、外部キーがあり、タプルの一意性とリレーション間の参照整合性を保証する
- **SQL**はリレーショナルデータベースを操作する標準言語であり、DDL（テーブル定義）とDML（データ操作）に大別される。JOINは複数のテーブルを関連する列に基づいて結合する操作であり、INNER JOIN、LEFT JOIN、RIGHT JOIN、FULL OUTER JOINがある
- **正規化**はデータの冗長性を排除して更新時異常を防ぐための手法であり、関数従属に基づいて第1正規形、第2正規形、第3正規形と段階的に進める。ただし、読み取り性能のために意図的に非正規化する判断もありうる
- **ER図**はエンティティ、リレーションシップ、カーディナリティを用いてデータ構造を概念レベルで可視化する手法であり、カーディナリティには1:1、1:N、M:Nがある。M:Nの関係は中間テーブルを用いて2つの1:Nに分解する
