# Issuer policy re-evaluation (AGI-CP v0.2 §2.5)

Trace: A12.

An issuer MUST re-evaluate policy predicates.
An issuer MUST NOT be a signature oracle for adjudications.

## Snapshot

```
PolicySnapshot {
  policyVersion
  evaluatedAt
  predicates: { scope_allowed, risk_allowed, fresh, ... }
  source = ISSUER_EVALUATION
}
```

## Rules

1. A valid issuer envelope signature is not policy.
2. An imported ALLOW adjudication with no ISSUER_EVALUATION snapshot, or with a snapshot from another source, is ISSUER_SIGNATURE_ORACLE.
3. A missing snapshot without an imported ALLOW adjudication is POLICY_NOT_REEVALUATED; a stale or malformed issuer snapshot is also POLICY_NOT_REEVALUATED.
4. Any required predicate not strictly true is POLICY_DENIED.
5. Policy version must match the current published version.
