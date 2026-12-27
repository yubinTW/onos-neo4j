# onos-neo4j

一個 ONOS 應用程式，把目前的網路拓撲（device、link、host）匯入 Neo4j，方便用圖形方式查詢。

> [!WARNING]
> app 每次連上 Neo4j 時，會先執行 `MATCH (n) DETACH DELETE n` **清空整個資料庫**。請使用專用的 Neo4j。

## 需求

- ONOS 2.1.0
- Neo4j 3.x（使用 Java driver 1.7.5，透過 Bolt 連線）
- JDK 與 Maven（編譯目標為 Java 1.8）
- 使用 `build.sh` 時另需 `expect`，且 `onos`、`onos-app` 指令要在 `PATH` 中

## 編譯與安裝

```bash
mvn clean install
onos-app localhost install! target/yubin-app-1.0-SNAPSHOT.oar
```

`install!` 會安裝並啟用 app。

重新部署時可以用 `./build.sh`，它會編譯、移除舊版、安裝並啟用新版（目標固定為 `localhost`）。

app 沒有把 Neo4j driver 打包進去。如果啟用時出現無法解析 `org.neo4j.driver` 的錯誤，在 ONOS CLI 安裝 driver 後再啟用一次：

```
bundle:install -s wrap:mvn:org.neo4j.driver/neo4j-java-driver/1.7.5
```

## 設定

在 ONOS CLI 執行。**沒有設定密碼時，app 不會連線 Neo4j。**

```
cfg set yubincom.AppComponent neo4jPassword <密碼>
```

| 屬性 | 預設值 | 說明 |
|---|---|---|
| `neo4jUri` | `bolt://127.0.0.1:7687` | Neo4j Bolt 位址 |
| `neo4jUsername` | `neo4j` | 帳號 |
| `neo4jPassword` | 空白 | 密碼 |

若要改 URI 或帳號，請在設定密碼**之前**修改。查看目前設定：`cfg get yubincom.AppComponent`。

設定值沒有加密，能使用 ONOS CLI 或 REST API 的人看得到密碼。

## 資料模型

| 項目 | Neo4j 中的表示 |
|---|---|
| Device | `(:Device {id})` |
| Host | `(:Host {id})` |
| Device 之間的 link | `[:LINK {type}]` |
| Host 與 Device 的連接 | `[:LINK {type: 'EDGE'}]` |

另外會建立一個 `(:Greeting)` 節點，用來確認寫入正常。

在 Neo4j Browser 查看拓撲：

```cypher
MATCH (n) WHERE n:Device OR n:Host RETURN n
```

## 限制

拓撲只在連線時匯入一次，之後的變化**不會自動更新**。停用再啟用 app 可以重新匯入。
