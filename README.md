# Spring Boot Service Archetype

每次生成一个 Spring Boot 4.2.0 Web 服务，默认编译目标为 Java 17。模板包含 Spring MVC 依赖、应用入口、`application.yaml`、启动测试和可执行 JAR 的构建配置。

## 安装模板

准备 JDK 17 或更新版本以及 Maven 3.9。在本仓库根目录运行 `mvn clean install`。安装时 Maven 会从模板生成示例项目，执行测试和打包，并把 Archetype 注册到本地仓库。

模板坐标为 `com.lonewolfyx:springboot-service-archetype:1.0.0-SNAPSHOT`。

## 生成子模块

进入现有 Maven 工程的根目录，确认根 `pom.xml` 的 `<packaging>` 为 `pom`，然后运行以下命令。Maven 会创建 `order-service/`，在根 POM 中添加 `<module>order-service</module>`，并让子模块继承根 POM。

```sh
mvn -B archetype:generate \
  -DarchetypeCatalog=local \
  -DarchetypeGroupId=com.lonewolfyx \
  -DarchetypeArtifactId=springboot-service-archetype \
  -DarchetypeVersion=1.0.0-SNAPSHOT \
  -DgroupId=com.example \
  -DartifactId=order-service \
  -Dversion=1.0.0-SNAPSHOT \
  -Dpackage=com.example.order
```

将 `groupId`、`artifactId`、`version` 和 `package` 换成服务的坐标和 Java 包名。生成后可在父工程根目录执行 `mvn -pl order-service -am verify`。

生成的子模块在 POM 中定义了 Spring Boot BOM 版本、构建插件版本和 Java 编译目标。如果父工程统一管理这些配置，生成后可按父工程的约定调整子模块 POM。

## 生成独立项目

在没有 `pom.xml` 的目录运行同一条生成命令，再进入 `order-service/` 执行 `mvn verify` 或 `mvn spring-boot:run`。打包后的服务可用 `java -jar target/order-service-1.0.0-SNAPSHOT.jar` 启动。

## 在 GitHub 上分享

源码推送到 GitHub 后，使用者可以克隆仓库并执行 `mvn clean install`，再按上面的命令生成。若希望使用者直接从远程 Maven 仓库获取模板，可以把 Archetype 构件发布到 GitHub Packages 或其他 Maven 仓库，并配置相应的仓库与认证。 [GitHub 的 Maven 注册表文档](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)
