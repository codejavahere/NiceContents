# Spring Cloud Alibaba 学习文档

> 适用技术栈：Spring Boot 3.x / Spring Cloud 2023.x / Spring Cloud Alibaba 2023.x 核心组件：Nacos、OpenFeign、Spring Cloud Gateway、Sentinel、Seata 文档更新日期：2026-08-16

## 目录

- [学习路线总览](#学习路线总览)

- [一、微服务与 Spring Cloud Alibaba 生态概述](#一微服务与-spring-cloud-alibaba-生态概述)

- [二、Nacos：注册中心与配置中心](#二nacos注册中心与配置中心)

- [三、OpenFeign：声明式服务调用](#三openfeign声明式服务调用)

- [四、Spring Cloud Gateway：服务网关](#四spring-cloud-gateway服务网关)

- [五、Sentinel：流量控制与熔断降级](#五sentinel流量控制与熔断降级)

- [六、Seata：分布式事务](#六seata分布式事务)

- [七、Eureka与Apollo：注册中心与配置中心的经典方案](#七eureka与apollo注册中心与配置中心的经典方案)

- [八、进阶方向](#八进阶方向)

- [九、版本兼容速查表](#九版本兼容速查表)

- [十、实战练习建议](#十实战练习建议)

---

## 学习路线总览

本文档按照依赖关系由浅入深编排学习顺序。核心思路是：先搭好服务之间互相认识、互相调用的地基，再处理对外入口与流量防护，最后解决跨服务的数据一致性问题。

| 顺序 | 技术 | 定位 | 学习理由 |
| --- | --- | --- | --- |
| 1 | 生态概述 | 全局认知 | 先建立微服务治理的整体视图，明确每个组件解决的问题 |
| 2 | Nacos | 注册中心 + 配置中心 | 一切治理的前提：服务必须先能注册、被发现，配置先能集中管理 |
| 3 | OpenFeign | 服务间调用 | 服务能被发现之后，紧接着要解决"服务之间如何优雅调用" |
| 4 | Gateway | 统一网关 | 内部调用打通后，需要一个统一的外部入口做路由与管控 |
| 5 | Sentinel | 限流熔断 | 流量进来了，就必须考虑过载保护与故障隔离，防止雪崩 |
| 6 | Seata | 分布式事务 | 最难的问题放在最后：跨服务、跨库的数据一致性 |

建议每个组件按"读懂背景 → 跑通官方示例 → 集成进自己的 Demo 工程 → 做故障演练（杀进程、压测）"四步推进。

说明：第七章介绍 Eureka 与 Apollo 这两个上一代经典组件，属于扩展认知内容，用于读懂存量项目、理解技术演进，不影响主线学习顺序。

---

## 一、微服务与 Spring Cloud Alibaba 生态概述

### 技术背景

随着业务规模增长，单体应用逐渐暴露出代码耦合、构建缓慢、发布风险集中、无法按需独立扩容等问题。微服务架构将系统拆分为一组独立部署、独立运行的小型服务，每个服务围绕特定业务能力构建并通过轻量协议通信。Spring Cloud 提供微服务治理的标准抽象，而 Spring Cloud Alibaba 用 Nacos、Sentinel、Seata 等组件给出了经过阿里大规模生产验证的实现。

### 微服务必须解决的核心问题

| 问题域 | 说明 | 对应组件 |
| --- | --- | --- |
| 服务注册与发现 | 实例动态伸缩，调用方如何找到提供方 | Nacos |
| 配置管理 | 配置分散在各服务、改配置要重启 | Nacos Config |
| 服务调用 | 服务之间如何以低耦合方式通信 | OpenFeign + LoadBalancer |
| 统一入口 | 路由、鉴权、限流、跨域的统一管控点 | Spring Cloud Gateway |
| 容错防护 | 防止单点故障级联放大为雪崩 | Sentinel |
| 数据一致性 | 跨服务、跨库事务如何保证 | Seata |
| 链路可观测 | 一次请求跨多个服务如何排查 | Micrometer Tracing / SkyWalking |

### 工程骨架：三个 BOM 一起管

Spring Cloud Alibaba 项目必须严格对齐 Spring Boot、Spring Cloud、Spring Cloud Alibaba 三者的版本。推荐在父工程中通过 BOM 统一管理依赖：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-parent</artifactId>
            <version>3.2.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2023.0.1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-alibaba-dependencies</artifactId>
            <version>2023.0.1.2</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

引入 BOM 之后，各 starter 依赖无需再写版本号。具体版本对应关系请以官方《版本说明》Wiki 为准，不要凭感觉随意搭配。

---

## 二、Nacos：注册中心与配置中心

### 技术背景

微服务多实例部署、地址动态变化，靠人工维护调用地址不现实；配置分散在各服务中，每次修改都要重启才能生效。Nacos 是阿里巴巴开源的服务发现与配置管理平台，提供动态注册发现、健康检查与配置集中管理、动态推送能力，是 Spring Cloud Alibaba 生态的地基组件。

### 2.1 下载与启动服务端

从 Nacos 官方 GitHub Releases 下载发布包，解压后进入 `bin` 目录，以单机模式启动（学习阶段用 standalone 即可）：

```bash
# Windows
startup.cmd -m standalone

# Linux / macOS
sh startup.sh -m standalone
```

启动成功后访问控制台 `http://localhost:8848/nacos`，默认账号密码均为 `nacos`（较新版本首次登录会强制修改密码）。

注意：Nacos 2.x 使用 gRPC 与客户端长通信，除 8848 外还会占用 **9848、9849** 两个端口。如果服务部署在云服务器或有防火墙，需一并放行，否则会出现"控制台能打开但服务注册不上"的诡异问题。

### 2.2 服务注册与发现

在业务服务（例如 order-service）中引入依赖：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

配置文件：

```yaml
spring:
  application:
    name: order-service
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        namespace: dev          # 可选：命名空间 ID，用于环境隔离
        group: DEFAULT_GROUP    # 可选：分组
```

Spring Boot 3 下自动装配即可生效，无需额外注解。启动服务后在 Nacos 控制台「服务管理 → 服务列表」中可以看到实例，实例下线、扩容都会实时反映。

消费方若只想做验证，可以注入 `DiscoveryClient` 查询实例列表；真实项目中一般不手写这块逻辑，而是交给下一章的 OpenFeign + LoadBalancer 自动完成。

### 2.3 配置中心

引入依赖：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

Spring Boot 3 推荐使用 `spring.config.import` 方式拉取远程配置（也可以引入 bootstrap starter 走老方式）：

```yaml
spring:
  application:
    name: order-service
  config:
    import:
      - optional:nacos:order-service.yaml?group=DEFAULT_GROUP&refreshEnabled=true
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        file-extension: yaml
```

三个核心概念务必理解：

- **Namespace（命名空间）**：用于环境隔离，如 dev / test / prod，值是命名空间的 ID 而不是名称。

- **Group（分组）**：同一命名空间下的逻辑分组，默认 `DEFAULT_GROUP`。

- **Data ID**：配置文件的标识，默认约定为 `${spring.application.name}-${spring.profiles.active}.${file-extension}`。

动态刷新：在需要热更新的 Bean 上加 `@RefreshScope`，Nacos 中修改配置后无需重启即可生效：

```java
@RestController
@RefreshScope
public class ConfigController {

    @Value("${order.timeout:30}")
    private int timeout;

    @GetMapping("/timeout")
    public String timeout() {
        return "当前下单超时时间：" + timeout + " 分钟";
    }
}
```

### 2.4 常见问题

- 服务注册失败但控制台正常：优先检查 9848 gRPC 端口是否被防火墙拦截。

- 配置读不到：检查 Data ID、Group、文件后缀与 `spring.config.import` 中写的是否完全一致（包括大小写）。

- `@RefreshScope` 不生效：确认该类是被 Spring 管理的 Bean，且配置项确实通过 `@Value` 或 `@ConfigurationProperties` 注入。

---

## 三、OpenFeign：声明式服务调用

### 技术背景

用 RestTemplate 等 HTTP 客户端调用远程服务时，需要手工拼接 URL、处理序列化与异常，代码冗余且与服务地址强耦合。OpenFeign 是声明式 HTTP 客户端，把远程服务调用变成调用本地接口方法：只需定义接口并加注解，服务发现、负载均衡、编解码全部由框架自动完成。

### 3.1 引入依赖

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
<!-- OpenFeign 依赖 LoadBalancer 完成客户端负载均衡 -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
```

### 3.2 启用并定义调用接口

启动类上加 `@EnableFeignClients`：

```java
@SpringBootApplication
@EnableFeignClients
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

定义 Feign 接口，`name` 就是目标服务在 Nacos 中的服务名：

```java
@FeignClient(name = "product-service", path = "/product")
public interface ProductClient {

    @GetMapping("/{id}")
    Product getById(@PathVariable("id") Long id);

    @PostMapping("/deduct")
    Boolean deductStock(@RequestBody DeductRequest request);
}
```

业务代码中直接注入使用，就像调用本地方法：

```java
@Service
public class OrderService {

    private final ProductClient productClient;

    public OrderService(ProductClient productClient) {
        this.productClient = productClient;
    }

    public Order createOrder(Long productId) {
        Product product = productClient.getById(productId);
        // ... 组装订单
        return order;
    }
}
```

### 3.3 常用配置

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          default:                # 全局配置；也可按服务名单独配置
            connect-timeout: 3000
            read-timeout: 5000
            logger-level: BASIC
      httpclient:
        enabled: true             # 启用 Apache HttpClient 连接池
        max-connections: 200
        max-connections-per-route: 50
```

启用 HttpClient 连接池需额外引入 `io.github.openfeign:feign-httpclient` 依赖。生产环境强烈建议开启连接池并显式设置超时，Feign 默认连接/读取超时在某些版本下偏长，容易拖垮线程。

### 3.4 最佳实践与常见坑

- **参数注解必须写名字**：`@PathVariable("id")`、`@RequestParam("name")` 不要省略 value，否则编译参数名丢失时会报参数绑定错误。

- **接口契约共享**：大型项目中通常把 Feign 接口与 DTO 抽成独立的 `xxx-api` 模块，提供方实现、消费方引用，避免两边定义不一致。

- **复杂对象用 POST + Body**：GET 请求不要传复杂对象，部分网关与客户端对 GET 携带 body 支持不佳。

- **日志级别**：开发期可设为 FULL 观察完整报文，生产环境建议 BASIC 或 NONE。

---

## 四、Spring Cloud Gateway：服务网关

### 技术背景

微服务数量众多，客户端如果直接调用后端服务，会面临入口分散、协议不统一、跨域、鉴权重复实现等问题。Spring Cloud Gateway 是 Spring 官方基于 WebFlux 实现的响应式网关组件，提供统一路由、负载均衡、鉴权、限流、灰度发布等能力，是流量的统一入口。

### 4.1 引入依赖

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
```

**重要**：Gateway 基于 WebFlux 运行，网关工程中不能再引入 `spring-boot-starter-web`，二者技术栈冲突会导致启动失败或行为异常。

### 4.2 路由配置

网关的核心模型是「路由 Route = 断言 Predicate + 过滤器 Filter + 目标 URI」。下面把 `/order/**` 的请求转发到 order-service（`lb://` 表示结合 Nacos 做负载均衡）：

```yaml
spring:
  application:
    name: gateway-service
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
    gateway:
      routes:
        - id: order-route
          uri: lb://order-service
          predicates:
            - Path=/order/**
          filters:
            - AddRequestHeader=X-Request-Source, gateway
        - id: product-route
          uri: lb://product-service
          predicates:
            - Path=/product/**
```

常用断言：`Path`（路径匹配）、`Method`（请求方法）、`Header`、`Query`、`After/Before`（时间窗口）等，可组合使用。常用过滤器：`StripPrefix`（去路径前缀）、`AddRequestHeader`、`PrefixPath`、`RequestRateLimiter`（限流）等。

### 4.3 全局过滤器：统一鉴权示例

```java
@Component
public class AuthGlobalFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = exchange.getRequest().getHeaders().getFirst("token");
        if (!StringUtils.hasText(token)) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete(); // 直接返回 401
        }
        // 实际项目中在此校验 token 并把用户信息写入请求头向下传递
        return chain.filter(exchange);
    }

    @Override
    public int getOrder() {
        return -1; // 数值越小优先级越高
    }
}
```

### 4.4 跨域配置

```yaml
spring:
  cloud:
    gateway:
      globalcors:
        cors-configurations:
          '[/**]':
            allowed-origins: "http://localhost:5173"
            allowed-methods: "*"
            allowed-headers: "*"
            allow-credentials: true
```

### 4.5 常见问题

- 路由不生效：确认服务已注册到 Nacos，且 `uri` 中的服务名与 `spring.application.name` 完全一致。

- 引入 web 依赖后启动报 `Web server failed to start`：移除 `spring-boot-starter-web`。

- 过滤器顺序混乱：用 `getOrder()` 明确排序，鉴权类过滤器应排在业务过滤器之前。

---

## 五、Sentinel：流量控制与熔断降级

### 技术背景

分布式系统中，瞬时流量洪峰或某个下游服务变慢、宕机，都可能拖垮调用链上的所有服务，引发级联雪崩。Sentinel 是阿里巴巴开源的流量治理组件，以「资源」为粒度提供流量控制、熔断降级、系统自适应保护等能力，通过可视化控制台动态配置规则，保障服务整体稳定性。

### 5.1 启动控制台

从官方 Releases 下载 sentinel-dashboard 的 jar 包：

```bash
java -jar sentinel-dashboard-1.8.8.jar
```

控制台默认监听 8080 端口，账号密码均为 `sentinel`。访问 `http://localhost:8080`。

### 5.2 业务服务接入

引入依赖：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

配置：

```yaml
spring:
  cloud:
    sentinel:
      transport:
        dashboard: localhost:8080   # 控制台地址
        port: 8719                  # 客户端与控制台通信端口，被占用会自动 +1
```

注意：Sentinel 控制台是「懒加载」的——服务启动后，**必须先访问一次该服务的接口**，控制台上才会出现该服务及其资源列表。

### 5.3 用 @SentinelResource 定义资源

```java
@Service
public class OrderService {

    @SentinelResource(value = "createOrder",
            blockHandler = "createOrderBlockHandler",
            fallback = "createOrderFallback")
    public Order createOrder(Long productId) {
        // 正常业务逻辑
        return order;
    }

    // 触发流控/熔断规则时进入（BlockException）
    public Order createOrderBlockHandler(Long productId, BlockException ex) {
        throw new RuntimeException("系统繁忙，请稍后再试");
    }

    // 业务异常时进入（Throwable）
    public Order createOrderFallback(Long productId, Throwable t) {
        throw new RuntimeException("下单服务异常，进入降级逻辑");
    }
}
```

两个回调的区别要记牢：`blockHandler` 处理的是 Sentinel 规则触发（限流、熔断、系统保护）；`fallback` 处理的是业务方法自身抛出的异常。方法签名必须与原方法兼容（可多一个 BlockException / Throwable 参数）。

### 5.4 与 OpenFeign 整合

```yaml
spring:
  cloud:
    openfeign:
      sentinel:
        enabled: true
```

```java
@FeignClient(name = "product-service",
        fallbackFactory = ProductClientFallbackFactory.class)
public interface ProductClient {
    @GetMapping("/{id}")
    Product getById(@PathVariable("id") Long id);
}

@Component
public class ProductClientFallbackFactory
        implements FallbackFactory<ProductClient> {

    @Override
    public ProductClient create(Throwable cause) {
        return id -> new Product(id, "降级商品", BigDecimal.ZERO);
    }
}
```

推荐用 `fallbackFactory` 而不是 `fallback`，因为前者能拿到异常原因，便于记录日志、区分降级场景。

### 5.5 与 Gateway 整合

网关工程额外引入：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-alibaba-sentinel-gateway</artifactId>
</dependency>
```

接入后控制台会出现「API 分组」能力，可以把路由聚合为 API 资源，对网关入口做 QPS 限流，配合自定义返回结果（`spring.cloud.sentinel.scg` 配置）给前端友好的限流提示。

### 5.6 规则持久化到 Nacos

控制台里配置的规则默认保存在内存中，服务重启即丢失。生产环境必须做规则持久化，最常用的方案是推送到 Nacos：

```xml
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>sentinel-datasource-nacos</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    sentinel:
      datasource:
        flow:
          nacos:
            server-addr: localhost:8848
            dataId: order-service-flow-rules
            groupId: SENTINEL_GROUP
            data-type: json
            rule-type: flow
```

在 Nacos 中维护 JSON 格式的流控规则，服务端与控制台（需改造为 Nacos 数据源版本）均可修改，客户端实时感知。

### 5.7 核心概念速记

- **资源**：被保护的代码或接口，一切规则围绕资源生效。

- **流控规则**：按 QPS 或并发线程数限流，可配置关联、链路、预热、排队等策略。

- **熔断规则**：按慢调用比例、异常比例、异常数熔断，熔断结束后进入半开状态试探恢复。

- **系统规则**：按 Load、CPU、总 QPS 等做整机保护。

---

## 六、Seata：分布式事务

### 技术背景

微服务拆分后，一个完整的业务往往要跨多个服务、多个数据库，例如"下单"要同时操作订单、库存、账户三个库，任何一个环节失败都需要整体回滚。本地事务只管得住单库，无法保证跨服务数据一致。Seata 是阿里巴巴开源的分布式事务解决方案，提供 AT、TCC、SAGA、XA 多种模式，让开发者以较低侵入成本实现数据一致性。

### 6.1 三个角色

| 角色 | 全称 | 职责 |
| --- | --- | --- |
| TC | Transaction Coordinator | 事务协调器，即 Seata Server，维护全局与分支事务状态，驱动提交或回滚 |
| TM | Transaction Manager | 事务管理器，定义全局事务范围，发起/提交/回滚全局事务（通常是业务入口服务） |
| RM | Resource Manager | 资源管理器，管理分支事务的本地资源，向 TC 注册分支并汇报状态 |

### 6.2 部署 Seata Server

从 Seata 官方 Releases 下载 server 包，修改 `application.yml`，将注册中心与配置中心指向 Nacos：

```yaml
seata:
  config:
    type: nacos
    nacos:
      server-addr: 127.0.0.1:8848
      group: SEATA_GROUP
      namespace: ""
  registry:
    type: nacos
    nacos:
      application: seata-server
      server-addr: 127.0.0.1:8848
      group: SEATA_GROUP
  server:
    service-port: 8091
```

也可以直接用 Docker 快速体验：

```bash
docker run -d --name seata-server -p 8091:8091 seataio/seata-server:2.0.0
```

学习阶段用默认文件配置也能跑通，生产环境务必切换到 Nacos 等注册/配置中心，并配置事务分组的映射关系（`vgroup-mapping`）。

### 6.3 客户端接入

每个参与事务的微服务引入依赖（版本由 Spring Cloud Alibaba BOM 统一管理）：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
</dependency>
```

配置：

```yaml
seata:
  enabled: true
  application-id: order-service
  tx-service-group: default_tx_group
  service:
    vgroup-mapping:
      default_tx_group: default
  registry:
    type: nacos
    nacos:
      server-addr: 127.0.0.1:8848
      group: SEATA_GROUP
```

`tx-service-group`（事务分组）→ `vgroup-mapping` → Seata Server 集群，这条映射链是新手最常踩的坑：三处任何一处对不上，都会报 "no available service" 或找不到 TC。

### 6.4 每个业务库建 undo_log 表（AT 模式）

AT 模式是最常用、侵入最低的模式，要求每个参与事务的数据库中建一张回滚日志表（MySQL 示例）：

```sql
CREATE TABLE IF NOT EXISTS `undo_log`
(
    `branch_id`     BIGINT       NOT NULL COMMENT '分支事务ID',
    `xid`           VARCHAR(128) NOT NULL COMMENT '全局事务ID',
    `context`       VARCHAR(128) NOT NULL COMMENT '上下文，如序列化方式',
    `rollback_info` LONGBLOB     NOT NULL COMMENT '回滚信息（前后镜像）',
    `log_status`    INT          NOT NULL COMMENT '0:正常 1:防御（全局已完成）',
    `log_created`   DATETIME(6)  NOT NULL COMMENT '创建时间',
    `log_modified`  DATETIME(6)  NOT NULL COMMENT '修改时间',
    UNIQUE KEY `ux_undo_log` (`xid`, `branch_id`)
) ENGINE = InnoDB COMMENT = 'AT 模式回滚日志表';
```

### 6.5 使用 @GlobalTransactional

在事务发起方（TM，通常是订单服务）的业务方法上加注解即可，参与方（RM）无需任何注解：

```java
@Service
public class OrderService {

    private final StockClient stockClient;
    private final AccountClient accountClient;
    private final OrderMapper orderMapper;

    public OrderService(StockClient stockClient,
                        AccountClient accountClient,
                        OrderMapper orderMapper) {
        this.stockClient = stockClient;
        this.accountClient = accountClient;
        this.orderMapper = orderMapper;
    }

    @GlobalTransactional(rollbackFor = Exception.class)
    public void placeOrder(OrderDTO dto) {
        // 1. 创建订单（本地事务，RM）
        orderMapper.insert(buildOrder(dto));
        // 2. 远程扣减库存（RM）
        stockClient.deduct(dto.getProductId(), dto.getCount());
        // 3. 远程扣减账户余额（RM）
        accountClient.debit(dto.getUserId(), dto.getAmount());
        // 任意一步抛异常，全局事务自动回滚
    }
}
```

### 6.6 AT 模式原理（一句话版）

一阶段：拦截业务 SQL，自动生成数据修改前镜像（before image）与修改后镜像（after image）写入 undo_log，直接提交本地事务，业务几乎无感知；二阶段：全局提交则异步删除 undo_log，全局回滚则根据 undo_log 生成反向 SQL 做补偿。

### 6.7 模式选型与使用注意

| 模式 | 特点 | 适用场景 |
| --- | --- | --- |
| AT | 自动补偿、无代码侵入 | 绝大多数关系型数据库业务 |
| TCC | Try-Confirm-Cancel，需手写三个接口 | 高性能、强一致的核心链路 |
| SAGA | 长事务，正向服务 + 补偿服务 | 流程长、参与方多的业务 |
| XA | 数据库 XA 协议，强一致 | 对隔离性要求极高的场景 |

注意事项：Seata 有额外性能开销，只在真正需要跨服务一致性的关键链路上使用；全局事务内避免长耗时操作（如发短信、调外部慢接口），否则锁持有时间过长会拖垮吞吐；事务分组映射必须逐环境核对。

---

## 七、Eureka与Apollo：注册中心与配置中心的经典方案

这两个组件不属于 Spring Cloud Alibaba，但理解技术演进、阅读存量项目时绕不开：Eureka 是上一代注册中心的事实标准，Apollo 是配置中心领域的标杆。本章给出与 Nacos 对应的背景与用法，便于对照学习。

### 7.1 Eureka：服务注册中心

#### 技术背景

在 Nacos 流行之前，Eureka 是 Spring Cloud 服务注册与发现的事实标准。它由 Netflix 开源并集成于 Spring Cloud Netflix，提供服务注册、心跳检测与服务发现能力，采用 AP 模型保证可用性。Eureka 2.x 已停止开发、进入维护模式，但大量存量项目仍在使用，其设计思想也深刻影响了后续组件。

#### 搭建注册中心（Server）

新建独立工程，引入服务端依赖：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

启动类上加 `@EnableEurekaServer`：

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

配置（单机模式）：

```yaml
server:
  port: 8761
eureka:
  client:
    register-with-eureka: false   # 自己不注册自己
    fetch-registry: false         # 不拉取注册表
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

启动后访问 `http://localhost:8761` 即为 Eureka 控制台，可以看到已注册的实例与心跳状态。

#### 服务注册与发现（Client）

业务服务引入客户端依赖：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: order-service
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

客户端默认每 30 秒发送一次心跳，服务端连续 90 秒未收到心跳即摘除实例。服务间调用同样通过 OpenFeign + LoadBalancer 完成，用法与 Nacos 场景完全一致——这正是 Spring Cloud 抽象的价值：更换注册中心基本不用改业务代码。

#### 自我保护模式

Eureka 的特色机制：当短时间内大量实例心跳丢失（如网络分区）时，Eureka 会进入自我保护模式，宁可保留可能已失效的实例也不轻易摘除，优先保证可用性（AP 取舍）。生产环境默认开启：

```yaml
eureka:
  server:
    enable-self-preservation: true
```

#### Eureka 与 Nacos 对比

| 维度 | Eureka | Nacos |
| --- | --- | --- |
| 维护状态 | 维护模式，无重大更新 | 社区活跃，持续迭代 |
| CAP 模型 | AP（自我保护） | AP / CP 可切换 |
| 健康检查 | 客户端心跳 | 心跳 + TCP/HTTP 主动探测 |
| 配置管理 | 不支持 | 内置配置中心 |
| 控制台 | 仅服务列表 | 服务 + 配置 + 权限体系 |

### 7.2 Apollo：分布式配置中心

#### 技术背景

Apollo 是携程开源的分布式配置管理平台，解决配置分散在各服务、多环境不一致、修改配置必须重启等痛点。它支持配置集中管理、修改后实时推送生效、环境隔离、灰度发布与完善的权限审计，治理能力精细，是配置中心领域的标杆产品，常与 Eureka 搭配出现在早期微服务项目中。

#### 架构与部署

Apollo 由三部分组成：Config Service 向客户端提供配置读取与变更推送；Admin Service 提供配置增删改接口，供 Portal 调用；Portal 是 Web 管理界面。三者共同依赖 MySQL 存储数据。本地体验可用官方 Quick Start 包一键启动（默认端口：Config Service 8080、Admin Service 8090、Portal 8070）：

```bash
./demo.sh start
```

Portal 访问地址 `http://localhost:8070`，默认账号 apollo / admin。

#### 客户端接入

引入依赖：

```xml
<dependency>
    <groupId>com.ctrip.framework.apollo</groupId>
    <artifactId>apollo-client</artifactId>
    <version>2.3.0</version>
</dependency>
```

在 `application.yml` 中声明应用标识与 Apollo 元数据地址（指向 Config Service），并开启启动阶段加载：

```yaml
app:
  id: order-service
apollo:
  meta: http://localhost:8080
  bootstrap:
    enabled: true        # 启动阶段即加载远程配置
    namespaces: application
```

读取配置的方式与 Spring 原生一致：

```java
@RestController
public class ConfigController {

    @Value("${order.timeout:30}")
    private int timeout;

    @GetMapping("/timeout")
    public String timeout() {
        return "当前下单超时时间：" + timeout + " 分钟";
    }
}
```

监听配置变更：

```java
@Component
public class ConfigWatcher {

    @ApolloConfigChangeListener
    public void onChange(ConfigChangeEvent event) {
        for (String key : event.changedKeys()) {
            ConfigChange change = event.getChange(key);
            System.out.println(key + " 由 " + change.getOldValue()
                    + " 变为 " + change.getNewValue());
        }
    }
}
```

给 Bean 配合 `@RefreshScope` 同样可以实现热更新；若配置在启动早期就要生效（如数据源参数），务必开启 `apollo.bootstrap.enabled`。

#### 核心概念

- **AppId**：应用唯一标识，对应 `app.id`，是配置归属的依据。

- **Env（环境）**：DEV / FAT / UAT / PRO 相互隔离，通过机器环境属性或 JVM 参数 `-Denv=DEV` 指定。

- **Cluster（集群）**：同一环境下的集群维度配置，默认 default，可用于机房级差异化配置。

- **Namespace（命名空间）**：配置的逻辑分组，支持 properties / yml / json 等格式，公共配置可抽成共享 Namespace 供多个应用引用。

#### Apollo 与 Nacos Config 对比

| 维度 | Apollo | Nacos Config |
| --- | --- | --- |
| 定位 | 专职配置中心 | 注册中心 + 配置中心一体 |
| 变更生效 | 实时推送 | 长轮询推送，秒级生效 |
| 灰度发布 | 原生支持，可按实例灰度 | 支持（Beta 发布） |
| 权限审计 | 完善的审批流与操作历史 | 基础权限控制 |
| 部署复杂度 | 三组件 + MySQL，较重 | 单组件起步，较轻 |

### 7.3 选型建议

新项目直接使用 Spring Cloud Alibaba，Nacos 一个组件即可覆盖注册与配置两大需求，部署简单、生态统一。维护存量项目时常见 Eureka + Apollo（或 Hystrix）的组合，本章内容足以支撑读懂与迁移。若团队对配置审批流、灰度发布、审计有强诉求，Apollo 的精细化治理能力依然值得选择。

---

## 八、进阶方向

学完上述六大组件后，可以按需向以下方向深入：

- **分布式链路追踪**：Micrometer Tracing + Zipkin，或国产的 SkyWalking，解决"一次请求跨十几个服务如何定位慢点"的问题。

- **消息驱动与削峰**：Spring Cloud Stream 整合 RocketMQ，实现异步解耦与流量削峰；RocketMQ 事务消息可作为最终一致性的补充方案。

- **高性能 RPC**：Spring Cloud Alibaba 同样支持整合 Dubbo，服务间通信性能优于 HTTP。

- **部署与运维**：Docker 容器化、Kubernetes 编排、Jenkins/GitLab CI 流水线，以及 Nacos 集群、Sentinel 规则持久化、Seata Server 高可用等生产化改造。

## 九、版本兼容速查表

| Spring Cloud Alibaba | Spring Cloud | Spring Boot |
| --- | --- | --- |
| 2023.0.x | 2023.0.x | 3.2.x |
| 2022.0.x | 2022.0.x | 3.0.x / 3.1.x |
| 2021.0.x | 2021.0.x | 2.6.x / 2.7.x |

版本选型铁律：先定 Spring Boot 版本，再查官方《版本说明》反推 Spring Cloud 与 Spring Cloud Alibaba 的对应版本，不要反向搭配。

## 十、实战练习建议

建议用一个 Maven 多模块的电商 Demo 串联全部知识，模块规划：`user-service`（用户）、`product-service`（商品/库存）、`order-service`（订单）、`account-service`（账户）、`gateway-service`（网关）。

练习路径如下：第一步，所有服务注册进 Nacos，配置统一放到 Nacos 配置中心；第二步，order-service 通过 OpenFeign 调用 product 与 account；第三步，gateway-service 作为统一入口对外暴露；第四步，给下单接口配置 Sentinel 流控规则，给 Feign 调用配置熔断降级，并用压测工具验证；第五步，用 Seata 保证"下单—扣库存—扣余额"的整体一致性，故意在某一步抛异常验证回滚效果。

完整跑通并能讲清楚每一步"为什么这么做"，这套技术栈就算入门了。
