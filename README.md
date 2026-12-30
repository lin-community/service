English | [简体中文](README.zh-CN.md) · [Microservices Developer Guide](docs/MICROSERVICES_GUIDE.md)

# service

**Pure-Lin unified microservices runtime backbone (`v0.1.3`)** — connecting `config`, `nacos`, `etcd`, `grpc`, `smart-socket`, `resilience`, `otel`, `prometheus`, and `tls` into one cohesive, zero-`unsafe`, zero-FFI runtime layer (with zero dependency on `tram` so web frameworks layer cleanly on top without cycles).

## Installation

Requires **Lin `>=0.22.0-rc.1`**.

```toml
[dependencies]
service = { pkg = "lin-community/service", version = "^0.1.3" }
```

## Source Layout & Core Modules

```text
service/
└── src/
    ├── chassis.lin            # Lifecycle state machine & 4-layer config loader
    ├── discovery.lin          # Nacos / etcd / Memory discovery DIP & load balancer
    ├── errors.lin             # Typed microservice error hierarchy
    ├── mtls_policy.lin        # Zero-trust TLS 1.3 + PQ hybrid mTLS policy
    ├── resilient_client.lin   # TokenBucket / CircuitBreaker / Bulkhead / Retry caller
    ├── telemetry.lin          # Prometheus Golden Signals & W3C traceparent
    └── service_test.lin   # Unit & adversarial test suite
```

| Module | File | Capabilities |
| :--- | :--- | :--- |
| **Chassis & Layered Config** | `src/chassis.lin` | `ServiceChassis` lifecycle state machine (`Starting -> Ready -> Draining -> Stopped`), 4-layer config loader (`Defaults < TOML < Env < Overrides`, secret redaction, `prod` fail-closed validation), LIFO graceful drain hooks. |
| **Discovery & Load Balancing** | `src/discovery.lin` | Unified `ServiceRegistry` & `ServiceDiscovery` DIP traits, `NacosRegistryAdapter` (`nacos` + `HeartbeatManager`), `EtcdRegistryAdapter` (`etcd` lease + prefix watch), deterministic `MemoryRegistry`, and `ServiceLoadBalancer` (`RoundRobin`, `LeastInFlight`, `Weighted`) with automatic outlier ejection. |
| **Resilient Outbound Governance** | `src/resilient_client.lin` | `ResilientCaller` combining `resilience` `TokenBucket`, `CircuitBreaker`, `Bulkhead`, and bounded jittered `RetryPolicy` with strict `IdempotencyClass` (`SafeIdempotent` vs `NonIdempotent` zero-retry protection), plus `grpc` unary + W3C `traceparent` and bounded `smart-socket` helpers. |
| **Golden Signals & W3C Tracing** | `src/telemetry.lin` | Low-cardinality Prometheus metrics (`service_requests_total`, `service_errors_total`, `service_in_flight_requests`, `service_request_duration_seconds`, `service_registry_healthy_instances`, `service_mtls_handshakes_total`), OpenTelemetry W3C `traceparent` cross-hop propagation, and standardized `/healthz`, `/readyz`, `/metrics` response builders. |
| **Zero-Trust TLS 1.3 mTLS** | `src/mtls_policy.lin` | `MtlsPolicyConfig` enforcing `requireClientAuth = true`, rejecting `insecureSkipVerify = true`, validating Ed25519 cert/key PEM matching and CA trust bundles, with default `X25519MLKEM768` post-quantum hybrid TLS 1.3 support. |

## Verification & Benchmarks

Verified on official `Lin 0.22.0-rc.1` (`aarch64-macos`):
- `lin fmt --check .`: PASS.
- `lin test --no-cache .` & `--race`: **`11/11`** passed.
- `lin check --deny-warnings --include-tests`: `0w` on `native`, `x86_64-linux`, and `x86_64-windows`.

Benchmarks (`lin bench --opt speed --samples 5 --time 200ms .`, Apple Silicon):

| Benchmark | `0.1.2` | `0.1.3` | Speedup | Allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchLoadBalancerRoundRobin` | `1.9 us` | `914.3 ns` | `2.08x` | `9 -> 1` |
| `BenchLoadBalancerLeastInFlight` | `2.0 us` | `735.4 ns` | `2.72x` | `9 -> 1` |
| `BenchLoadBalancerWeighted` | `2.1 us` | `838.9 ns` | `2.50x` | `9 -> 1` |
| `BenchResilientCallerFastPath` | `1.1 us` | `321.2 ns` | `3.42x` | `5 -> 0` |
| `BenchHealthAndReadyProbes` | `2.1 us` | `624.4 ns` | `3.36x` | `16 -> 4` |
| `BenchEtcdEndpointCodec` | `575.3 ns` | `248.6 ns` | `2.31x` | `3 -> 1` |
| `BenchParseMemoryLimitBytes` | `559.4 ns` | `45.0 ns` | `12.43x` | `4 -> 0` |
| `BenchTelemetryRecordAndSpan` | `6.2 us` | `2.9 us` | `2.14x` | `25 -> 16` |

## Documentation

- [Lin Microservices & Cloud-Native Developer Onboarding Guide (EN)](docs/MICROSERVICES_GUIDE.md)
- [Lin 微服务与云原生开发者接入指南 (中文)](docs/MICROSERVICES_GUIDE.zh-CN.md)

## License

Apache-2.0 — see [LICENSE](LICENSE).
