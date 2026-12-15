
```bash
# 用 Spring Initializr 產生 dispatch-service 專案 (Maven / Java 21 / Spring Boot 4.1.2)
curl -fsS https://start.spring.io/starter.tgz \
  -d type=maven-project \
  -d language=java \
  -d javaVersion=21 \
  -d bootVersion=4.1.2 \
  -d groupId=demo.delivery \
  -d artifactId=web-service \
  -d version=0.0.1-SNAPSHOT \
  -d packageName=demo.delivery.web \
  -d applicationName=WebApplication \
  -d dependencies=web,jdbc,mysql,flyway,actuator,testcontainers \
  -d baseDir=web-service | tar -xzf -
```



用 archetype 產生 common 和 loadtest

這一步必須在根目錄還沒有 pom.xml 時執行。如果根目錄已經有 pom，archetype 會自己去改它。
```bash

for m in common loadtest; do  
./mvnw -B -q archetype:generate \  
-DarchetypeGroupId=org.apache.maven.archetypes \  
-DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 \  
-DgroupId=demo.delivery -DartifactId=$m -Dversion=0.0.1-SNAPSHOT \  
-Dpackage=demo.delivery.$m  
done
```


archetype 只用來建目錄，以及產生 App.java／AppTest.java 當範例測試。它產生的 pom.xml 自己寫死了 JUnit 和外掛版本，B 段會整份換掉。用 archetype 產生 common 和 loadtest
