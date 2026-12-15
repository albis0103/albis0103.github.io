

## 定義

Maven Wrapper 是隨專案提交的一組腳本與設定檔，讓專案在未安裝 Maven 的環境下，也能以專案指定的 Maven 版本建置。第一次執行 `./mvnw` 時，它會依 `.mvn/wrapper/maven-wrapper.properties` 的 `distributionUrl` 下載對應版本的 Maven，快取到 `~/.m2/wrapper/dists/`，之後直接重用。

解決的問題：

- 開發機與 CI 的 Maven 版本不一致導致建置結果不同
- 新成員或新 CI runner 不需先手動安裝 Maven

## 檔案結構

```
project/
├── mvnw                 # Unix/macOS/Linux 腳本
├── mvnw.cmd             # Windows 腳本
└── .mvn/
    └── wrapper/
        └── maven-wrapper.properties   # 指定 Maven 版本
```

`maven-wrapper.properties` 範例：

```properties
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.9.9/apache-maven-3.9.9-bin.zip
```

這幾個檔案都應該 commit 進版本控制。Maven Wrapper 3.3.0 起預設的 `distributionType` 是 `only-script`：不再提交 `maven-wrapper.jar`，改由 `mvnw` 腳本本身下載（依賴 `curl`/`wget`，Windows 用 PowerShell）。

## 產生與升級 Wrapper

```bash
# 為既有專案加入 wrapper（需先有本機 Maven）
mvn wrapper:wrapper

# 指定 Maven 版本
mvn wrapper:wrapper -Dmaven=3.9.9

# 指定 distributionType（only-script / bin / source / script）
mvn wrapper:wrapper -Dtype=only-script
```

升級版本就是重新執行上述指令，或直接修改 `distributionUrl`。Spring Initializr 產生的專案預設已含 wrapper。

## 使用方式

用法與 `mvn` 完全相同，只是把 `mvn` 換成 `./mvnw`（Windows 為 `mvnw.cmd`）：

```bash
./mvnw -v                 # 顯示 Maven 與 JDK 版本（可驗證 wrapper 運作）
```

若出現 `Permission denied`：

```bash
chmod +x mvnw
# 或讓 git 記錄執行權限
git update-index --chmod=+x mvnw
```

## 常用指令

### 生命週期（Lifecycle Phases）

執行某個 phase 會依序執行它之前的所有 phase。

|指令|作用|
|---|---|
|`./mvnw clean`|刪除 `target/`|
|`./mvnw compile`|編譯主程式碼|
|`./mvnw test`|編譯並執行單元測試（Surefire）|
|`./mvnw package`|打包成 jar/war，輸出到 `target/`|
|`./mvnw verify`|執行整合測試與品質檢查（Failsafe 等）|
|`./mvnw install`|安裝產出物到本機 repo `~/.m2/repository`|
|`./mvnw deploy`|部署到遠端 repository|

常見組合：

```bash
./mvnw clean package
./mvnw clean install
```

### 常用參數

```bash
./mvnw clean package -DskipTests           # 編譯測試碼但不執行
./mvnw clean package -Dmaven.test.skip=true # 連測試碼都不編譯
./mvnw test -Dtest=UserServiceTest          # 只跑指定測試類別
./mvnw test -Dtest=UserServiceTest#login    # 只跑指定方法
./mvnw -o package                           # offline 模式
./mvnw -U package                           # 強制更新 SNAPSHOT 與遠端中繼資料
./mvnw -q package                           # 安靜模式
./mvnw -X package                           # debug 輸出
./mvnw -e package                           # 顯示完整錯誤堆疊
./mvnw -P prod package                      # 啟用 profile
./mvnw -T 1C package                        # 平行建置，每核心 1 個 thread
./mvnw -B package                           # batch 模式（CI，無互動、無彩色）
```

### 多模組專案

```bash
./mvnw -pl module-a package          # 只建置指定模組
./mvnw -pl module-a -am package      # 同時建置它所依賴的模組
./mvnw -pl module-a -amd package     # 同時建置依賴它的模組
./mvnw -rf :module-b package         # 從 module-b 繼續（失敗後 resume）
```

### 依賴與專案資訊

```bash
./mvnw dependency:tree                       # 依賴樹
./mvnw dependency:tree -Dincludes=org.slf4j  # 過濾特定 groupId
./mvnw dependency:analyze                    # 找出未使用/未宣告的依賴
./mvnw dependency:resolve                    # 解析並下載依賴
./mvnw help:effective-pom                    # 展開後的有效 POM
./mvnw help:active-profiles                  # 目前啟用的 profile
```

### 版本管理（versions-maven-plugin）

```bash
./mvnw versions:display-dependency-updates   # 檢查依賴有無新版
./mvnw versions:display-plugin-updates       # 檢查 plugin 有無新版
./mvnw versions:set -DnewVersion=1.2.0       # 修改專案版本
./mvnw versions:commit                       # 確認變更（或 versions:revert）
```

### Spring Boot 專案

```bash
./mvnw spring-boot:run                       # 直接啟動應用
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
./mvnw spring-boot:build-image               # 以 Buildpacks 建置 OCI image
```

## 補充

- **JDK 不由 wrapper 管理**：wrapper 只管 Maven 版本，JDK 仍取自 `JAVA_HOME` 或 `PATH`。需要固定 JDK 版本請搭配 toolchains、SDKMAN 或 CI 設定。
- **代理環境**：wrapper 下載走一般 HTTP，內網環境可將 `distributionUrl` 指向公司 Nexus/Artifactory 的鏡像。
- **JVM 參數**：專案層級可寫在 `.mvn/jvm.config`，Maven 命令列預設參數寫在 `.mvn/maven.config`，兩者都會隨專案版本控制。
- **CI**：直接 `./mvnw -B verify` 即可，不需要在 runner 預先安裝 Maven。