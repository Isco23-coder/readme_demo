# DVA-C02 Encryption Keyword Cheat Sheet

Trigger words and phrases in exam questions → what they point to.

---

## → SSE-KMS / customer managed KMS key

| If you see... | Because... |
|---|---|
| "audit key usage" / "logged in CloudTrail" | Only KMS keys log per-use to CloudTrail |
| "control the key policy" / "restrict who can decrypt" | Only customer managed keys have editable policies |
| "rotate the key on a custom schedule" | Customer managed = your rotation rules |
| "cross-account access to encrypted data" | Key policy can grant other accounts |
| "envelope encryption" | KMS is *the* envelope encryption service |

## → SSE-S3

| If you see... | Because... |
|---|---|
| "simplest" / "no key management" / "LEAST operational overhead" + no audit requirement | Fully hands-off |
| "no additional cost" for encryption | SSE-S3 is free; KMS has API charges |

## → SSE-C

| If you see... | Because... |
|---|---|
| "AWS must never store the key" + "S3 performs the encryption" | The only server-side option where AWS keeps nothing |
| "customer provides the key with each request" | Literally the definition |
| "lost the key" → data unrecoverable | The classic SSE-C consequence question |

## → Client-side encryption

| If you see... | Because... |
|---|---|
| "data must be encrypted BEFORE it reaches AWS" | Only option where AWS never sees plaintext |
| "AWS Encryption SDK" | That SDK is client-side by definition |

## → GenerateDataKey (envelope encryption flow)

| If you see... | Because... |
|---|---|
| "encrypt a large file" / anything **over 4KB** with KMS | Direct `Encrypt` API caps at 4KB |
| "plaintext key and encrypted key" returned | Signature of `GenerateDataKey` |
| "discard the plaintext key after use" | The correct final step, often an answer option |
| "GenerateDataKeyWithoutPlaintext" | Distractor UNLESS the scenario says "create now, use later" |

## → Secrets Manager

| If you see... | Because... |
|---|---|
| "automatic rotation" / "rotate credentials" | Its headline feature |
| "RDS / Redshift / DocumentDB credentials" | Native rotation integration |
| "MINIMAL custom code" + rotation | AWS provides the rotation Lambda |

## → Parameter Store

| If you see... | Because... |
|---|---|
| "MOST cost-effective" / "free" for config + secrets | Standard tier is free |
| "hierarchical" configuration (`/app/dev/db-url`) | Path-based hierarchy is its thing |
| "no rotation required" + sensitive values | SecureString covers encryption without Secrets Manager cost |

## → S3 Bucket Keys

| If you see... | Because... |
|---|---|
| "ThrottlingException from KMS" + high S3 request rate | Built exactly for this |
| "reduce KMS request costs" | Up to 99% fewer KMS calls |

## → ACM

| If you see... | Because... |
|---|---|
| "TLS/SSL certificate" + "automatic renewal" | ACM's core feature |
| "encryption in transit" for ALB/CloudFront/API Gateway | The integrated services |
| "use the private key on-premises" | **Trap** → answer is "NOT possible, key can't be exported" |

## → Key policy (the "two locks" answer)

| If you see... | Because... |
|---|---|
| "has `kms:*` in IAM but still gets AccessDenied" | Key policy is the missing lock |
| "AccessDeniedException" on a KMS operation | Check key policy first, always |

## → Snapshot-copy pattern

| If you see... | Because... |
|---|---|
| "existing unencrypted RDS/EBS" + "must encrypt" | Snapshot → copy-with-encryption → restore is the only path |
| "encrypted read replica of unencrypted source" | **Trap** → not possible |

---

## Key facts to memorize

- KMS `Encrypt` / `Decrypt` API limit: **4 KB** payload
- Customer managed key cost: **~$1/month** per key + per-request charges
- Secrets Manager cost: **~$0.40/secret/month** + API calls
- Parameter Store standard tier: **free** up to 10,000 parameters
- KMS key deletion waiting period: **7–30 days** (cannot delete instantly)
- KMS key rotation: old key material is **retained forever** — existing data stays decryptable, nothing is re-encrypted
- RDS encryption: **at creation time only** — existing instances need snapshot → encrypted copy → restore
- DynamoDB: encrypted at rest **by default** (AWS owned key, free)
- ACM public certificate private keys: **cannot be exported**
- CMKs are **regional** and **never leave KMS** in plaintext

## Key type comparison

| Feature | AWS owned | AWS managed (`aws/<service>`) | Customer managed |
|---|---|---|---|
| Visible in your account | No | Yes | Yes |
| You control key policy | No | No | Yes |
| Rotation control | No | Auto (yearly) | Configurable |
| Can delete/disable | No | No | Yes |
| CloudTrail visibility | No | Yes | Yes |
| Monthly cost | None | None | ~$1/key |

---

## Two meta-rules that resolve ties

1. **"LEAST operational overhead" beats "most control"** — if two answers both technically work, pick the more managed one (unless the question explicitly demands control/audit).
2. **Half-true answers are the favorite distractor** — an option that gets one clause right (e.g., ACM auto-renewal) and one wrong (e.g., key export) is designed to catch skimmers. Read every clause.
