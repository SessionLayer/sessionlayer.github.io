---
title: SessionLayer
---

# SessionLayer

Self-hosted zero-trust SSH access.

## 1.0

The current release is **1.0.0**, released on 2026-12-13.

**Gateway 1.0.1**, 2026-12-14, is a patch release of the Gateway alone. It fixes a Gateway on systemd
with `hardening.run_as_user` refusing every session, and a node pinned by its ECDSA host key aborting
when it also has an Ed25519 key
([CHANGELOG](https://github.com/SessionLayer/Gateway/blob/v1.0.1/CHANGELOG.md),
[release](https://github.com/SessionLayer/Gateway/releases/tag/v1.0.1)). The other components stay at 1.0.0.

- [Release notes for 1.0.0](releases/1.0.0.html)
- [Documentation for 1.0](https://github.com/SessionLayer/Documentation/tree/v1.0.1/docs), the
  `v1.0.1` tag of the Documentation repository
- [Support policy](https://github.com/SessionLayer/Documentation/blob/v1.0.1/docs/operations/compatibility.md#support-and-end-of-life):
  1.0 is supported until 1.2 ships
- Releases: [Control Plane](https://github.com/SessionLayer/ControlPlane/releases/tag/v1.0.0),
  [Gateway](https://github.com/SessionLayer/Gateway/releases/tag/v1.0.0) (and [1.0.1](https://github.com/SessionLayer/Gateway/releases/tag/v1.0.1)),
  [Agent](https://github.com/SessionLayer/Agent/releases/tag/v1.0.0),
  [Dashboard](https://github.com/SessionLayer/Dashboard/releases/tag/v1.0.0),
  [Contracts v2.0.0](https://github.com/SessionLayer/Contracts/tree/v2.0.0)

## Reference

- [REST API problem types](problems/)
- Source: [github.com/SessionLayer](https://github.com/SessionLayer)
