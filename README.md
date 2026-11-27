# Go-Hybrid "Proof-Carrying Imports" — audit evidence archive (v2)

Public evidence repository for the Wildcard Track submission to
[limitlessprojects/Go-Hybrid](https://github.com/limitlessprojects/Go-Hybrid)
(issue [#4875](https://github.com/limitlessprojects/Go-Hybrid/issues/4875)). It exists to make the externally audited evidence
package directly downloadable, because the GitHub issue API/CLI cannot carry
file attachments.

## Primary artifact (byte-identical to the externally audited package)

| File | Size | SHA-256 |
|---|---|---|
| `Go-Hybrid-ProofCarryingImports_audit_v2.zip` | 389,494 B | `353b7868258b14cebeef23a605cfe8779bf5bd7ef4f31a6ed6b13ac2b1bb42a2` |

**Direct download (Release asset):**
<https://github.com/xfalyosha-web/Go-Hybrid-ProofCarryingImports-evidence/releases/download/audit-v2/Go-Hybrid-ProofCarryingImports_audit_v2.zip>

## Verifying integrity yourself

```bash
sha256sum Go-Hybrid-ProofCarryingImports_audit_v2.zip   # must match the hash above
unzip -o Go-Hybrid-ProofCarryingImports_audit_v2.zip
cd Go-Hybrid-ProofCarryingImports-v2 && sha256sum -c SHA256SUMS.txt   # 289/289 inner manifest
```

## What the package contains

Prototype source (`certgen` + `certcheck` falsification kernel + `hyadmit`
AD-1 model checker + test-only forge), the pre-registered measurement
protocol and its amendment, all executed logs (including failed and
withdrawn-hypothesis runs), the external-audit findings and remediation
records, the full submission document (`docs/SUBMISSION.md`) and the
reproduction scripts.

## Disclosures

- **AI-assisted work** (research, implementation, documentation) under human
  direction, disclosed in full in the submission per BOUNTY.md.
- The hypothesis that speed would beat hand-curation **failed** and the
  package keeps that negative result visible, not buried.
- Nothing in the package was modified after the external audit; the outer
  SHA-256 above is the audit-cycle lock.
