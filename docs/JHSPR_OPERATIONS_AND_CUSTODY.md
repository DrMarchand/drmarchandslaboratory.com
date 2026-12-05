# JHSPR — How It Works, How to Use It, and Where It Lives

> **Status:** Draft, release-safe operational documentation for review. Not a JHSPR software release, production deployment, independent legal-rights finding, or permission to execute code.
>
> **File rights:** Work-specific ownership and licensing remain subject to [JHSPR/RIGHTS.md](../JHSPR/RIGHTS.md). This document grants no new license or runtime authority.

**Record identity:** `DO.DML.JHSPR.1`  
**Documentation baseline:** `0.0.1-initializing`  
**Laboratory:** 🔬 DrMarchand’s Lab⚛︎ratory™  
**Library:** 📚 DrMarchand’s ⚛︎ Library™  
**Governing organization:** Design Orchard LLC  
**Prepared:** 2026-12-05

## Overview

JHSPR (pronounced **Jasper**) is a proposed polyglot programming-language architecture intended to coordinate language identity, context contracts, and participating implementations without treating different languages as interchangeable. It is distinct from:

- **MURI**, the display and interaction layer for code, context and results.
- **DOLSA**, the standards/contracts and conformance-testing lane.
- **⚙︎ Nɛuro-Forge Engine**, private orchestration infrastructure that receives **no authority** from this document.
- **📚 DrMarchand’s ⚛︎ Library™**, which reads, references and preserves authorized JHSPR material rather than authoring JHSPR.

The [JHSPR versioned baseline](../JHSPR/_versions/v0.0.1-initializing/DO.DML.JHSPR.1__v0.0.1__architecture.md) describes the proposed design. Its documentation version does **not** certify a parser, complete polyglot runtime, conformance, or production readiness.

## How the researched components work

Privately inspected reference components include an exact-name context registry, a reference host runner, and a MURI context bridge.

1. **Contract:** A registry declares required context variable names and types. Context validation rejects unknown, missing, or incorrectly typed fields.
2. **Host runner:** A reference function validates input and host availability before launching a configured host interpreter, then validates returned JSON. **Running a host is execution**, requiring a separate permission; a successful test is not permission.
3. **MURI snapshot:** An in-memory view can return present context fields. Reading JHSPR source does **not** imply permission to inspect private MURI context.
4. **MURI proposal:** A bridge can produce an updated in-memory context copy for fields declared writable in its binding contract. In the inspected contract, those fields are `operation.type` and `operation.target`. A context proposal is **not** a source-file write.
5. **Validation:** Local experimental suites have tested contract behavior and isolated authorization proposals. Tests using disposable signing keys, instrumented in-memory copies and fake subprocesses must not be presented as installed runtime enforcement.

**Important:** The original privately inspected reference runner and bridge have **not** been shown to enforce independent owner authentication. Research-acceptance signatures are not executable grants. The public GitHub JHSPR folder remains architecture/release-safe documentation, not a copy of the private tested runtime.

## How to use the public documentation

The public documentation can be examined without running the experimental host interpreters:

```sh
git clone https://github.com/DrMarchand/drmarchandslaboratory.com.git
cd drmarchandslaboratory.com
cat JHSPR/README.md
cat JHSPR/_versions/v0.0.1-initializing/DO.DML.JHSPR.1__v0.0.1__architecture.md
```

For the separately documented identity-display demo and its limited tests, consult [JHSPR/README.md](../JHSPR/README.md).

**Private Laboratory tools:** On an authorized workstation, validation utilities are intended to reside permanently under the operator's managed **Documents / DrMarchandsLab / JHSPR / tools** workspace. Only use a tool after checking its known checksum and the custody manager's `verify` result. The exact private machine path is deliberately not published; local instructions and the inventory maintain that mapping.

Once the Documents migration is verified, an authorized operator may run local *read-only* checks with the verified custody manager:

```sh
# Local-only example: supply the path from the private Documents custody inventory.
python3 -B "$JHSPR_CUSTODY_MANAGER" verify
python3 -B "$JHSPR_CUSTODY_MANAGER" run 08z inspect
```

`JHSPR_CUSTODY_MANAGER` must be configured to the **checksum-verified** local manager script first. The second command is only an example of a private inspection; it is not a public installation recipe or a deployment instruction. Legacy tools can require temporary verified staging in Downloads. The manager must not rewrite original tool bytes or silently broaden permissions.

## Where things live

| Location | Purpose | Boundary |
| --- | --- | --- |
| **Public Laboratory GitHub**: `DrMarchand/drmarchandslaboratory.com/JHSPR/` | Canonical **proposed** public architecture documentation and rights records | Versioned documents; not proof of a running public JHSPR runtime |
| **Private Laboratory development workspace** | Original experimental JHSPR/DOLSA source and controlled development | Owner-authorized Laboratory authorship |
| **Managed Laboratory Documents workspace** | Ten pinned validation utilities and private operating instructions, verified by owner-provided local output | Reported permanent home after checksum-verified transfer; verification is workstation-specific |
| **Historical-unreviewed Documents archive** | Five older research scripts preserved with SHA-256 checks | Archived for inspection only; not approved for execution |
| **Downloads** | Newly acquired files awaiting review | Temporary intake; clear only verified, safely migrated copies |
| **Private evidence/receipts storage** | Test logs, evidence manifests and signed approvals | Preserve originals and audit integrity separately from tools |
| **Private signing-key storage** | Signing keys and trust material | Never include keys or credentials in GitHub or mirrored tool bundles |
| **📚 Library** | Read-only custody and reference of approved artifacts | No automatic source-write, context-access, host-execution or Engine permission |

Keep private usernames, absolute device paths, personal identifiers, infrastructure endpoints, key material, receipts and unpublished implementation details out of this public repository.

## Downloads → Documents workflow

1. Obtain the tool in **Downloads**; confirm its origin and expected SHA-256.
2. Inspect behavior, dependencies and intended scope before running.
3. **Copy** only recognized, checksum-pinned files into the managed Documents home.
4. Verify each Documents copy against the original expected hash; retain bytes unchanged.
5. Only after verification, **retire** the corresponding verified temporary Downloads copies. Do not delete unknown, mismatched or historical files without a separate disposition.
6. Use the Documents custody manager for supported verification/inspection commands. It may temporarily stage byte-identical copies for legacy absolute-path dependencies and clean up only the copies it staged.
7. Keep signed receipts, original repositories, private keys and evidence in their independent custody locations.

**Migration validation (2026-12-05; owner-supplied MacBook terminal output):** The private Documents custody utility reported `DOCUMENTS_CUSTODY=10/10`, `REMOVED_VERIFIED_DOWNLOADS_FILES=10`, `VERIFIED_DOWNLOADS_FILES_REMAINING=0`, and `JHSPR_DOCUMENTS=MIGRATED_DOWNLOADS_CLEAR`. A subsequent read-only `run 08z inspect` reported exit status 0 and `STAGED_COPIES_REMOVED_AFTER_RUN=10/10`.

**Historical custody validation (2026-12-05; subsequent owner-supplied terminal output):** Five older scripts were fingerprinted and copied byte-for-byte into a separate **Documents historical-unreviewed archive**; the archive check reported `HISTORICAL_ARCHIVE=5/5_VERIFIED`. After independent source/archive rechecks and explicit interactive confirmation, the retirement script reported `HISTORICAL_DOWNLOADS_RETIRED=5` and `JHSPR_HISTORICAL=CUSTODY_CLEANUP_COMPLETE`. The archive preserves those scripts for future inspection; it does **not** establish that they are safe to run, valid implementations, or active releases.

**Scope limitation:** These are owner-supplied, local-tool observations, not an independent remote audit or public runtime acceptance. The 10 pinned active tools and 5 historical archived scripts are the **15 identified files** addressed by this workflow. Do not infer that unrelated Downloads, other machines, original JHSPR sources, or runtime enforcement were examined or modified.

## Institutional and runtime authority

- 🔬 **Laboratory writes JHSPR** within separately authorized owner scope.
- 📚 **Library reads JHSPR** and preserves authorized records; this does not make it a source author.
- Source-read rights do not automatically allow private MURI snapshots, `propose()`, host execution or Engine operations.
- An owner-signed review receipt accepting experimental evidence is **not** an execution grant.
- Proposed runtime enforcement requires authentic actor identity, narrowly scoped grants, replay defense, direct-entrypoint checks and operating-system/repository boundaries. Passing an isolated self-test does not install those controls.
- No source edits, host execution, Engine modification, delegation or production promotion are authorized by this guide.

The local Laboratory and Library institutional separation is a **declared governance rule**, not yet demonstrated as separate macOS accounts or enforced repository permissions.

## Maintenance and review

Consult the [JHSPR README](../JHSPR/README.md), [versioned architecture record](../JHSPR/_versions/v0.0.1-initializing/DO.DML.JHSPR.1__v0.0.1__architecture.md), [manifest](../JHSPR/_versions/v0.0.1-initializing/manifest.json), and [rights record](../JHSPR/RIGHTS.md).

This guide is located under `docs/`, outside the historical `JHSPR/_versions/` snapshot. Revise it only when an authorized human approves the relevant public documentation change. Do not rewrite historical baselines, imply that mirrors are automatically synchronized, or turn a documentation merge into a runtime release.

**Disposition:** Draft for owner review; not merged and not an execution approval.
