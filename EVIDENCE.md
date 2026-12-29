# DSG ONE & CMR — Evidence and Truth Boundary

**Profile review: 27 December 2026 (ICT).** This is an evidence index, not a new production deployment or a security certification. Each result is scoped to the date, fixture and source actually observed. DSG ONE and CMR are separate products.

## CMR latest evidence — 29 December 2026 (ICT)

[Current product landing page](https://bright-sender-9ht6b93.shipstatic.com/) · [Public capability update](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime/blob/1f8053cb664963813c98229eaf0217b0e76075fc/evidence/CMR-PUBLIC-CAPABILITY-UPDATE-2026-12-29.md) · [Research DOI](https://doi.org/10.5281/zenodo.25732511)

| Claim | Evidence grade | Scope |
| --- | --- | --- |
| R4 35,027 → 6,303 payload tokens (82.01% fewer), 30/30 exact replays | PUBLIC REPRODUCIBLE FIXTURE | [Cross-job evidence](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime/blob/0cef8baec1839636bf8b7f8a4603fcee6fba38ae/evidence/CMR-CROSS-JOB-BENCHMARK-2026-12-27.json); offline tokenizer, three synthetic jobs, not actual API billing |
| QUBO, Ising, AIMO, Z3 7,881 → 1,725 (78.11%), 70/70 repeats | PUBLIC REPRODUCIBLE FIXTURE | [Multi-solver verification](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime/blob/db9868c390ee6a4d294df2eb9a94dd30f7bc7bbf/evidence/CMR-MULTI-SOLVER-TOKEN-PUBLIC-2026-12-28.md); Physics aggregate owner-attested separately; SMT2 input reference separate |
| World State R3 Browser → Signed Receipt on Preview V12, process crash/resume | OWNER-RECORDED PREVIEW RESULT | 100 objects, 6 frames; 150 vs 600 calculations, 714.86 vs 1,216.13 ms total in one run. Not customer or production E2E; long-term signer identity and whole-host recovery not established. |
| Web3 / Remote Commander / cost | OPEN | Local Dual-Chain 44/44 and 18 commitment checks only; same-checkpoint live dual-chain anchoring, remote machine E2E, actual AWS cost per Job and general customer isolation remain unverified. |

The R3 figures come from the owner's public Master Blueprint R3 (pp. 22–23), not a new independent run by this documentation update. The following 27 December matrix is preserved as historical evidence, not the current release status. CMR is separate from DSG ONE.

## Claim matrix — historical 27 December review

| Claim | Evidence grade | How to inspect or reproduce |
| --- | --- | --- |
| CMR R4 compact response: 1,081 → 197 tokens (81.78% fewer) | MEASURED PROTOTYPE — 27 Dec; offline tokenizer, actual R4 tool payload | [Benchmark JSON and browser challenge](https://neon-precog-z4hjqc8.shipstatic.com/evidence.json); [interactive demo](https://neon-precog-z4hjqc8.shipstatic.com/). Not default SDK behavior or API billing. |
| CMR R4 computation (3,499,200 synthetic CPU values, zero errors) | PUBLIC REPRODUCIBLE — scoped fixture, 27 Dec | [Pinned SDK guide](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime/tree/176d2fbaf0f653bb4833241bd1e96d1c6cc2776a/sdk/r3r4-r1); recover, inspect, run in isolation; independent NumPy comparison. |
| CMR R4 same-job receipt retrieval: 0.187 ms, zero new kernel calls | LOCAL REPLAY MEASUREMENT — 27 Dec | Same SDK guide; run identical Job ID twice; latency varies. Replay is not compute acceleration. |
| Five original CMR PNGs matched GitHub byte for byte; 58/58 manifest checks | PUBLIC REPRODUCIBLE — integrity, 27 Dec | [Original capsules and catalogue](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime/tree/176d2fbaf0f653bb4833241bd1e96d1c6cc2776a); [benchmark evidence](https://neon-precog-z4hjqc8.shipstatic.com/evidence.json). |
| R9 local recovery, 13 files; 7/7 offline tests; embedded ZIP signature | PUBLIC REPRODUCIBLE — offline prototype only | [R9 guide](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime#assemble-and-run-from-the-png--ประกอบและรันจาก-png); signature verifies against supplied public key, key ownership not independently established. Added guide and whole PNG are not covered. |
| Z3 / SMT-LIB 2 formal checks (5 UNSAT; 1 SAT control) | PUBLIC REPRODUCIBLE — separate offline model, not universal policy proof | [Pinned solver catalogue](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime/tree/176d2fbaf0f653bb4833241bd1e96d1c6cc2776a/catalog). Inspect recovered assertions and run the included formal checks with libz3; R9 does not contain these solvers. |
| Deterministic readiness gate and canonical proof hashes | PUBLIC CODE / READINESS CHECK — not E2E | [Action v1.1.0 input and output contract](https://github.com/tdealer01-crypto/dsg-secure-deploy-gate-action/blob/v1.1.0/action.yml); [demo](https://github.com/tdealer01-crypto/dsg-gate-demo-nextjs). Hashes alone do not prevent privileged writers replacing data. |
| DSG Spacetime production image and owner promotion, 3 Nov | OWNER-ATTESTED SNAPSHOT — private CI/Build, source/image identity | [Dated GitBook](https://dsg-3.gitbook.io/dsg-docs/dsg-docs/dsg-one-canonical-7-docs/verification/android13-native-production-evidence-2026-11-03); [historical exact workflow IDs and digests](PROFILE-HISTORY-2026-12-27.md#dated-production-verification-milestones--3-november-2026-ict). Authorized auditor must compare private logs, ECR image and serving identity. |
| ECR scan COMPLETE, 0 findings, 3 Nov | SCAN-CLEAN AT INSPECTION — owner-attested | Same dated GitBook; not current CVE status, patch SLA, or certification. |
| Second Android 13 device atomic host activation, 5 additive signed routes, 3 Nov | CONTRACT-CHECKED — owner-attested host activation; provider E2E pending | Same dated report; actual log boundary `SECOND_DEVICE_PROVIDER_E2E=NOT_VERIFIED`. No universal rollback or device execution claim. |
| DSG ONE website exact serving identity + ten endpoints, 2 Nov | EXTERNAL PUBLIC CHECK RECORDED — historical website slice; not independent private deployment audit | [Manifest](https://github.com/tdealer01-crypto/doi/blob/main/docs/evidence/DSG_ONE_WEBSITE_SHIP_20261102.json); [pinned verifier](https://github.com/tdealer01-crypto/doi/blob/1a7729bdc63477752f991ea470ddb704595f44ee/docs/verify_dsg_one_website_ship.py). Details below. |
| DSG Spacetime v1.2.0 release archive, 30 Oct | ARCHIVE INTEGRITY — 24 files, pinned checksums; GitHub API signature status | [Zenodo DOI 10.5281/zenodo.23796173](https://doi.org/10.5281/zenodo.23796173); [no-credential reproduction recipe](https://github.com/tdealer01-crypto/doi/blob/main/docs/VERIFY_RELEASE_V1_2_0.md). Not independent production execution or offline detached-signature proof. |
| CMR Spacetime Beta web job and same-job readback, 15 Dec | OWNER-RECORDED BETA CHECK — Google sign-in and web readback passed; CLI live sign-in/readback pending | [Beta](https://dsg-cmr-agent-production.amplify.app/) and [historical scope](PROFILE-HISTORY-2026-12-27.md#try-cmr-spacetime-beta). Not a fresh uptime check. |

## Verification recipes

1. **Public archive:** open [Zenodo v1.2.0](https://doi.org/10.5281/zenodo.23796173), download the exact 66,697-byte ZIP, and compare SHA-256 to `ded472103bba0dbf5518f7eaf869bdf5f7c1e10df611be427fc30916ddd4465b` using `sha256sum <archive.zip>`. The [Python recipe](https://github.com/tdealer01-crypto/doi/blob/main/docs/VERIFY_RELEASE_V1_2_0.md) additionally checks DOI, commit signature API status and each archived file against the pinned tree.
2. **Website source and digest:** in an isolated directory, clone [the public DOI repository](https://github.com/tdealer01-crypto/doi), check out `1a7729bdc63477752f991ea470ddb704595f44ee`, inspect the script and run `python3 docs/verify_dsg_one_website_ship.py`. This checks the **historical expected** identity against current public serving; a newer legitimate release can fail the old pin.
3. **CMR proof card:** download the [original PNG](https://neon-precog-z4hjqc8.shipstatic.com/cmr-proof-card.png) without re-encoding and compare `sha256sum cmr-proof-card.png` to `0636d722f8fed909c58311355c8ee33295a7b48bcdc8c3016b2c001806c9df52`. Run the [browser challenge](https://neon-precog-z4hjqc8.shipstatic.com/) and inspect the [SDK reproduction instructions](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime/tree/176d2fbaf0f653bb4833241bd1e96d1c6cc2776a/sdk/r3r4-r1). The challenge is a reference implementation, not the private runtime.
4. **Private release identity:** with authorized read-only access, compare the original workflow source SHA, signed image identity, ECR digest/scan and serving source/digest. Public reports alone cannot reproduce private CI, OIDC, or production provider execution. [Original dated identifiers](PROFILE-HISTORY-2026-12-27.md#dated-production-verification-milestones--3-november-2026-ict).

### Website check: resolving the endpoint ambiguity

The public evidence manifest records the external environment as Firecrawl Python ephemeral session on 2 November; latest pinned rerun at 17:03:22 UTC used commit `1a7729bdc63477752f991ea470ddb704595f44ee`, exit 0, and marker `PUBLIC_WEBSITE_CURRENT_SERVING_REPLAY=PASS`. The ten routes were: `/api/agent/status`, `/capabilities`, `/architecture`, `/verification`, `/releases`, `/llms.txt`, `/api/public/capabilities.json`, `/openapi-public-capabilities.json`, `/sitemap.xml`, `/robots.txt`. **The two exact dated website evidence URLs from 3 November are not on this list.** Their anonymous HTTP status was not established by that check. This public manifest records a third-party execution environment, not a named independent audit firm or certified security assessment.

## Truth Boundary — not established by this evidence

- Whole-system production agent E2E, second-device provider E2E, Workroom Claim → Checkpoint → Resume → real provider reply, external-user/tenant isolation, owner human MFA/OTP, native CLI live sign-in/readback, arbitrary browser/device execution, XR acceptance and private OIDC/deployment attestation replay.
- Determinism applies only to the specified policy or computational fixture and receipt retrieval, **not** unrestricted LLM or provider output. A hash is integrity detection against a trusted pin, not proof of execution, key ownership, append-only storage, or protection from a privileged writer. A full threat model, patch SLA, and security certification are not established here.
- No claim of measured live API bill savings, GPU throughput, live cross-node scaling, active node count, or ready-for-production commercial rollout. The public CMR packages are offline research prototypes; commercial use requires prior written permission. Pilot acceptance requires agreed workload, baseline, permissions, isolation tests, and evidence criteria.
- Historic private scan/log records establish only their dated scope. Current deployment state, new release publication, and independent full-production replay cannot be inferred from them.

## Historical releases and full previous profile

[Complete pre-reorganization profile (27 December 2026)](PROFILE-HISTORY-2026-12-27.md) — preserved verbatim, including November milestones, private CI run IDs, source and image digests, October archive, bilingual PNG catalogue, full CI quickstart, and original scope clauses. It is archival text, not live status.

[Public GitBook](https://dsg-3.gitbook.io/dsg-docs/dsg-docs/dsg-one-canonical-7-docs/verification/android13-native-production-evidence-2026-11-03) · [Release archive and reproduction protocol](https://github.com/tdealer01-crypto/doi/blob/main/docs/PUBLIC_REPRODUCTION_PROTOCOL_20261030.md) · [CMR public research repository](https://github.com/tdealer01-crypto/DSG-CMR-Execution-Runtime)
