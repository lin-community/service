# service-kit

[中文文档](README.zh-CN.md) · [Microservices Developer Guide](docs/MICROSERVICES_GUIDE.md)

**Pure-Lin unified microservices runtime backbone** — connecting `config`, `nacos`, `etcd`, `grpc`, `smart-socket`, `resilience`, `otel`, `prometheus`, and `tls` into one cohesive, zero-`unsafe`, zero-FFI runtime layer (with zero dependency on `tram` so web frameworks layer cleanly on top without cycles).

## Core Modules

| Module | File | Capabilities |
| :--- | :--- | :--- |
| **Chassis & Layered Config** | `src/chassis.lin` | `ServiceChassis` lifecycle state machine (`Starting -> Ready -> Draining -> Stopped`), 4-layer config loader (`Defaults < TOML < Env < Overrides`, secret redaction, `prod` fail-closed validation), LIFO graceful drain hooks. |
| **Discovery & Load Balancing** | `src/discovery.lin` | Unified `ServiceRegistry` & `ServiceDiscovery` DIP traits, `NacosRegistryAdapter` (`nacos` + `HeartbeatManager`), `EtcdRegistryAdapter` (`etcd` lease + prefix watch), deterministic `MemoryRegistry`, and `ServiceLoadBalancer` (`RoundRobin`, `LeastInFlight`, `Weighted`) with automatic outlier ejection. |
| **Resilient Outbound Governance** | `src/resilient_client.lin` | `ResilientCaller` combining `resilience` `TokenBucket`, `CircuitBreaker`, `Bulkhead`, and bounded jittered `RetryPolicy` with strict `IdempotencyClass` (`SafeIdempotent` vs `NonIdempotent` zero-retry protection), plus `grpc` unary + W3C `traceparent` and bounded `smart-socket` helpers. |
| **Golden Signals & W3C Tracing** | `src/telemetry.lin` | Low-cardinality Prometheus metrics (`service_requests_total`, `service_errors_total`, `service_in_flight_requests`, `service_request_duration_seconds`, `service_registry_healthy_instances`, `service_mtls_handshakes_total`), OpenTelemetry W3C `traceparent` cross-hop propagation, and standardized `/healthz`, `/readyz`, `/metrics` response builders. |
| **Zero-Trust TLS 1.3 mTLS** | `src/mtls_policy.lin` | `MtlsPolicyConfig` enforcing `requireClientAuth = true`, rejecting `insecureSkipVerify = true`, validating Ed25519 cert/key PEM matching and CA trust bundles, with default `X25519MLKEM768` post-quantum hybrid TLS 1.3 support. |

## Documentation

- [Lin Microservices & Cloud-Native Developer Onboarding Guide (EN)](docs/MICROSERVICES_GUIDE.md)
- [Lin 微服务与云原生开发者接入指南 (中文)](docs/MICROSERVICES_GUIDE.zh-CN.md)

## License

Apache-2.0 — see [LICENSE](LICENSE).
