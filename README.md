
# `artifact-relay` - federated dependency caching system

[![Release](https://img.shields.io/github/v/release/artifact-relay/engine.svg)](https://github.com/artifact-relay/engine/releases)
[![CI Status](https://img.shields.io/github/actions/workflow/status/artifact-relay/engine/test.yml?branch=main&label=tests)](https://github.com/artifact-relay/engine/actions)
[![Weekly Downloads](https://img.shields.io/npm/dw/artifact-relay.svg)](https://www.npmjs.com/package/artifact-relay)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Docker Pulls](https://img.shields.io/docker/pulls/artifactrelay/daemon.svg)](https://hub.docker.com/r/artifactrelay/daemon)

Minimal dependency mirror daemon enabling localized module caching without persistent storage requirements. Functions as invisible interceptor between client tooling and remote repositories, retaining transient snapshots for recurring retrieval operations.

<p align="center"><img src="https://cdn.artifact-relay.io/visuals/topology-diagram.png" width="720"></p>

## Core Applications

**Enterprise Module Hosting**

Teams needing closed-source library deployment while preserving npm protocol adherence. Facilitates transparent blending of proprietary artifacts with community dependencies without disrupting developer ergonomics.

Consult [internal library patterns](#internal-library-patterns) for deployment approaches.

**Remote Repository Optimization**

Cluster environments gain substantial benefit from proximity-based retention to reduce upstream bandwidth consumption. Mitigates reliance on external registry resilience while accelerating fetch operations across geographically dispersed nodes.

Implementation covered in [upstream caching strategies](#upstream-caching-strategies) section.

**Module Modification**

Selective alteration of community libraries without mainline contribution obligations. Beneficial for emergency patches during vendor incident response or sustaining divergent internal branches.

Explore [dependency override methods](#dependency-override-methods) for technical details.

## Initial Setup

```bash
# System-wide installation
npm install -g artifact-relay

# Launch daemon (auto-generates relay.conf)
artifact-relay init

# Point npm toolchain
npm config set registry http://localhost:5874/

# Optional: TLS certificate chain for secure transport
npm config set cafile /path/to/chain.pem
```

Navigate to [http://localhost:5874/](http://localhost:5874/) for query interface and metadata inspection.

### Containerized Runtime

Pre-built images available via Docker Hub:
```bash
docker pull artifactrelay/daemon:stable
docker run -d -p 5874:5874 -v /data/cache:/opt/artifact-relay artifactrelay/daemon
```

### Automation Tooling

**Ansible Role**
```yaml
- hosts: relay_clusters
  roles:
    - role: artifact-relay.daemon
      version: "3.1.2"
```

**Terraform Resource**
```hcl
module "artifact_relay" {
  source  = "artifact-relay/daemon/gcp"
  version = "2.0.1"
}
```

**Kubernetes Chart**
```bash
helm repo add artifact-relay https://helm.artifact-relay.io
helm install relay-node artifact-relay/daemon
```

## Runtime Configuration

Daemon bootstrap creates `relay.conf` with optimal presets. Dynamic reconfiguration supported through SIGUSR1 signal or management API.

Comprehensive tuning options available in [configuration manual](https://docs.artifact-relay.io/reference/).

## Identity Management

```bash
# Register identity
npm adduser --registry http://localhost:5874/

# Authentication tokens stored with argon2id hashing
# Hardware key support via WebAuthn protocol
```

## Internal Library Patterns

Establish prefix conventions for organizational modules (example: `@corp/shared-toolkit`) to ensure unambiguous distinction between external and internal artifacts.

Permission boundaries defined through declarative rules in `relay.conf`:
```toml
[[artifacts]]
  match = "@corp/*"
  read = ["$verified"]
  write = ["developers", "automation"]
```

## Upstream Caching Strategies

Invisible delegation to remote repositories with selective persistence. Artifacts retrieved on initial request and cached locally for future operations.

**Operational modes:**
- Empty cache: Proxy request to remote (registry.npmjs.org, GitHub packages, etc.)
- Populated cache: Return from local filesystem
- Remote failure: Deliver cached version with degradation headers

Fault tolerance customizable through backoff configuration and circuit breaker logic.

## Dependency Override Methods

**Sustained Fork Pattern:**

Disable remote synchronization for targeted artifacts by nullifying proxy directives:
```toml
[[artifacts]]
  match = "deprecated-lib"
  upstream = []  # Block remote fallback
```

Deploy modified edition with elevated semver to prevent collision scenarios.

**Transient Patch Pattern:**

Leverage prerelease tags to preserve eventual consistency:
```bash
# Remote: deprecated-lib@1.8.3
# Modified: deprecated-lib@1.8.4-patch.1
npm publish --tag emergency
```

Client installations automatically transition to upstream when maintainer ships `1.8.4` stable.

## Capability Overview

| Feature | Implementation | Details |
|---------|----------------|---------|
| Artifact retrieval | ✅ Complete | Universal client compatibility |
| Artifact deployment | ✅ Complete | Protocol-agnostic uploads |
| Version marking | ✅ Complete | Deprecation metadata relay |
| Artifact removal | ✅ Complete | Policy-driven retention |
| Tag manipulation | ⚠️ Limited | Stable/beta channels only |
| Discovery operations | ✅ Complete | Web portal + CLI extension |
| Rating operations | ❌ Deferred | Minimal private use case |
| Namespace routing | ✅ Complete | Multi-origin configuration |

## Persistence Layer

Filesystem-native retention removes database infrastructure burden. Standard hierarchy:
```
cache/
├── tarballs/      # Compressed artifacts
├── manifests/     # Version metadata
└── credentials/   # Identity store (encrypted)
```

Cloud-native backends (AWS S3, Cloudflare R2, MinIO) available through adapter interface. Reference [storage adapter guide](https://docs.artifact-relay.io/adapters/).

## Comparative Analysis

**Repository-based flows** (`git+https://` protocol)  
Constraints: Coarse version semantics, degraded `npm outdated` behavior, monorepo path limitations

**Managed platforms** (JFrog, Sonatype, CloudSmith)  
Considerations: Infrastructure overhead versus capability depth, subscription economics for SaaS variants

**Cache-only implementations** (npm-lazy-mirror, npm-quick-cache)  
Coverage: Read-path optimization excluding publish workflows

**Legacy tools** (npm-proxy-cache, registry-static)  
Maintenance: Abandoned codebases with protocol drift

Artifact-relay targets pragmatic balance: operational simplicity with enterprise stability.

## Throughput Metrics

Benchmarked on GCP n2-standard-2 (2 vCPU, 8GB RAM):
- Initial fetch operations: ~1.4x upstream latency (protocol translation)
- Cached fetch operations: ~12x upstream improvement
- Parallel request handling: 800+ connections without saturation
- Storage optimization: ~55% reduction via content addressing

## Community Engagement

Bug reports: https://github.com/artifact-relay/engine/issues  
Development documentation: https://docs.artifact-relay.io/dev/  
Core team: maintainers@artifact-relay.io

## Licensing

MIT License - consult [LICENSE](LICENSE) for complete terms.


# PR Merge: 2026-07-29 21:30:25

# PR Update: 2026-07-29 21:30:56
