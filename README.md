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

## Docker 运行

```bash
docker build -t springboot-demo:local .
docker run --rm -p 8080:8080 springboot-demo:local
```

应用启动后可访问：

- `http://localhost:8080/`
- `http://localhost:8080/health`

## 测试

```bash
mvn test
```
