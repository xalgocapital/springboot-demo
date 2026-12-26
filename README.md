# springboot-demo

一个基础的 Spring Boot Web 项目，使用 Java 17、Spring Boot 和 Maven。

## 接口

- `GET /`：返回欢迎信息
- `GET /health`：返回服务健康状态

## 运行

确保已安装 JDK 17+ 与 Maven 3.6+：

```bash
mvn spring-boot:run
```

应用默认运行于 `http://localhost:8080`。

## 测试

```bash
mvn test
```
