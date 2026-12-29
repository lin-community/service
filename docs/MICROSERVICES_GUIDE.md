# Lin Microservices & Cloud-Native Developer Onboarding Guide

[中文版指南](MICROSERVICES_GUIDE.zh-CN.md)

This guide shows how to compose **`service-kit`** with the pure-Lin cloud-native ecosystem — **`lin-edge`** (edge gateway), **`nacos` / `etcd`** (service discovery & config), **`grpc` / `smart-socket`** (east-west RPC), **`tram`** (modular web services), **`lindb`** (relational SQL), **`lin-redis`** (cache/streams/pubsub), **`lin-s3`** (object storage), **`tls`** (zero-trust TLS 1.3 mTLS + PQ hybrid `X25519MLKEM768`), and **`otel` / `prometheus`** (observability) — with **zero `unsafe`** and **zero FFI/CGO**.

## 1. End-to-End Architecture

```mermaid
flowchart LR
    Client["External Client (HTTPS / HTTP3 / WS)"] --> Edge["lin-edge Gateway (TLS 1.3 / ACME / WAF)"]
    Edge -->|"mTLS + W3C traceparent"| Tram["Business Service (tram + service-kit)"]
    Tram -->|"Register / Heartbeat / Discover"| Reg["nacos / etcd"]
    Tram -->|"gRPC / smart-socket + resilience + mTLS"| Peer["Downstream Microservice (service-kit)"]
    Tram -->|"PG Wire v3 + TLS 1.3 mTLS"| DB["lindb (SQL / WAL / MVCC)"]
    Tram -->|"RESP3 + TLS 1.3 mTLS"| Cache["lin-redis (Cache / Streams / PSYNC)"]
    Tram -->|"SigV4 HTTPS mTLS"| S3["lin-s3 (Object Storage / RS4+2)"]
    Tram -->|"GET /metrics"| Prom["Prometheus Scraper"]
    Tram -->|"OTLP/HTTP JSON v1.3"| Otel["OpenTelemetry Collector"]
```

## 2. Minimal Runnable Service Bootstrap

Add `service-kit` to your service's `lin.toml`:

```toml
[dependencies]
"lin-community/service-kit" = ">=0.1.0"
```

Bootstrap lifecycle, 4-layer config, discovery, resilient outbound calls, zero-trust mTLS, and Golden Signals telemetry in ~45 lines:

```lin
import otel
import service_kit

pub fun RunOrderService(tomlConfig: String, envMap: Map[String, String]) -> Unit ! service_kit.ServiceKitError {
	// 1. Load 4-layer externalized config (Defaults < TOML < Env < Overrides; prod fail-closed)
	let cfg = try service_kit.LoadChassisConfig(tomlConfig, "ORDERS_", envMap, [:])
	let chassis = try service_kit.ServiceChassis.New(cfg)

	// 2. Initialize Golden Signals Prometheus + OpenTelemetry tracer
	let tel = try service_kit.ServiceTelemetry.New(cfg.serviceName, cfg.serviceVersion, .None)

	// 3. Register service instance & attach LIFO graceful drain hook
	let registry = service_kit.MemoryRegistry.New() // Swap with NacosRegistryAdapter or EtcdRegistryAdapter in prod
	let selfEp = service_kit.ServiceEndpoint{
		serviceName: cfg.serviceName
		instanceId: cfg.serviceName + "-1"
		host: cfg.bindHost
		port: cfg.bindPort
	}
	try registry.Register(selfEp)
	try chassis.RegisterDrainHook("registry-deregister", () => registry.Deregister(selfEp.serviceName, selfEp.instanceId))

	// 4. Configure zero-trust TLS 1.3 mTLS policy (X25519MLKEM768 PQ hybrid enabled by default)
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

	// 5. Outbound resilient governance (circuit breaker + rate limit + idempotent-only retry)
	let caller = try service_kit.ResilientCaller.New(service_kit.ResilientCallConfig.Default())
	let lb = service_kit.ServiceLoadBalancer.New(.LeastInFlight, 3, 10_000)
	_ = lb

	// 6. Flip /readyz from 503 -> 200 OK once listeners & deps are warm
	try chassis.MarkReady()
	_ = caller
	_ = tel

	// On shutdown (SIGTERM/SIGINT): transitions Ready -> Draining (/readyz=503) -> runs LIFO hooks -> Stopped
	_ = chassis.Shutdown()
	.Ok(.())
}
```

## 3. Standard Port & Configuration Conventions

| Component | Default Plain Port | Default TLS 1.3 / mTLS Port | Standard Endpoints / Protocol |
| :--- | :---: | :---: | :--- |
| **`lin-edge`** | `8080` | `8443` | Edge reverse proxy, TLS termination, WAF, `/healthz`, `/metrics` |
| **Business Service (`tram` + `service-kit`)** | `8081+` (dev) | `8443+` (prod) | `/healthz`, `/readyz`, `/metrics`, `/_docs` (dev only), gRPC/HTTP |
| **`nacos`** | `8848` | `9848` (gRPC) | OpenAPI v2 + gRPC push + `HeartbeatManager` |
| **`etcd`** | `2379` | `2379` (TLS 1.3) | HTTP/2 gRPC KV, Lease, Prefix Watch |
| **`lindb`** | `5432` | `5432` (`SSLRequest` -> TLS 1.3) | PostgreSQL Wire v3.0 + SCRAM-SHA-256 |
| **`lin-redis`** | `6379` | `6380` (`--tls-listen`) | RESP2/RESP3 + `AUTH` + Streams + `PSYNC` |
| **`lin-s3`** | `9000` | `9443` (`--tls-listen`) | S3 SigV4 API + `/_console` + `/metrics` |

### 4-Layer Configuration Precedence

1. **Built-in Safe Defaults** (`service.env = "dev"`, `service.drain_timeout_ms = 15000`, `tls.require_mtls = false`)
2. **External Config File** (`TOML` / `YAML` / `JSON` — never commit production secrets into source!)
3. **Environment Variables** (`<PREFIX>SERVICE__PORT=8443`, `<PREFIX>SERVICE__ENV=prod`, `<PREFIX>TLS__REQUIRE_MTLS=true`)
4. **Explicit CLI / Runtime Overrides**

In `service.env = "prod"`, `ChassisConfig.Validate()` enforces **fail-closed** startup:
- Rejects `service.allow_insecure_debug = true`.
- Requires `tls.require_mtls = true` and non-empty `tls.cert_pem`, `tls.key_pem`, and `tls.client_ca_pem`.
- Redacts `tls.key_pem`, `auth.secret`, `db.password`, and standard sensitive keys in `redactedSummary`.

## 4. Security & Zero-Trust mTLS Checklist

- [ ] **Zero `insecureSkipVerify`**: Always construct TLS configs through `MtlsPolicyConfig.BuildServerConfig()` / `BuildClientConfig()`; `insecureSkipVerify = true` is rejected unconditionally.
- [ ] **Mandatory Mutual TLS (`requireClientAuth = true`)**: Both server and client present CA-signed Ed25519 certificates verified against the shared Mesh CA (`trustCaPem`).
- [ ] **Post-Quantum Readiness**: Leave `enablePostQuantum = true` (default) to negotiate `X25519MLKEM768` hybrid TLS 1.3 automatically between pure-Lin peers.
- [ ] **Idempotency Classification**: Pass `.NonIdempotent` to `ResilientCaller.ExecuteAt` / `CallGrpcUnary` for payment, order-creation, or debit RPCs so transient timeouts NEVER cause duplicate mutations.
- [ ] **Low-Cardinality Metrics**: Never attach user IDs, raw SQL strings, or URLs with dynamic IDs to Prometheus metric names/labels.
- [ ] **Cross-Hop W3C Trace Propagation**: Call `tel.StartServerSpanFromHeaders(...)` on every inbound request and `tel.InjectSpanHeaders(span, outboundHeaders)` on every outbound HTTP/gRPC call.

## 5. Operations & Troubleshooting Playbook

| Symptom | Root Cause | Remediation |
| :--- | :--- | :--- |
| Service exits on startup in `prod` with `invalid_config` | Missing mTLS PEM/CA or `allow_insecure_debug = true` | Provide valid `tls.cert_pem`, `tls.key_pem`, `tls.client_ca_pem` via external secret mount/env and disable debug flags. |
| `/readyz` returns `503` while `/healthz` returns `200` | Service is still `.Starting` (warming pools) or `.Draining` (graceful shutdown) | Expected behavior — Kubernetes/load balancer stops routing new traffic while in-flight requests finish cleanly. |
| Outbound calls fail immediately with `circuit_open` | Downstream crossed `BreakerOptions.failureThreshold` | Inspect downstream health in Nacos/etcd & `/metrics`; breaker automatically probes half-open after `openTimeoutMs`. |
| Outbound calls fail with `no_healthy_instance` | All instances marked unhealthy in registry or temporarily ejected by `ServiceLoadBalancer` | Check backend `/readyz` and network mTLS cert expiry; ejected endpoints recover automatically after `ejectDurationMs`. |
| mTLS handshake rejected (`tls_policy_violation` / alert) | Client missing cert, expired cert, or wrong `serverName` SAN | Verify certificate SAN matches `MtlsPolicyConfig.serverName` and both sides share `trustCaPem`. |
