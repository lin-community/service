English | [简体中文](README.zh-CN.md) · [Microservices Developer Guide](docs/MICROSERVICES_GUIDE.md)

# service-kit

**Pure-Lin unified microservices runtime backbone (`v0.1.0`)** — connecting `config`, `nacos`, `etcd`, `grpc`, `smart-socket`, `resilience`, `otel`, `prometheus`, and `tls` into one cohesive, zero-`unsafe`, zero-FFI runtime layer (with zero dependency on `tram` so web frameworks layer cleanly on top without cycles).

## Installation

Requires **Lin `>=0.22.0`**.

```toml
[dependencies]
service_kit = { pkg = "lin-community/service-kit", version = "0.1.0" }
```

## Source Layout & Core Modules

```text
service-kit/
└── src/
    ├── chassis.lin            # Lifecycle state machine & 4-layer config loader
    ├── discovery.lin          # Nacos / etcd / Memory discovery DIP & load balancer
    ├── errors.lin             # Typed microservice error hierarchy
    ├── mtls_policy.lin        # Zero-trust TLS 1.3 + PQ hybrid mTLS policy
    ├── resilient_client.lin   # TokenBucket / CircuitBreaker / Bulkhead / Retry caller
    ├── telemetry.lin          # Prometheus Golden Signals & W3C traceparent
    └── service_kit_test.lin   # Unit & adversarial test suite
```

| Module | File | Capabilities |
| :--- | :--- | :--- |
| **Chassis & Layered Config** | `src/chassis.lin` | `ServiceChassis` lifecycle state machine (`Starting -> Ready -> Draining -> Stopped`), 4-layer config loader (`Defaults < TOML < Env < Overrides`, secret redaction, `prod` fail-closed validation), LIFO graceful drain hooks. |
| **Discovery & Load Balancing** | `src/discovery.lin` | Unified `ServiceRegistry` & `ServiceDiscovery` DIP traits, `NacosRegistryAdapter` (`nacos` + `HeartbeatManager`), `EtcdRegistryAdapter` (`etcd` lease + prefix watch), deterministic `MemoryRegistry`, and `ServiceLoadBalancer` (`RoundRobin`, `LeastInFlight`, `Weighted`) with automatic outlier ejection. |
| **Resilient Outbound Governance** | `src/resilient_client.lin` | `ResilientCaller` combining `resilience` `TokenBucket`, `CircuitBreaker`, `Bulkhead`, and bounded jittered `RetryPolicy` with strict `IdempotencyClass` (`SafeIdempotent` vs `NonIdempotent` zero-retry protection), plus `grpc` unary + W3C `traceparent` and bounded `smart-socket` helpers. |
| **Golden Signals & W3C Tracing** | `src/telemetry.lin` | Low-cardinality Prometheus metrics (`service_requests_total`, `service_errors_total`, `service_in_flight_requests`, `service_request_duration_seconds`, `service_registry_healthy_instances`, `service_mtls_handshakes_total`), OpenTelemetry W3C `traceparent` cross-hop propagation, and standardized `/healthz`, `/readyz`, `/metrics` response builders. |
| **Zero-Trust TLS 1.3 mTLS** | `src/mtls_policy.lin` | `MtlsPolicyConfig` enforcing `requireClientAuth = true`, rejecting `insecureSkipVerify = true`, validating Ed25519 cert/key PEM matching and CA trust bundles, with default `X25519MLKEM768` post-quantum hybrid TLS 1.3 support. |

## Verification

Verified on `lin 0.22.0-dev` (`aarch64-macos`):
- `lin test --no-cache .`: **`5/5`** across `none` (`1.49s`), `--opt size` (`1.75s`), `--opt speed` (`2.22s`), and `--race` (`2.03s`).
- `lin check --deny-warnings`: `0w` on native `--include-tests` and `x86_64-linux`.

## Documentation

- [Lin Microservices & Cloud-Native Developer Onboarding Guide (EN)](docs/MICROSERVICES_GUIDE.md)
- [Lin 微服务与云原生开发者接入指南 (中文)](docs/MICROSERVICES_GUIDE.zh-CN.md)

## License

Apache-2.0 — see [LICENSE](LICENSE).
