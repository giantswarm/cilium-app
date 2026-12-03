# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The E2E connectivity test also creates a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the test pods are excepted from the CEL (ValidatingPolicy) versions of the policies too.

## [1.9.1] - 2026-12-03

### Fixed

- Allow DNS egress in the Hubble Relay, Hubble UI and certificate generation network policies, needed where the API server is reached by a DNS name before other policies are installed.

## [1.9.0] - 2026-11-27

### Changed

- Narrow the Hubble Relay, Hubble UI and certificate generation network policies to the flows each component needs.
- The sync normalizes whitespace, final newlines and script modes in the patched chart, so it passes the generic pre-commit hooks.
- E2E tests only: bump `helm.sh/helm/v3` to `v3.22.1` and `golang.org/x/crypto` to `v0.59.0`. Helm `v3.22.1` uses `ProtonMail/go-crypto`, so the test module no longer imports `golang.org/x/crypto/openpgp` ([GO-2026-5932](https://pkg.go.dev/vuln/GO-2026-5932)).

## [1.8.1] - 2026-11-18

### Changed

- Upgrade Cilium to [v1.20.5](https://github.com/cilium/cilium/releases/tag/v1.20.5).
- Tolerate the `node-role.kubernetes.io/etcd` taint in `cilium-operator` and the SPIRE agent, following upstream.

## [1.8.0] - 2026-11-11

### Changed

- Default `operator.rollOutPods` to `true`, so `cilium-operator` restarts when the rendered `cilium-config` changes. The operator reads its config only at startup.

## [1.7.0] - 2026-11-10

### Added

- Support `k8s.apiServerURLs: auto` to enable Cilium's API server failover mode with the API endpoint and the `kubernetes` Service ClusterIP.

### Changed

- Default `authentication.enabled` to `false`, following upstream. With mutual authentication enabled, `cilium-agent` can deadlock during endpoint deletion. Clusters that use SPIRE mutual authentication need to set `authentication.enabled: true`.

## [1.6.2] - 2026-10-26

### Changed

- Upgrade Cilium to [v1.20.4](https://github.com/cilium/cilium/releases/tag/v1.20.4).
- Envoy xDS mode defaults to `split` again, following upstream ([cilium/cilium#49383](https://github.com/cilium/cilium/pull/49383)).
  Since 1.6.0 the chart set `envoy-xds-mode: ads`, which saturates `cilium-agent` CPU under
  CiliumIdentity churn ([cilium/cilium#48548](https://github.com/cilium/cilium/issues/48548)).
  Clusters upgrading from 1.6.x switch from `ads` to `split`. Set `envoy.xdsMode: ads` to keep the old mode.
- Restore upstream `cilium-operator` tolerations instead of tolerating all taints.
- Exclude the Lens namespace label `k8slens-edit-resource-version` from identity computation.

## [1.5.3] - 2026-10-20

### Changed

- Upgrade Cilium to [v1.19.9](https://github.com/cilium/cilium/releases/tag/v1.19.9).
- Exclude the Lens namespace label `k8slens-edit-resource-version` from identity computation.

## [1.6.1] - 2026-09-29

### Changed

- Upgrade Cilium to [v1.20.2](https://github.com/cilium/cilium/releases/tag/v1.20.2).
- Move the team annotation from the legacy `application.giantswarm.io/team` key to
  `io.giantswarm.application.team`, in both this chart and the bundled
  `cilium-giantswarm-cni-customconf` subchart. No template reads `.Chart.Annotations` and no
  template emits a team label, so rendered output is byte-identical.
- Point `home` at this repository instead of `https://cilium.io/`, as the standard requires.
  Upstream remains listed under `sources`.

### Added

- Declare the `io.giantswarm.application.audience` (`all`) and
  `io.giantswarm.application.managed` (`true`) annotations, completing the
  [chart metadata standard](https://docs.giantswarm.io/reference/platform-api/chart-metadata/).

## [1.5.2] - 2026-09-29

### Changed

- Upgrade Cilium to [v1.19.8](https://github.com/cilium/cilium/releases/tag/v1.19.8).

## [1.6.0] - 2026-08-26

### Changed

- Upgrade Cilium to [v1.20.1](https://github.com/cilium/cilium/releases/tag/v1.20.1) from v1.19.7. Please review the upstream [1.20 upgrade notes](https://docs.cilium.io/en/v1.20/operations/upgrade/) before rolling this out.
- Serve the ztunnel image from `gsoci.azurecr.io/giantswarm/cilium-ztunnel` instead of pulling it from upstream. Cilium v1.20 moved this image from `docker.io/istio/ztunnel` to `quay.io/cilium/ztunnel:v1.0.0`, and our mirror carries exactly that digest, so it no longer has to be allow-listed in `sync/unmirrored-images.txt`. Only used by `encryption.type=ztunnel`, which we do not support.

### Removed

- Upstream removed these long-deprecated Helm values in v1.20. None of them are set by this chart's defaults, and because the chart's `values.schema.json` does not reject unknown keys, leftovers in existing values are **silently ignored** rather than rejected — check your values before upgrading:
  - `encryption.strictMode.{enabled,cidr,allowRemoteNodeIdentities}` → use `encryption.strictMode.egress.*`
  - `encryption.ipsec.encryptedOverlay`
  - `clustermesh.enableMCSAPISupport` → use `clustermesh.mcsapi.enabled` (MCS-API is now stable upstream)
  - `clustermesh.apiserver.tls.{server,admin,remote}.{cert,key}` and `clustermesh.apiserver.tls.enableSecrets` → enable auto-generation or pre-create the secrets
  - `hubble.redact.kafka.apiKey` → Kafka-aware L7 policy support and proxylib were removed upstream
  - `preflight.tofqdnsPreCache` → the preflight FQDN poller was removed upstream
  - `hubble.ui.backend.{livenessProbe,readinessProbe}.enabled`

- `sync/patches/certgen/`. Cilium v1.20 ships the `certgen.enforceCAValidityThroughoutLeavesDuration` value and wires `--ca-enforce-validity-throughout-leaves-duration` into both certgen job specs itself, so the Giant Swarm patch that added them became a no-op (it detected this and skipped). The default stays `true` and the rendered job specs are unchanged, so two more patches drop out of `diffs/`.

## [1.5.1] - 2026-08-19

### Changed

- Upgrade Cilium to [v1.19.7](https://github.com/cilium/cilium/releases/tag/v1.19.7).
- Run the E2E test suites automatically on release PRs by adding `.github/release-pr-body.md`.

### Removed

- **Removed the `image.registry` value and the sync patch behind it** ([roadmap#3264](https://github.com/giantswarm/roadmap/issues/3264)). The registry is now part of each image's `repository` value, exactly as upstream ships it, so the chart no longer patches upstream's `cilium.image`/`cilium.operator.image` helpers into a `(list $ <image>)` signature and no longer rewrites all 35 call sites with `sed`. `helm/cilium/templates/_helpers.tpl` and `helm/cilium/templates/cilium-operator/_helpers.tpl` are now byte-identical to upstream, and 15 template patches disappear from `diffs/`.

  Rendered images are unchanged for every image we mirror. To point the chart at a different registry, use upstream's per-image `repository`/`override` values; for whole-cluster registry redirection use the containerd mirrors configured by the `cluster` chart (`global.components.containerd.containerRegistries`), which is how China and air-gapped installations already work. A leftover `image.registry` in existing values is silently ignored.

### Fixed

- Fix four image references that were rendered as unpullable double-prefixed paths, because their `repository` already carried a registry while the removed patch prefixed `image.registry` on top: `gsoci.azurecr.io/ghcr.io/spiffe/spire-server`, `.../spire-agent`, `.../docker.io/library/busybox` (SPIRE mutual authentication) and `.../docker.io/istio/ztunnel` (`encryption.type=ztunnel`). All four now resolve. Latent until now because both features are disabled by default.

### Added

- `sync/verify-images.sh`, run as the last step of `sync/sync.sh` and therefore in CI: renders the chart across four scenarios covering every image-bearing component and fails the sync unless each image is served from `gsoci.azurecr.io/giantswarm/` or is explicitly listed in `sync/unmirrored-images.txt`. It also asserts that every configured image actually appears in a render, so a scenario that stops covering an image fails instead of silently narrowing the check. This replaces the removed patch's `fail` guards, which were the only thing that made image drift visible on an upstream bump.

## [1.5.0] - 2026-07-23

### Changed

- Upgrade Cilium to [v1.19.6](https://github.com/cilium/cilium/releases/tag/v1.19.6).
- Switch Hubble TLS certificate provisioning from `hubble.tls.auto.method: helm` to `cronJob` ([giantswarm#37201](https://github.com/giantswarm/giantswarm/issues/37201)). The helm method minted certificates once and never renewed them, deterministically breaking hubble-relay when the leaf certs (1 year) or the CA (3 years) expired. With the cronJob method a `hubble-generate-certs` CronJob re-issues the leaf certificates every 4 months. **On upgrade, the Helm-owned `cilium-ca`, `hubble-server-certs` and `hubble-relay-client-certs` secrets are deleted and re-created by a one-shot certgen job with a fresh 3-year CA; agents and hubble-relay hot-reload the new certificates without restarts.**
- Wire certgen's `--ca-enforce-validity-throughout-leaves-duration` flag (new value `certgen.enforceCAValidityThroughoutLeavesDuration`, default `true`): the certgen job now fails roughly one year before the CA would no longer cover new leaf certificates, instead of silently issuing leafs that outlive the CA. certgen never rotates an existing CA on its own ([cilium/certgen#500](https://github.com/cilium/certgen/issues/500)).
- Relax `hubble-relay` `podAffinity` to `preferredDuringSchedulingIgnoredDuringExecution` so Karpenter can drain the last cilium-agent-bearing node during upgrades/consolidation instead of getting stuck on a required co-location with cilium.

### Fixed

- Fix rendering of the certgen job specs (`hubble/tls-cronjob` and `clustermesh-apiserver/tls-cronjob`): the image reference was not converted to the Giant Swarm `cilium.image` helper signature because the image-registries sync patch only processed `*.yaml` templates, so enabling the cronJob method failed with `required list, but got "map"`.
- Add NetworkPolicies allowing the `hubble-generate-certs` and `clustermesh-apiserver-generate-certs` certgen pods egress to the Kubernetes API.

## [1.4.5] - 2026-06-17

### Changed

- Upgrade Cilium to [v1.19.5](https://github.com/cilium/cilium/releases/tag/v1.19.5).

## [1.4.4] - 2026-05-18

### Changed

- Upgrade Cilium to [v1.19.4](https://github.com/cilium/cilium/releases/tag/v1.19.4).

## [1.4.3] - 2026-04-16

### Changed

- Upgrade Cilium to [v1.19.3](https://github.com/cilium/cilium/releases/tag/v1.19.3).

## [1.4.2] - 2026-03-24

### Changed

- Upgrade Cilium to [v1.19.2](https://github.com/cilium/cilium/releases/tag/v1.19.2).

## [1.4.1] - 2026-02-18

### Changed

- Upgrade Cilium to [v1.19.1](https://github.com/cilium/cilium/releases/tag/v1.19.1).

## [1.4.0] - 2026-02-10

### Changed

- Upgrade Cilium to [v1.19.0](https://github.com/cilium/cilium/releases/tag/v1.19.0).
- Update chart icon to use Giant Swarm-hosted Cilium icon.

## [1.3.5] - 2026-02-17

### Changed

- Update chart icon to use Giant Swarm-hosted Cilium icon.
- Upgrade Cilium to [v1.18.7](https://github.com/cilium/cilium/releases/tag/v1.18.7).

## [1.3.4] - 2026-01-15

### Changed

- Upgrade Cilium to [v1.18.6](https://github.com/cilium/cilium/releases/tag/v1.18.6).

## [1.3.3] - 2026-01-06

### Changed

- Upgrade Cilium to [v1.18.5](https://github.com/cilium/cilium/releases/tag/v1.18.5).


## [1.3.2] - 2025-11-19

### Changed

- Upgrade Cilium to [v1.18.4](https://github.com/cilium/cilium/releases/tag/v1.18.4).

## [1.3.1] - 2025-09-22

### Changed

- Upgrade Cilium to [v1.18.2](https://github.com/cilium/cilium/releases/tag/v1.18.2).

## [1.3.0] - 2025-09-01

### Changed

- Upgrade Cilium to [v1.18.1](https://github.com/cilium/cilium/releases/tag/v1.18.1).

## [1.2.6] - 2026-01-19

### Changed

- Upgrade Cilium to [v1.17.12](https://github.com/cilium/cilium/releases/tag/v1.17.12).

## [1.2.5] - 2026-01-06

### Changed

- Upgrade Cilium to [v1.17.11](https://github.com/cilium/cilium/releases/tag/v1.17.11).

## [1.2.4] - 2025-11-19

### Changed

- Upgrade Cilium to [v1.17.10](https://github.com/cilium/cilium/releases/tag/v1.17.10).

## [1.2.3] - 2025-08-26

### Changed

- Improve the k8s service host autodiscovery mechanism
- Upgrade Cilium to [v1.17.7](https://github.com/cilium/cilium/releases/tag/v1.17.7).

## [1.2.2] - 2025-07-23

### Changed

- Upgrade Cilium to [v1.17.6](https://github.com/cilium/cilium/releases/tag/v1.17.6).
- Updated E2E tests to use apptest-framework v1.14.0
- Increase Cilium operator resource limits.

### Removed

- Remove deprecated "partial" mode from Kube Proxy Replacement options.

## [1.2.1] - 2025-06-10

### Changed

- Enable conntrack accounting in Cilium agent by default.

## [1.2.0] - 2025-06-02

### Changed

- Re-enable Cilium agent and operator metrics port.
- Add resource requests and limits to Hubble UI and Relay.
- Add resource requests and limits to Cilium Operator.

## [1.1.1] - 2025-05-20

### Changed

- Upgrade Cilium to [v1.17.4](https://github.com/cilium/cilium/releases/tag/v1.17.4).
- Cilium v1.17.4 disables kubernetes api connectivity check for liveness probes. (Upstream PR: https://github.com/cilium/cilium/pull/38703)

## [1.1.0] - 2025-04-28

### Changed

- Upgrade Cilium to [v1.17.3](https://github.com/cilium/cilium/releases/tag/v1.17.3).

## [1.0.0] - 2025-03-20

- Upgrade Cilium to [v1.17.2](https://github.com/cilium/cilium/releases/tag/v1.17.2).
- Remove cleanup kube-proxy patch.
- Identity computation label exclusion list regular expressions. Remove `controller-uid`, since this is excluded by default now.

## [0.32.0] - 2025-03-07

### Changed

- Upgrade Cilium to [v1.17.0](https://github.com/cilium/cilium/releases/tag/v1.17.0).
- Use upstream default value for `prometheus.metrics`.
- Enable Envoy Proxy in standalone DaemonSet.

## [0.31.4] - 2025-05-20

### Changed

- Upgrade Cilium to [v1.16.10](https://github.com/cilium/cilium/releases/tag/v1.16.10).

## [0.31.3] - 2025-04-28

### Changed

- Upgrade Cilium to [v1.16.9](https://github.com/cilium/cilium/releases/tag/v1.16.9).

## [0.31.2] - 2025-03-20

### Changed

- Upgrade Cilium to [v1.16.8](https://github.com/cilium/cilium/releases/tag/v1.16.8).

## [0.31.1] - 2025-03-06

### Changed

- Upgrade Cilium to [v1.16.7](https://github.com/cilium/cilium/releases/tag/v1.16.7).

## [0.31.0] - 2025-01-28

### Changed

- Upgrade Cilium to [v1.16.6](https://github.com/cilium/cilium/releases/tag/v1.16.6).

## [0.30.0] - 2025-01-14

### Changed

- Upgrade Cilium to [v1.16.5](https://github.com/cilium/cilium/releases/tag/v1.16.5).
- Revert back to upstream default of using image digests for container images.

### Removed

- Delete defaultPolicies and extraPolicies templates.

## [0.29.0] - 2024-11-12

### Changed

- Upgrade Cilium to [v1.16.3](https://github.com/cilium/cilium/releases/tag/v1.16.3).

## [0.28.0] - 2024-09-09

### Changed

- Move provider specific custom CNI configuration to subchart.

## [0.27.0] - 2024-08-20

### Changed

- Upgrade Cilium to [v1.16.1](https://github.com/cilium/cilium/releases/tag/v1.16.1).

## [0.26.0] - 2024-08-08

### Changed

- Upgrade Cilium to [v1.16.0](https://github.com/cilium/cilium/releases/tag/v1.16.0).
- Disable digest in all images.
- Improve security defaults for:
  - Hubble UI
  - Hubble Relay
  - Cilium Operator

## [0.25.2] - 2025-01-22

### Changed

- Upgrade cilium to [v1.15.13](https://github.com/cilium/cilium/releases/tag/v1.15.13).

## [0.25.1] - 2024-06-26

### Changed

- Fix regression setting Policy BPF Max map `policyMapMax` back to 65536 from 16384.

## [0.25.0] - 2024-06-19

### Changed

- Upgrade cilium to [v1.15.6](https://github.com/cilium/cilium/releases/tag/v1.15.6).

## [0.24.0] - 2024-04-30

### Changed

- Upgrade cilium to [v1.15.4](https://github.com/cilium/cilium/releases/tag/v1.15.4).

## [0.23.0] - 2024-04-24

### Added

- Cilium ENI mode for CAPA becomes usable with these changes

  - Add security group tag filter for pod network
  - Select subnets from secondary VPC CIDRs

## [0.22.0] - 2024-03-27

### Added

- Add helm values schema.

### Changed

- Add safe-to-evict annotations to Hubble Relay and UI pods.
- Enable deletion of extra network policies.
- Update team label to `cabbage`

## [0.21.0] - 2024-02-29

### Added

- Support CAPA clusters for ENI mode

### Changed

- Use SocketLB on host namespace only.

## [0.20.1] - 2024-02-27

### Changed

- Revert replacing `null` values.

## [0.20.0] - 2024-02-26

### Changed

- Upgrade cilium to `1.15.1`.
- Replace `null` values in `values.yaml` with its actual defaults. Config values with `null` types in the values schema prevented users from changing its values.

## [0.19.2] - 2024-01-22

### Fixed

- Replace `ToServices`/`ToPorts` combination in CiliumNetworkPolicy because of breakage in Cilium v1.14

## [0.19.1] - 2024-01-18

### Changed

- Set container registry to `gsoci.azurecr.io` in values.yaml.

## [0.19.0] - 2024-01-17

### Changed

- Upgrade cilium to `1.14.5`.
- Set default image registry to `gsoci.azurecr.io` in values.yaml.

## [0.18.0] - 2023-11-20

### Changed

- Upgrade cilium to `1.14.3`.

## [0.17.0] - 2023-11-08

### Changed

- Generate cilium chart using our fork and `vendir`.

## [0.16.0] - 2023-10-25

### Changed

- Disable uninstalling the CNI config files and binary when restarting the agent.

## [0.15.0] - 2023-10-24

### Added
- Add EKS support for cilium in ENI mode.

## [0.14.0] - 2023-10-18

### Changed

- Replace condition for PSP CR installation.

## [0.13.0] - 2023-09-26

### Added

- Support removal of previously-deployed default policies by setting `defaultPolicies.enabled=false` and `defaultPolicies.remove=false`

## [0.12.0] - 2023-09-05

### Added

- Support creating `CiliumNetworkPolicy` manifests that allow egress requests to DNS and proxy hosts

### Changed

- Add missing conditional for PSP rendering of default-policies installer job

## [0.11.2] - 2023-09-04

### Fixed

- Reenable BPF metrics

## [0.11.1] - 2023-09-01

### Changed

- Create custom CNI config depending on provider to allow bigger customization.
- Bump all manifests to upstream version 1.13.6.

## [0.11.0] - 2023-07-10

### Changed

- Increased Policy BPF Max map to 65536 from 16384.
- Enabled cilium_bpf_map_pressure metric.
- Excluding PSS labels from cilium identities/policies.
- Excluding Flux labels from cilium identities/policies.
- Excluding Helm labels from cilium identities/policies.
- Excluding job specific labels from cilium identities/policies.

## [0.10.0] - 2023-05-16

### Changed

- Enable PDB for `cilium-operator`.

## [0.9.3] - 2023-04-19

### Changed

- Revert to NetworkPolicy to allow hubble and hubble-relay egress.

## [0.9.2] - 2023-04-13

### Changed

- Change to CiliumNetworkPolicy to allow hubble and hubble-relay.

## [0.9.1] - 2023-04-13

### Added

- Add network policy to allow exposing hubble UI through ingress.

## [0.9.0] - 2023-03-20

### Changed

- Use `image.registry` value as image registry for all containers in the chart.

## [0.8.0] - 2023-03-08

### Changed

- Bump all manifests to upstream version 1.13.
- Enable Hubble
- Enable Monitoring for Agent, Operator and Hubble

## [0.7.0] - 2023-02-10

### Changed

- Enable LocalRedirectPolicy for node-local-cache and kiam.


## [0.6.1] - 2022-11-22

### Changed

- Align Helm chart ownership and CODEOWNERS file.

## [0.6.0] - 2022-11-07

### Changed

- Allow `world` access for pods in `giantswarm` namespace in default policies.
- Enable CiliumLocalRedirectPolicy

## [0.5.0] - 2022-10-18

### Changed

- Updated all templates with changes from upstream release v1.11.9

## [0.4.2] - 2022-10-14

### Fixed

- Updated healthcheck port to match new detault introduced in v1.11.6

## [0.4.1] - 2022-10-14

### Changed

- Bumped default version to v1.11.9

## [0.4.0] - 2022-10-13

### Changed

- Enable prometheus exporters for `agent`, `operator` by default.

## [0.3.1] - 2022-10-10

### Fixed

- Run `cleanup-kube-proxy-iptables` container in cilium agent in privileged mode.
- Use iptables-nft binaries for `cleanup-kube-proxy-iptables` container.

## [0.3.0] - 2022-10-06

### Added

- Add init container that cleans up iptables rules before starting cilium agent.

## [0.2.6] - 2022-07-26

### Changed

- Instead of allowing egress towards all endpoints, by default only allow access to the api server for all pods in `kube-system` and `giantswarm` namespaces.

## [0.2.5] - 2022-07-25

### Changed

- Use retagged images instead of upstream ones.
- Run the default policies creation job in hostNetwork.

## [0.2.4] - 2022-06-29

### Added

- Added the `cilium-create-default-policies` Job as a post-upgrade hook

## [0.2.3] - 2022-06-21

### Fixed

- Typo in PSP

## [0.2.2] - 2022-06-21

### Fixed

- Added missing PSP property for hubble

## [0.2.1] - 2022-06-06

### Added

- Add NetworkPolicy to allow ingress traffic towards hubble proxy.

## [0.2.0] - 2022-05-02

### Added

- Add Job to create default ingress and egress policies.
- Add PSP for hubble-relay.

## [0.1.1] - 2022-04-07

### Fixed

- Fix the version in notes.

### Added

- PodSecurityPolicies

## [0.1.0] - 2022-03-25

[Unreleased]: https://github.com/giantswarm/cilium-app/compare/v1.9.1...HEAD
[1.9.1]: https://github.com/giantswarm/cilium-app/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/giantswarm/cilium-app/compare/v1.8.1...v1.9.0
[1.8.1]: https://github.com/giantswarm/cilium-app/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/giantswarm/cilium-app/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/giantswarm/cilium-app/compare/v1.6.2...v1.7.0
[1.6.2]: https://github.com/giantswarm/cilium-app/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/giantswarm/cilium-app/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/giantswarm/cilium-app/compare/v1.5.1...v1.6.0
[1.5.3]: https://github.com/giantswarm/cilium-app/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/giantswarm/cilium-app/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/giantswarm/cilium-app/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/giantswarm/cilium-app/compare/v1.4.5...v1.5.0
[1.4.5]: https://github.com/giantswarm/cilium-app/compare/v1.4.4...v1.4.5
[1.4.4]: https://github.com/giantswarm/cilium-app/compare/v1.4.3...v1.4.4
[1.4.3]: https://github.com/giantswarm/cilium-app/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/giantswarm/cilium-app/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/giantswarm/cilium-app/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/giantswarm/cilium-app/compare/v1.3.5...v1.4.0
[1.3.5]: https://github.com/giantswarm/cilium-app/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/giantswarm/cilium-app/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/giantswarm/cilium-app/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/giantswarm/cilium-app/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/giantswarm/cilium-app/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/giantswarm/cilium-app/compare/v1.2.6...v1.3.0
[1.2.5]: https://github.com/giantswarm/cilium-app/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/giantswarm/cilium-app/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/giantswarm/cilium-app/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/giantswarm/cilium-app/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/giantswarm/cilium-app/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/giantswarm/cilium-app/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/giantswarm/cilium-app/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/giantswarm/cilium-app/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/giantswarm/cilium-app/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/cilium-app/compare/v0.32.0...v1.0.0
[0.32.0]: https://github.com/giantswarm/cilium-app/compare/v0.31.4...v0.32.0
[0.31.4]: https://github.com/giantswarm/cilium-app/compare/v0.31.3...v0.31.4
[0.31.3]: https://github.com/giantswarm/cilium-app/compare/v0.31.2...v0.31.3
[0.31.2]: https://github.com/giantswarm/cilium-app/compare/v0.31.1...v0.31.2
[0.31.1]: https://github.com/giantswarm/cilium-app/compare/v0.31.0...v0.31.1
[0.31.0]: https://github.com/giantswarm/cilium-app/compare/v0.30.0...v0.31.0
[0.30.0]: https://github.com/giantswarm/cilium-app/compare/v0.29.0...v0.30.0
[0.29.0]: https://github.com/giantswarm/cilium-app/compare/v0.28.0...v0.29.0
[0.28.0]: https://github.com/giantswarm/cilium-app/compare/v0.27.0...v0.28.0
[0.27.0]: https://github.com/giantswarm/cilium-app/compare/v0.26.0...v0.27.0
[0.26.0]: https://github.com/giantswarm/cilium-app/compare/v0.25.2...v0.26.0
[0.25.2]: https://github.com/giantswarm/cilium-app/compare/v0.25.1...v0.25.2
[0.25.1]: https://github.com/giantswarm/cilium-app/compare/v0.25.0...v0.25.1
[0.25.0]: https://github.com/giantswarm/cilium-app/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/giantswarm/cilium-app/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/giantswarm/cilium-app/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/giantswarm/cilium-app/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/giantswarm/cilium-app/compare/v0.20.1...v0.21.0
[0.20.1]: https://github.com/giantswarm/cilium-app/compare/v0.20.0...v0.20.1
[0.20.0]: https://github.com/giantswarm/cilium-app/compare/v0.19.2...v0.20.0
[0.19.2]: https://github.com/giantswarm/cilium-app/compare/v0.19.1...v0.19.2
[0.19.1]: https://github.com/giantswarm/cilium-app/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/giantswarm/cilium-app/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/giantswarm/cilium-app/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/giantswarm/cilium-app/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/giantswarm/cilium-app/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/giantswarm/cilium-app/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/giantswarm/cilium-app/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/giantswarm/cilium-app/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/giantswarm/cilium-app/compare/v0.11.2...v0.12.0
[0.11.2]: https://github.com/giantswarm/cilium-app/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/giantswarm/cilium-app/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/giantswarm/cilium-app/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/giantswarm/cilium-app/compare/v0.9.3...v0.10.0
[0.9.3]: https://github.com/giantswarm/cilium-app/compare/v0.9.2...v0.9.3
[0.9.2]: https://github.com/giantswarm/cilium-app/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/giantswarm/cilium-app/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/giantswarm/cilium-app/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/giantswarm/cilium-app/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/giantswarm/cilium-app/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/giantswarm/cilium-app/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/giantswarm/cilium-app/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/cilium-app/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/giantswarm/cilium-app/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/giantswarm/cilium-app/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/cilium-app/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/giantswarm/cilium-app/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/cilium-app/compare/v0.2.6...v0.3.0
[0.2.6]: https://github.com/giantswarm/cilium-app/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/giantswarm/cilium-app/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/giantswarm/cilium-app/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/giantswarm/cilium-app/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/giantswarm/cilium-app/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/giantswarm/cilium-app/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/cilium-app/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/giantswarm/cilium-app/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/cilium-app/releases/tag/v0.1.0
