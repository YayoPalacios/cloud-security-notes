# flaws.cloud — Level 4

## TL;DR — Mental Model

```
Level 4 teaches:

What breaks:
- backup confidentiality

How it breaks:
- public EBS snapshot exposure (regional)

What changes:
- attackers pivot from “accessing services” → “reading the disk offline”
```

**Primary trust boundary crossed:**

- live system access → offline data ownership

**Key pivot question:**

> “If I can read a snapshot, what parts of the filesystem can I reconstruct without touching the victim account?”

---

## Goal

Understand how a **public EBS snapshot** enables full disk disclosure by letting an attacker:

- create a **private volume** from the snapshot
- attach it to **their own** EC2 instance
- mount the filesystem and loot secrets **offline**

Focus: **the snapshot abuse primitive**, not nginx.

---

## 1. Core vulnerability: public EBS snapshot

EBS snapshots are backups of EBS volumes and are **region-scoped**.

“Public” means:

- any **authenticated AWS principal** can describe/use it
- not anonymous internet access
- not restricted to the snapshot owner’s account

Impact:

> A public snapshot is effectively “public disk disclosure”.

Snapshots bypass runtime controls, logging, and intent.

### Implementation detail (optional)

Public EBS snapshots are created by setting the snapshot attribute
`createVolumePermission` to `all` via `ModifySnapshotAttribute`.

The effect matters more than the mechanism, but this is how the
exposure is technically configured.

---

## 2. Real attack primitive (the actual exploit)

This level is about the capability:

> “Create a new private volume from someone else’s snapshot, then mount and explore it.”

Once you can do that:

- you own the data **offline**
- no need to run the victim workload
- no need to brute-force services
- minimal interaction with the victim account

---

## 3. Constraints that matter (region/AZ)

Hard rules:

- snapshots → **region**
- volumes → **availability zone**
- EC2 instances → **availability zone**
- volume attach requires same **account**, **region**, **AZ**

These constraints exist for reliability, not security — attackers simply adapt.

---

## 4. Discovery: find the snapshot (using Level 3 creds)

```bash
aws --profile flaws3 sts get-caller-identity
```

```bash
aws --profile flaws3 --region us-west-2 ec2 describe-snapshots --owner-id 975426262029
```

Key clarification:

> `--owner-id` is only a filter; it doesn’t grant access.

---

## 5. Exploitation: rehydrate snapshot → mount filesystem

```
public snapshot
→ create private volume (attacker)
→ attach to attacker EC2
→ mount filesystem
→ search for secrets/artifacts
```

This is the **backup abuse pattern**.

---

## 6. Offline exploration mindset

> Don’t replay services. Read the disk.

Once data is offline, application-layer security no longer exists.

---

## 7. Why the secrets were there

Human convenience > security.

Secrets in scripts, configs, history, and backups persist indefinitely.

---

## 8. What fooled me initially

- Expected web exploitation
- Real win was disk forensics

---

## 9. Core lessons

```
- Public snapshots = full disk disclosure
- Snapshot abuse is an offline attack primitive
- Region/AZ constraints are operational, not defensive
- Backups preserve mistakes indefinitely
```

---

## 10. Final takeaway

> If you leak a snapshot, you leak everything a human ever touched on that disk — indefinitely.

---

## Why snapshot abuse is hard to detect

- no interaction with victim EC2
- no app logs
- no auth failures

From a defender’s view, compromise happens **without compromise signals**.

---

## IMDSv2 (forward-looking)

Level 4+ (and flaws2.cloud) touch on EC2 metadata.

Modern mitigations include **IMDSv2**, which requires session tokens.
Not directly relevant to Level 4, but important for later levels.