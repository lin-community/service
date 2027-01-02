[English](README.md) | 简体中文 · [微服务开发者接入指南](docs/MICROSERVICES_GUIDE.zh-CN.md)

# service

**纯 Lin 统一微服务运行时大动脉底座（`v0.1.5`）**——将 `config`、`nacos`、`etcd`、`grpc`、`smart-socket`、`resilience`、`otel`、`prometheus` 与 `tls` 收敛为一套零 `unsafe`、零 FFI 的标准微服务底座（不依赖 `tram`，确保上层框架单向分层无环）。

## 安装

要求 **Lin `>=0.22.0`**。

```toml
[dependencies]
service = { pkg = "lin-community/service", version = "0.1.5" }
```

## 目录结构与核心模块

```text
service/
└── src/
    ├── chassis.lin              # 生命周期状态机与 4 层配置加载校验
    ├── discovery.lin            # ServiceEndpoint、注册发现 DIP Trait 与 MemoryRegistry
    ├── discovery_adapters.lin   # Nacos v2 与 etcd v3 注册发现适配器
    ├── load_balancer.lin        # RoundRobin / LeastInFlight / Weighted 负载均衡与异常摘除
    ├── errors.lin               # 强类型微服务错误模型
    ├── mtls_policy.lin          # 零信任 TLS 1.3 + 抗量子混合 mTLS 策略
    ├── resilient_client.lin     # 令牌桶 / 熔断 / 舱壁 / 有界重试出站治理
    ├── telemetry.lin            # Prometheus 黄金信号与 W3C traceparent 追踪
    └── service_test.lin         # 单元与对抗测试套件
```

| 模块 | 文件 | 核心能力 |
| :--- | :--- | :--- |
| **生命周期与分层配置** | `src/chassis.lin` | `ServiceChassis` 状态机（`Starting -> Ready -> Draining -> Stopped`）、4 层配置加载校验（`Defaults < TOML < Env < Overrides`、敏感脱敏、`prod` 强制 fail-closed）、LIFO 优雅排空钩子。 |
| **注册发现与负载均衡** | `src/discovery.lin`, `src/discovery_adapters.lin`, `src/load_balancer.lin` | 统一 `ServiceRegistry` / `ServiceDiscovery` DIP Trait、`NacosRegistryAdapter`（封装 `nacos` 与 `HeartbeatManager`）、`EtcdRegistryAdapter`（封装 `etcd` 租约与前缀监听）、确定性 `MemoryRegistry`，以及带异常节点自动摘除的 `ServiceLoadBalancer`（`RoundRobin` / `LeastInFlight` / `Weighted`）。 |
| **出站韧性治理** | `src/resilient_client.lin` | `ResilientCaller` 串联 `resilience` 令牌桶限流、熔断器、舱壁并发上限与有界抖动重试，严格区分 `IdempotencyClass`（仅对 `SafeIdempotent` 重试，严防非幂等写放大），并内置 `grpc` W3C `traceparent` 透传与 `smart-socket` 有界缓冲辅助。 |
| **黄金信号与链路追踪** | `src/telemetry.lin` | 低基数 Prometheus 指标（`service_requests_total`、`service_errors_total`、`service_in_flight_requests`、`service_request_duration_seconds`、`service_registry_healthy_instances`、`service_mtls_handshakes_total`）、OpenTelemetry W3C `traceparent` 跨跳透传及标准化 `/healthz`、`/readyz`、`/metrics` 响应构造器。 |
| **零信任 TLS 1.3 mTLS** | `src/mtls_policy.lin` | `MtlsPolicyConfig` 强制 `requireClientAuth = true`、无条件拒收 `insecureSkipVerify = true`、校验证书私钥匹配与根 CA 束，默认支持 `X25519MLKEM768` 抗量子混合 TLS 1.3。 |

## 验证结果与基准测试

实测环境：官方 `Lin 0.22.0`（`aarch64-macos`）：
- `lin fmt --check .`：通过。
- `lin check --deny-warnings --include-tests .`：`0w`。
- `lin test --no-cache .`、`--opt speed` 与 `--race`：**`11/11`** 通过。

基准测试（`lin bench --opt speed --time 100ms --samples 3 .`，Apple Silicon）：

| 基准项 | `0.1.5` 中位数 | 相对 `pre_opt`（`0.1.4`） | 每次分配 |
| --- | ---: | ---: | ---: |
| `BenchLoadBalancerRoundRobin` | **`813.7 ns`** | **`-5.7%`** | `114 B / 1` |
| `BenchLoadBalancerLeastInFlight` | **`609.9 ns`** | **`-25.7%`** | `113 B / 1` |
| `BenchLoadBalancerWeighted` | **`841.1 ns`** | **`-4.5%`** | `111 B / 1` |
| `BenchResilientCallerFastPath` | **`265.0 ns`** | **`-4.4%`** | **`0 B / 0`** |
| `BenchHealthAndReadyProbes` | **`616.9 ns`** | **`-11.5%`** | `193 B / 4` |
| `BenchEtcdEndpointCodec` | **`237.9 ns`**（`84.2 MB/s`） | **`-11.0%`** | `111 B / 1` |
| `BenchParseMemoryLimitBytes` | **`42.0 ns`**（`136.2 MB/s`） | **`-32.8%`** | **`0 B / 0`** |
| `BenchTelemetryRecordAndSpan` | **`2.9 us`** | **`-10.3%`** | `989 B / 16` |

## 文档

- [Lin 微服务与云原生开发者接入指南（中文）](docs/MICROSERVICES_GUIDE.zh-CN.md)
- [Lin Microservices & Cloud-Native Developer Onboarding Guide (EN)](docs/MICROSERVICES_GUIDE.md)

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
