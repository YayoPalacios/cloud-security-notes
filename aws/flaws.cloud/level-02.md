# flaws.cloud - Level 2

## TL;DR — Mental Model

```
Level 2 teaches:

What breaks:
- access control assumptions

Why:
- authentication is treated as trust
- permissions are too broadly scoped

What changes:
- “not public” is mistaken for “secure”
```

**Primary trust boundary crossed:**

- anonymous → authenticated AWS principal

**Key pivot question:**

> “Who else is allowed to do this?”

---

## Goal

Understand how S3 access differs between:

- anonymous users (public Internet)
- authenticated AWS principals

Focus: **why blocking anonymous access is not the same as properly restricting a bucket**.

---

## 1. Identifying the backend (same pattern as Level 1)

Subdomain:

```
level2-c8b217a33fcf1f839f6f1f73a00a9ae7.flaws.cloud
```

DNS / PTR lookup reveals:

- S3 static website hosting
- region inferred from PTR

As with Level 1:

- bucket name matches the subdomain

(No new concept here — same discovery pattern.)

---

## 2. Website endpoint behavior (presentation layer)

Website endpoint:

```
http://level2-c8b217a33fcf1f839f6f1f73a00a9ae7.flaws.cloud
```

Key point:

- serves static HTML
- does **not** reflect S3 API permissions

At this stage:

> the bucket may appear public, but this is only the presentation layer.

---

## 3. Anonymous access test (REST API)

```bash
aws s3 ls s3://level2-c8b217a33fcf1f839f6f1f73a00a9ae7.flaws.cloud --no-sign-request
```

Result:

```
AccessDenied
```

Meaning:

- anonymous users cannot perform `s3:ListBucket`
- public Internet access to the REST API is blocked

Important clarification:

> `--no-sign-request` simulates true anonymous access.

This only answers: “Is the Internet allowed?” — not “Is this safe?”

---

## 4. Website vs REST endpoint (core distinction)

- **Website endpoint**
  - public
  - HTML only
  - hides permissions
- **REST API endpoint**
  - enforces IAM / bucket policy
  - anonymous denied
  - signed requests may succeed

Blocking anonymous access ≠ secure bucket.

---

## 5. Authenticated access test (signed request)

```bash
aws s3 ls --profile personal s3://level2-c8b217a33fcf1f839f6f1f73a00a9ae7.flaws.cloud
```

Result:

```
everyone.png
hint1.html
hint2.html
index.html
robots.txt
secret-e4443fc.html
```

Meaning:

- `s3:ListBucket` allowed to **authenticated principals**
- access is **too broadly scoped**
- authentication is treated as sufficient trust

**Attacker capability gained:**

- authenticated enumeration without identity vetting

This is the intended misconfiguration.

---

## 6. Fetching a known object

```bash
aws s3 cp s3://level2-.../secret-e4443fc.html - --profile personal
```

Confirms:

- `s3:GetObject` is also allowed
- sensitive content accessible to **any authenticated AWS identity**

---

## 7. Core Lesson (Consolidated)

```
- “Not public” ≠ “secure”
- Authenticated ≠ authorized
- Anonymous checks are necessary but insufficient
```

---

## 8. Real-world relevance

This pattern appears when teams:

- disable public access
- allow `Principal: "*"` or “any AWS user”
- assume authentication is a security boundary

Result:

- enumeration
- data exfiltration
- automation at scale via API access

---

## 9. How this builds on Level 1

| Level | Failure |
| --- | --- |
| L1 | Anonymous exposure |
| L2 | Authenticated overexposure |

Level 2 removes the attacker’s dependency on anonymity.

Together:

> Access control must be explicit, not implicit.

---

## What fooled me initially

```
False sense of security:
- Seeing AccessDenied felt reassuring.
- The real problem only appeared once I tested authenticated access.
```