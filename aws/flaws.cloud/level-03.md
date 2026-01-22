# flaws.cloud - Level 3

## TL;DR — Mental Model

```
Level 3 teaches:

What breaks:
- identity isolation

Why:
- exposed source control metadata
- long-lived credentials

What changes:
- scope expands from resource → account
```

**Primary trust boundary crossed:**

- resource-level access → account-level identity

**Key pivot question:**

> “What else can this identity see?”

---

## Goal (Mental Model)

Understand how **exposed `.git/` metadata** leads to:

- credential disclosure
- privilege escalation
- lateral account access

Level 3 is not about S3 anymore — it’s about **identity**.

---

## 1. Entry point: same pattern, different impact

```
http://level3-9afd3927f195e10225021a578e6f78df.flaws.cloud/
```

As before:

- S3 static website hosting
- bucket name matches subdomain

Anonymous access:

```bash
aws s3 ls s3://level3-... --no-sign-request
```

Confirms:

- public `s3:ListBucket`
- enumeration without authentication

Looks like Level 1 — **until it doesn’t**.

---

## 2. Key difference: exposed `.git/`

```
PRE .git/
```

Why this matters:

- full version history
- secrets persist even after deletion

This is not a storage failure — it’s a **lifecycle failure**.

---

## 3. Pro approach: reconstruct locally

Git cannot operate on S3.

Correct workflow:

1. sync `.git/` locally
2. reconstruct repo
3. analyze history with Git

```bash
aws s3 sync s3://level3-.../.git/ ./.git/ --no-sign-request
```

---

## 4. History reveals the real issue

```
Oops, accidentally added something I shouldn't have
```

The vulnerability is:

- not the bucket
- not the site
- **the commit history**

---

## 5. Identity pivot

At this point:

- problem is no longer public S3
- problem is **leaked credentials**

Credentials represent:

- a real AWS principal
- real permissions
- real scope

**Attacker capability gained:**

- acting as a first-class principal inside the account

---

## 6. Important learning moment (“duh”)

```bash
aws s3 ls s3://level3-... --profile flaws3
```

Changes nothing.

Why:

- bucket already public
- authentication adds no value here

Credentials only matter when they remove a constraint.

---

## 7. The real test: account-level access

```bash
aws s3 ls --profile flaws3
```

Now:

- multiple buckets visible
- configuration + logging buckets exposed
- future levels enumerated

This confirms:

- overprivileged principal
- account-wide blast radius

---

## 8. Core Lesson (Chaining Failures)

```
1. Public bucket
2. Exposed .git/
3. Secrets in history
4. Long-lived credentials
5. Overprivileged IAM
6. Account-wide access
```

No single failure crosses a trust boundary alone — chaining is the exploit.

---

## 9. How this builds on previous levels

| Level | What failed |
| --- | --- |
| L1 | Storage exposure |
| L2 | Permission scoping |
| L3 | Identity isolation |

This is where:

- IAM becomes the main concern
- mistakes compound
- trust boundaries collapse

---

## 10. Pro learning takeaway

```
The important question is never:
“What command works?”

It’s:
“What does this enable next?”
```

---

## Final note — moving to Level 4

Once identity is compromised:

- discovery is unnecessary
- enumeration replaces it

```
level4-1156739cfb264ced6de514971a4bef68.flaws.cloud
```

> When identity breaks, isolation no longer applies.