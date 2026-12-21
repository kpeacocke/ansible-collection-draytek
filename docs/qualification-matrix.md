# Qualification matrix

Support is claimed per verified combination, not per family. Untested
combinations are labelled; metadata minimums are declared floors, not tested
claims.

## Controller runtime combinations

Each row is exercised on every pull request and push to `main` by the CI
`units` matrix (`.github/workflows/ci.yml`); the unit suite includes the real
netcommon Paramiko and libssh receive-loop tests.

| Python | ansible-core | ansible.netcommon | Executable test |
| --- | --- | --- | --- |
| 3.11 | >=2.19,<2.20 | 6.0.0 | CI `units (3.11, >=2.19,<2.20, 6.0.0)` |
| 3.12 | >=2.20,<2.21 | 8.7.1 | CI `units (3.12, >=2.20,<2.21, 8.7.1)` |
| 3.14 | >=2.21,<2.22 | 8.7.1 | CI `units (3.14, >=2.21,<2.22, 8.7.1)` |

`galaxy.yml` declares `ansible.netcommon >= 6.0.0` and `meta/runtime.yml`
declares `requires_ansible >= 2.19.0`; versions inside those floors but
outside the rows above are **untested**. Core versions beyond 2.22 are
untested until a matrix row is added.

## Device, firmware and transport combinations

| Device | Firmware | SSH backend | Status | Evidence |
| --- | --- | --- | --- | --- |
| Vigor2927Lac | 4.5.2.2 | Paramiko | Live qualified (reads; writes within module guards) | [Device matrix](supported_devices.md) AWX job records |
| Vigor2927Lac | 4.5.2.2 | libssh | Live qualified only for the read tasks in the network-discovery playbook; other reads and writes not qualified | [AWX job 2689](https://awx.ambitiouscake.com/jobs/playbook/2689/output), [playbook](../tests/awx/inspect_vigor2927lac_network.yml), project revision `1f20e9b`; [Issue #43](https://github.com/kpeacocke/ansible-collection-draytek/issues/43) |
| Vigor2927Vac | 4.4.0 | n/a | Fixture regression only, from vendor documentation examples — **not live validated** | `tests/fixtures/drayos/vigor2927/4.4.0/` |
| Any other model/firmware | — | — | **Unsupported/untested** | — |

Write qualification is narrower still: each write module's guard encodes the
exact combination its evidence covers (see [ntp](ntp.md) and the DNS section
of the [device matrix](supported_devices.md)). Reboot persistence has not
been qualified for any write.

After operator approval, AWX EE 3 was updated to the gated image published by
AAX build run 47603170034
(`sha256:995c8673c93e28479f6aa3ca5298f70343ede048dc58226bc535319f91e92032`).
However, localhost-only AWX job 2670 still failed to import `pylibsshext`, and
job 2671 reported that the `ansible-pylibssh` distribution and module were
absent from `/usr/bin/python3.12`. The job environment also contains an
`AAX_PATCH_SCRIPT` that sets Ansible Runner's `process_isolation` to `False`.
AAX documents this as necessary because its Compose execution node is already
containerised and nested Podman/bwrap isolation is unavailable
([runner patch](https://github.com/kpeacocke/aax/blob/df1543b8931b7a4c5323efc4fb22a738fdd3ba82/images/awx/patch-jobs.py)).
The `awx-receptor` and `receptor-execution` services use the
`AWX_EE_IMAGE_REPOSITORY` and `AWX_EE_VERSION` Compose settings
([AAX Compose](https://github.com/kpeacocke/aax/blob/df1543b8931b7a4c5323efc4fb22a738fdd3ba82/docker-compose.yml)).
Therefore the per-job AWX EE 3 resource is not the runtime image for these
jobs; the running Receptor execution image must itself contain the binding.
The published candidate worker image is
`ghcr.io/kpeacocke/aax-awx-ee:devel-df1543b8931b7a4c5323efc4fb22a738fdd3ba82-47603170034-1`.
The AAX deployment workflow 47711954705 completed successfully and AWX's API
and execution-node heartbeat responded afterwards. However, post-deployment
localhost-only job 2672 still failed with
`ModuleNotFoundError: No module named 'pylibsshext'`. Portainer showed the
healthy Receptor containers running
`ghcr.io/kpeacocke/aax-awx-ee:devel-3b8f546ce6e582076e8fb5180f78555e080a9590-42555883818-1`,
not the candidate. After operator approval, a later Pull and redeploy
recreated the worker but retained that image. The subsequent Portainer settings
inspection found `AWX_EE_VERSION` set to the candidate tag, but also found that
the stack includes `docker-compose.devel.yml` as an additional Compose file.
That override builds both Receptor image references from
`DEVEL_AWX_EE_IMAGE` and `DEVEL_IMAGE_TAG`; the latter was still set to the
older `devel-3b8f546ce6e582076e8fb5180f78555e080a9590-42555883818-1` tag.
This override shadows the main Compose file's `AWX_EE_VERSION`, explaining why
workflow 47733021075 could complete after Portainer accepted its webhook while
both Receptor containers remained on the old image. The AAX publish workflow
for run 47603170034 successfully gated and published the immutable candidate
bundle tag for the Compose image repositories. Portainer authentication
expired during the first attempt to correct the effective `DEVEL_IMAGE_TAG`.
After Portainer access was restored, that tag was changed to the candidate and
the stack was redeployed with image re-pull enabled. After a transient
deployment-in-progress state and Cloudflare 522 responses, read-only Portainer
inspection showed both `awx-receptor` and `receptor-execution` healthy on the
candidate tag. Post-deployment, localhost-only AWX ad hoc job 2673 ran
`/usr/bin/python3.12 -c 'from pylibsshext.session import Session; print("PYLIBSSH_IMPORT_OK")'`
against the single `localhost` host in `DrayTek - Local fixture validation`.
It completed successfully and its output contained `PYLIBSSH_IMPORT_OK`.
Temporary no-secret credential 22 was deleted after the run; a subsequent
request for `/api/v2/credentials/22/` returned HTTP 404. This proves the
binding imports in the active worker's Python 3.12 runtime.

AWX job 2689 then ran the read-only network-discovery playbook with explicit
libssh transport and the previously verified host key against HomeOne, the
Vigor2927Lac running firmware 4.5.2.2, at project revision
`1f20e9b33a5c4f64c87b4e1bf78afffb74add74e`. All 76 tasks completed with zero
failures or unreachable hosts, and the final DNS readback assertion passed.
The three `changed` events were two delegated execution-node preparation tasks
and one explicit check-mode prediction; the DNS module skips its command-write
path in check mode. No router configuration write occurred. This qualifies
only the read tasks in that network-discovery playbook for this exact device
and firmware; NTP, TR-069, other module reads, writes and other combinations
remain unqualified. The separate intermittent
worker-stream errors observed in earlier jobs remain unresolved.

## Adding a combination

A new combination becomes claimable only with a planned executable test:
a CI matrix row for runtimes, or sanitised fixtures plus recorded read-only
live validation for devices
([contribution rules](../CONTRIBUTING.md#contributing-drayos-device-fixtures)).
