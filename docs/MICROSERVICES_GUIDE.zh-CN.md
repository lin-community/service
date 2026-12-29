# Lin 微服务与云原生开发者接入指南

[English Guide](MICROSERVICES_GUIDE.md)

本指南展示如何以 **`service-kit`** 为统一运行时大动脉，将纯 Lin 云原生生态全链路串联落地——涵盖 **`lin-edge`**（边缘网关）、**`nacos` / `etcd`**（服务注册与配置中心）、**`grpc` / `smart-socket`**（东西向 RPC）、**`tram`**（模块化业务框架）、**`lindb`**（关系型 SQL）、**`lin-redis`**（缓存/Streams/主从）、**`lin-s3`**（对象存储）、**`tls`**（零信任 TLS 1.3 mTLS + `X25519MLKEM768` 抗量子混合协商）与 **`otel` / `prometheus`**（可观测性），全栈**零 `unsafe`**、**零 FFI/CGO**。

## 1. 全栈架构拓扑

```mermaid
flowchart LR
    Client["外部客户端 (HTTPS / HTTP3 / WS)"] --> Edge["lin-edge 边缘网关 (TLS 1.3 / ACME / WAF)"]
    Edge -->|"mTLS + W3C traceparent"| Tram["业务微服务 (tram + service-kit)"]
    Tram -->|"注册 / 心跳 / 健康发现"| Reg["nacos / etcd"]
    Tram -->|"gRPC / smart-socket + resilience + mTLS"| Peer["下游微服务 (service-kit)"]
    Tram -->|"PG Wire v3 + TLS 1.3 mTLS"| DB["lindb (SQL / WAL / MVCC)"]
    Tram -->|"RESP3 + TLS 1.3 mTLS"| Cache["lin-redis (Cache / Streams / PSYNC)"]
    Tram -->|"SigV4 HTTPS mTLS"| S3["lin-s3 (对象存储 / RS4+2)"]
    Tram -->|"GET /metrics"| Prom["Prometheus 采集器"]
    Tram -->|"OTLP/HTTP JSON v1.3"| Otel["OpenTelemetry Collector"]
```

## 2. 最小可运行微服务接入示例

在业务仓 `lin.toml` 引入 `service-kit`：

```toml
[dependencies]
"lin-community/service-kit" = ">=0.1.0"
```

约 45 行代码即可完成 4 层配置校验、生命周期、服务注册与优雅摘流、零信任 mTLS 校验、出站治理与 Golden Signals 可观测接入：

```lin
import otel
import service_kit

pub fun RunOrderService(tomlConfig: String, envMap: Map[String, String]) -> Unit ! service_kit.ServiceKitError {
	// 1. 加载 4 层外置配置（默认值 < TOML < 环境变量 < 显式覆写；prod 强制 fail-closed）
	let cfg = try service_kit.LoadChassisConfig(tomlConfig, "ORDERS_", envMap, [:])
	let chassis = try service_kit.ServiceChassis.New(cfg)

	// 2. 初始化 Golden Signals Prometheus 指标与 OpenTelemetry Tracer
	let tel = try service_kit.ServiceTelemetry.New(cfg.serviceName, cfg.serviceVersion, .None)

	// 3. 注册服务实例并挂载 LIFO 优雅排空钩子（生产环境可无缝替换为 NacosRegistryAdapter / EtcdRegistryAdapter）
	let registry = service_kit.MemoryRegistry.New()
	let selfEp = service_kit.ServiceEndpoint{
		serviceName: cfg.serviceName
		instanceId: cfg.serviceName + "-1"
		host: cfg.bindHost
		port: cfg.bindPort
	}
	try registry.Register(selfEp)
	try chassis.RegisterDrainHook("registry-deregister", () => registry.Deregister(selfEp.serviceName, selfEp.instanceId))

	// 4. 校验零信任 TLS 1.3 mTLS 策略（默认启用 X25519MLKEM768 抗量子混合密钥交换）
	if cfg.requireMtls {
		let mtls = service_kit.MtlsPolicyConfig{
			certPem: cfg.tlsCertPem
			keyPem: cfg.tlsKeyPem
			trustCaPem: cfg.tlsClientCaPem
			serverName: "payments.internal"
		}
		_ = try mtls.BuildServerConfig()
		_ = try mtls.BuildClientConfig()
	}

	// 5. 初始化出站治理管线（熔断 + 令牌桶限流 + 仅幂等重试）与客户端负载均衡器
	let caller = try service_kit.ResilientCaller.New(service_kit.ResilientCallConfig.Default())
	let lb = service_kit.ServiceLoadBalancer.New(.LeastInFlight, 3, 10_000)
	_ = lb

	// 6. 依赖预热完毕后切入 Ready 状态（/readyz 从 503 转为 200 OK）
	try chassis.MarkReady()
	_ = caller
	_ = tel

	// 收到停机信号时：Ready -> Draining（/readyz 立即返 503）-> 按 LIFO 执行排空钩子 -> Stopped
	_ = chassis.Shutdown()
	.Ok(.())
}
```

## 3. 标准端口与配置约定

| 组件 | 默认明文端口 | 默认 TLS 1.3 / mTLS 端口 | 协议与标准端点 |
| :--- | :---: | :---: | :--- |
| **`lin-edge`** | `8080` | `8443` | 边缘反代、TLS 终结、WAF、`/healthz`、`/metrics` |
| **业务服务（`tram` + `service-kit`）** | `8081+`（开发） | `8443+`（生产） | `/healthz`、`/readyz`、`/metrics`、`/_docs`（仅非 prod）、gRPC/HTTP |
| **`nacos`** | `8848` | `9848`（gRPC） | OpenAPI v2 + gRPC 推送 + `HeartbeatManager` |
| **`etcd`** | `2379` | `2379`（TLS 1.3） | HTTP/2 gRPC KV、Lease 租约、前缀 Watch |
| **`lindb`** | `5432` | `5432`（`SSLRequest` 升级 TLS 1.3） | PostgreSQL Wire v3.0 + SCRAM-SHA-256 |
| **`lin-redis`** | `6379` | `6380`（`--tls-listen`） | RESP2/RESP3 + `AUTH` + Streams + `PSYNC` |
| **`lin-s3`** | `9000` | `9443`（`--tls-listen`） | S3 SigV4 API + `/_console` + `/metrics` |

### 4 层配置优先级

1. **内置安全默认值**（`service.env = "dev"`、`service.drain_timeout_ms = 15000`、`tls.require_mtls = false`）
2. **外置配置文件**（`TOML` / `YAML` / `JSON`——严禁将生产密钥提交进代码仓）
3. **环境变量映射**（如 `ORDERS_SERVICE__PORT=8443`、`ORDERS_SERVICE__ENV=prod`、`ORDERS_TLS__REQUIRE_MTLS=true`）
4. **命令行 / 运行时显式覆写**

当 `service.env = "prod"` 时，`ChassisConfig.Validate()` 强制执行 **fail-closed 启动门禁**：
- 拒绝 `service.allow_insecure_debug = true`。
- 强制 `tls.require_mtls = true` 且 `tls.cert_pem`、`tls.key_pem`、`tls.client_ca_pem` 全部非空。
- 在 `redactedSummary` 中自动脱敏 `tls.key_pem`、`auth.secret`、`db.password` 等敏感配置项。

## 4. 安全与零信任 mTLS 核对清单

- [ ] **严禁 `insecureSkipVerify`**：统一通过 `MtlsPolicyConfig.BuildServerConfig()` / `BuildClientConfig()` 构建 TLS 配置，`insecureSkipVerify = true` 将被无条件拒绝。
- [ ] **强制双向认证（`requireClientAuth = true`）**：服务双方均持有由统一网格根 CA（`trustCaPem`）签发的 Ed25519 证书。
- [ ] **默认开启抗量子混合协商**：保持 `enablePostQuantum = true`，纯 Lin 节点间自动协商 `X25519MLKEM768` TLS 1.3。
- [ ] **严格区分幂等性**：对支付扣款、创建订单等非幂等写操作，必须向 `ResilientCaller.ExecuteAt` / `CallGrpcUnary` 传入 `.NonIdempotent`，杜绝超时重试引发写放大风暴。
- [ ] **低基数指标原则**：禁止将用户 ID、原始 SQL 或动态路径拼入 Prometheus 指标名或标签。
- [ ] **跨跳 W3C 链路透传**：入口统一调用 `tel.StartServerSpanFromHeaders(...)`，出站统一调用 `tel.InjectSpanHeaders(span, outboundHeaders)` 保持整条链路 `traceId` 贯通。

## 5. 运维与故障排查清单

| 故障现象 | 常见原因 | 排查与处置 |
| :--- | :--- | :--- |
| 生产环境启动即报 `invalid_config` 退出 | 缺少 mTLS 证书/私钥/CA 或开启了 `allow_insecure_debug` | 检查外置密钥挂载与环境变量，确保三份 PEM 齐全且关闭调试开关。 |
| `/readyz` 返回 `503`，但 `/healthz` 返回 `200` | 服务处于 `.Starting` 预热期或 `.Draining` 优雅停机排空期 | 属预期行为，等待网关/K8s 摘除流量并完成在途请求后平滑退出。 |
| 出站调用立即返回 `circuit_open` | 下游连续失败触发 `BreakerOptions.failureThreshold` 熔断 | 检查下游在 Nacos/etcd 的健康状态与 `/metrics`，冷却 `openTimeoutMs` 后自动半开试探。 |
| 选点返回 `no_healthy_instance` | 注册中心无健康实例或全部节点被 `ServiceLoadBalancer` 临时摘除 | 检查后端 `/readyz` 与 mTLS 证书有效期，异常节点冷却 `ejectDurationMs` 后自动恢复探测。 |
| mTLS 握手失败（`tls_policy_violation` 或 TLS alert） | 对端未携带客户端证书、证书过期或 `serverName` 与证书 SAN 不匹配 | 核对双方 `trustCaPem` 一致性及服务端证书 SAN 是否覆盖 `MtlsPolicyConfig.serverName`。 |
