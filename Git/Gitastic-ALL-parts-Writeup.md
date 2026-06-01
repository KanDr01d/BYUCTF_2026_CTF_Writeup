# CTF Writeup: Gitastic 1–5 (BYUCTF)

* **Category:** Git / Forensics

All five **Gitastic** challenges point at the **same** remote repository:

`git://chals.cyberjousting.com:1363/challenge`

Clone once and reuse the repo for every part:

```bash
git clone git://chals.cyberjousting.com:1363/challenge
cd challenge
```

---

## Challenge Descriptions

### Gitastic 1

> We've recently found out that one of our employees has been exfiltrating information to a competitor. They did it via messages attached to each code change he made. Find the secret that was exfiltrated!

### Gitastic 2

> Some mysterious person made a commit to our repo! Who's the odd one out?

### Gitastic 3

> With the increased growth of our startup we've decided that we should start tagging our code releases! However we accidentally tagged one with the wrong thing, can you find it?

### Gitastic 4

> Walker reported that he accidentally pushed an API key to our public repo. Luckily he deleted it afterward so we're completed safe and secure!

### Gitastic 5

> We're certain that someone critical info in the secrets.txt file yet we can't see anything. It's like someone has replaced it with something else! We need you to get to the bottom of this mysterious case.

---
### Crawler check 

Before doing anything clever, the first test was a dumb crawl: dump every object, print each one, and grep for flag-shaped strings:

```bash
git rev-list --all --objects | awk '{print $1}' | xargs -I {} git cat-file -p {} 2>/dev/null | grep -oE "byuctf\{[^}]+\}"
```

That **accidentally** printed all four flags for Gitastic 1–4 in one shot:

```text
byuctf{I_hop3_y0u_didnt_s3@rch_manually}
byuctf{wh0s_th3_auth0r?}
byuctf{that's_a_lot_of_tags_wow}
byuctf{But_th3s_was_d3l3t3d?}
```

From this, we can figured out which flag is for which challenge just based on the given hint. But doing that is literally toooo boring and Gitastic 5 is not here yet so let just do it in the more thoughtful way :p

---

## Gitastic 1 — Messages on Code Changes

**Intended idea:** exfiltration hidden in **commit messages**, not in file content.

**Note**: Every command below is piped through the same filter so the flag prints by itself—no scrolling for `byuctf{...}` by hand:

```bash
| grep -oE "byuctf\{[^}]+\}"
```

Dump commit message bodies and grep:

```bash
git log --all --format=%B | grep -oE "byuctf\{[^}]+\}"
```

One line in the output is the wall-of-text exfil message (the rest of the log is noise the challenge author added on purpose):

```text
byuctf{I_hop3_y0u_didnt_s3@rch_manually}
```

**Flag:** `byuctf{I_hop3_y0u_didnt_s3@rch_manually}`

---

## Gitastic 2 — Who's the Odd One Out?

**Intended idea:** one commit has a **different author** than the rest of the repo.

```bash
git log --all --format=fuller | grep -oE "byuctf\{[^}]+\}"
```

```text
byuctf{wh0s_th3_auth0r?}
```

Injected into a commit **Author** metadata field—not file content.

**Flag:** `byuctf{wh0s_th3_auth0r?}`

---

## Gitastic 3 — The Wrong Tag

**Intended idea:** one release tag points at the wrong content.

```bash
git tag -l | xargs -I {} git show {} 2>/dev/null | grep -oE "byuctf\{[^}]+\}"
```

```text
byuctf{that's_a_lot_of_tags_wow}
```

Sitting on the one wrong **tag** among the flood of `v1.0.x` / `v1.1.x` noise (`git show <tag>` on the hit name shows which tag it was).

**Flag:** `byuctf{that's_a_lot_of_tags_wow}`

---

## Gitastic 4 — Deleted API Key

**Intended idea:** Walker “fixed” the leak by **deleting** `apikey.txt`; the blob still lives in Git history.

```bash
git log --all --full-history -p -- apikey.txt | grep -oE "byuctf\{[^}]+\}"
```

```text
byuctf{But_th3s_was_d3l3t3d?}
```

Found in the deleted file **`apikey.txt`**—Walker’s “we deleted it so we’re safe” moment.

**Flag:** `byuctf{But_th3s_was_d3l3t3d?}`

---

## Gitastic 5 — Replace Refs (The Real `secrets.txt`)

Parts 1–4 were already in hand from the crawler one-liner; Gitastic 5 is different: the visible `secrets.txt` never changes from the bait line in any normal `git log` or tag walk. The crucial clue is in the challenge text: **"It's like someone has _replaced_ it with something else!"**

In Git, authors can configure **Replace References** (`refs/replace/`) to swap objects or entire commits transparently. A standard `git clone` **does not fetch replacement references by default**.

We explicitly fetched the replacement pointers:

```bash
git fetch origin 'refs/replace/*:refs/replace/*'
```

**Output:**

```text
From git://chals.cyberjousting.com:1363/challenge
 * [new ref]  refs/replace/f88c2adbe25705ad54cabfd0c84826235446ffd0 -> refs/replace/f88c2adbe25705ad54cabfd0c84826235446ffd0
```

The server delivered a replacement reference mapping to the bait commit (`f88c2adbe257`). With an active replace ref, `git log` / `git show` on that hash still show the **masked** history. To read the real commit behind the mask, query the replacement ref directly:

```bash
git show refs/replace/f88c2adbe25705ad54cabfd0c84826235446ffd0
```

**Final output:**

```patch
commit b82f2081365d48f0366d22c07d40b2ae8279de0c
Author: zinkozapper <zinkogamez@gmail.com>
Date:   Wed Mar 11 11:46:08 2026 -0600

    Added secrets.txt

diff --git a/secrets.txt b/secrets.txt
new file mode 100644
index 0000000..05a7982
--- /dev/null
+++ b/secrets.txt
@@ -0,0 +1 @@
+byuctf{I_lov3_s3cr3t_files}
```

The unredacted `secrets.txt` state appears only through the replace ref—past all the tag spam and the four unrelated-looking flags we had already tripped over.

**Flag:** `byuctf{I_lov3_s3cr3t_files}`

---

## Flags (Summary)

| Challenge | Flag |
| --------- | ---- |
| Gitastic 1 | `byuctf{I_hop3_y0u_didnt_s3@rch_manually}` |
| Gitastic 2 | `byuctf{wh0s_th3_auth0r?}` |
| Gitastic 3 | `byuctf{that's_a_lot_of_tags_wow}` |
| Gitastic 4 | `byuctf{But_th3s_was_d3l3t3d?}` |
| Gitastic 5 | `byuctf{I_lov3_s3cr3t_files}` |
