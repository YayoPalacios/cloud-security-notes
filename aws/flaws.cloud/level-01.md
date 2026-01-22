# flaws.cloud - Level 1

## TL;DR — Mental Model

```
Level 1 teaches:

What leaks:
- backend architecture

How it leaks:
- DNS + PTR
- predictable S3 website endpoints
- REST API permissions

Why it matters:
- enumeration gives attackers visibility
- misconfigs scale through predictability
```

**Primary trust boundary crossed:**

- DNS abstraction → actual backend service

**Key pivot question:**

> “What does DNS tell me about what’s really behind this domain?”

---

## Goal

Identify the first subdomain by reasoning about DNS and S3 behavior.

Focus: **how architecture leaks through DNS and S3 endpoints**, not just solving the level.

---

## 1. Domain Structure & Initial Assumptions

- `.cloud` → TLD
- `flaws.cloud` → root domain
- `something.flaws.cloud` → subdomain

Given the lab context and the hint (“buckets”), assume AWS usage early.

### S3 Static Website Hosting Rule (important)

> When using S3 static website hosting, the bucket name often matches the domain name.

This is not an S3 rule - it’s a **human convenience pattern**, which is why it’s exploitable.

Likely bucket name: **`flaws.cloud`**

---

## 2. Forward DNS Lookup

```bash
nslookup flaws.cloud
```

Returns multiple AWS IPs, strongly suggesting AWS infrastructure.

---

## 3. Reverse DNS (PTR Lookup)

PTR records map IPs to hostnames.

```bash
nslookup 52.92.130.115
```

Result:
```
s3-website-us-west-2.amazonaws.com
```

Reveals S3 static hosting in `us-west-2`.

**Attacker capability gained:**
- service identification
- regional scoping

---

## 4. S3 Website Endpoint (Front-End Only)

Website endpoints serve content but hide permissions.

Seeing a working site ≠ secure bucket.

---

## 5. S3 REST API Endpoint (Where Permissions Matter)

The REST endpoint exposes permissions.

Public `ListBucket` enables enumeration.

---

## 6. Accessing the Object (Common Mistake)

S3 URLs require `bucket/object`, not `bucket.object`.

---

## 7. Correct Object Access Pattern

Correct structure:
```
https://s3.<region>.amazonaws.com/<bucket>/<object>
```

---

## 8. Core Lessons

- Architecture leaks through DNS
- Static hosting is predictable
- Website ≠ API permissions
- `ListBucket` enables enumeration

---

## 9. Why This Matters

Enumeration enables scalable exploitation.

### Modern context: S3 Block Public Access (BPA)

Modern AWS accounts often block this by default.

---

## 10. Final Takeaway

> Architecture leaks are rarely loud, they’re usually predictable.