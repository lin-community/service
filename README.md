English | [简体中文](README.zh-CN.md) · [Microservices Developer Guide](docs/MICROSERVICES_GUIDE.md)

# service

**Pure-Lin unified microservices runtime backbone (`v0.1.5`)** — connecting `config`, `nacos`, `etcd`, `grpc`, `smart-socket`, `resilience`, `otel`, `prometheus`, and `tls` into one cohesive, zero-`unsafe`, zero-FFI runtime layer (with zero dependency on `tram` so web frameworks layer cleanly on top without cycles).

## Installation

Requires **Lin `>=0.22.0`**.

```toml
[dependencies]
service = { pkg = "lin-community/service", version = "0.1.5" }
```

## Source Layout & Core Modules

```text
service/
└── src/
    ├── chassis.lin              # Lifecycle state machine & 4-layer config loader
    ├── discovery.lin            # ServiceEndpoint, Registry/Discovery DIP traits & MemoryRegistry
    ├── discovery_adapters.lin   # Nacos v2 & etcd v3 registry adapters
    ├── load_balancer.lin        # RoundRobin / LeastInFlight / Weighted LB with outlier ejection
    ├── errors.lin               # Typed microservice error hierarchy
    ├── mtls_policy.lin          # Zero-trust TLS 1.3 + PQ hybrid mTLS policy
    ├── resilient_client.lin     # TokenBucket / CircuitBreaker / Bulkhead / Retry caller
    ├── telemetry.lin            # Prometheus Golden Signals & W3C traceparent
    └── service_test.lin         # Unit & adversarial test suite
```

| Module | File | Capabilities |
| :--- | :--- | :--- |
| **Chassis & Layered Config** | `src/chassis.lin` | `ServiceChassis` lifecycle state machine (`Starting -> Ready -> Draining -> Stopped`), 4-layer config loader (`Defaults < TOML < Env < Overrides`, secret redaction, `prod` fail-closed validation), LIFO graceful drain hooks. |
| **Discovery & Load Balancing** | `src/discovery.lin`, `src/discovery_adapters.lin`, `src/load_balancer.lin` | Unified `ServiceRegistry` & `ServiceDiscovery` DIP traits, `NacosRegistryAdapter` (`nacos` + `HeartbeatManager`), `EtcdRegistryAdapter` (`etcd` lease + prefix watch), deterministic `MemoryRegistry`, and `ServiceLoadBalancer` (`RoundRobin`, `LeastInFlight`, `Weighted`) with automatic outlier ejection. |
| **Resilient Outbound Governance** | `src/resilient_client.lin` | `ResilientCaller` combining `resilience` `TokenBucket`, `CircuitBreaker`, `Bulkhead`, and bounded jittered `RetryPolicy` with strict `IdempotencyClass` (`SafeIdempotent` vs `NonIdempotent` zero-retry protection), plus `grpc` unary + W3C `traceparent` and bounded `smart-socket` helpers. |
| **Golden Signals & W3C Tracing** | `src/telemetry.lin` | Low-cardinality Prometheus metrics (`service_requests_total`, `service_errors_total`, `service_in_flight_requests`, `service_request_duration_seconds`, `service_registry_healthy_instances`, `service_mtls_handshakes_total`), OpenTelemetry W3C `traceparent` cross-hop propagation, and standardized `/healthz`, `/readyz`, `/metrics` response builders. |
| **Zero-Trust TLS 1.3 mTLS** | `src/mtls_policy.lin` | `MtlsPolicyConfig` enforcing `requireClientAuth = true`, rejecting `insecureSkipVerify = true`, validating Ed25519 cert/key PEM matching and CA trust bundles, with default `X25519MLKEM768` post-quantum hybrid TLS 1.3 support. |

## Verification & Benchmarks

Verified on official `Lin 0.22.0` (`aarch64-macos`):
- `lin fmt --check .`: PASS.
- `lin check --deny-warnings --include-tests .`: `0w`.
- `lin test --no-cache .`, `--opt speed`, and `--race`: **`11/11`** passed.

Benchmarks (`lin bench --opt speed --time 100ms --samples 3 .`, Apple Silicon):

| Benchmark | `0.1.5` Median | `vs pre_opt` (`0.1.4`) | Allocs/op |
| --- | ---: | ---: | ---: |
| `BenchLoadBalancerRoundRobin` | **`813.7 ns`** | **`-5.7%`** | `114 B / 1` |
| `BenchLoadBalancerLeastInFlight` | **`609.9 ns`** | **`-25.7%`** | `113 B / 1` |
| `BenchLoadBalancerWeighted` | **`841.1 ns`** | **`-4.5%`** | `111 B / 1` |
| `BenchResilientCallerFastPath` | **`265.0 ns`** | **`-4.4%`** | **`0 B / 0`** |
| `BenchHealthAndReadyProbes` | **`616.9 ns`** | **`-11.5%`** | `193 B / 4` |
| `BenchEtcdEndpointCodec` | **`237.9 ns`** (`84.2 MB/s`) | **`-11.0%`** | `111 B / 1` |
| `BenchParseMemoryLimitBytes` | **`42.0 ns`** (`136.2 MB/s`) | **`-32.8%`** | **`0 B / 0`** |
| `BenchTelemetryRecordAndSpan` | **`2.9 us`** | **`-10.3%`** | `989 B / 16` |

## Documentation

- [Lin Microservices & Cloud-Native Developer Onboarding Guide (EN)](docs/MICROSERVICES_GUIDE.md)
- [Lin 微服务与云原生开发者接入指南 (中文)](docs/MICROSERVICES_GUIDE.zh-CN.md)

## License

Apache-2.0 — see [LICENSE](LICENSE).
