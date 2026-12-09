<!-- markdownlint-disable -->

# Hardening Report: yegor256--latexmk-action/0.20.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **yegor256--latexmk-action/0.20.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://yegor256/latexmk-action:0.20.0'`. Pin it to a digest, e.g. `docker://yegor256/latexmk-action@sha256:<digest> # 0.20.0`.

Locations:

- `action.yml:11`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index afeaf3e..2778e40 100644
--- a/action.yml
+++ b/action.yml
@@ -8,7 +8,7 @@ branding:
   color: orange
 runs:
   using: 'docker'
-  image: 'docker://yegor256/latexmk-action:0.20.0'
+  image: 'docker://yegor256/latexmk-action@sha256:8b82738f2e19f36bbbbaca919f1021426faa4527af7e4944c58826995523eec7' # 0.20.0
 inputs:
   path:
     description: 'The directory with Makefile'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://yegor256/latexmk-action:0.20.0@sha256:8b82738f2e19f36bbbbaca919f1021426faa4527af7e4944c58826995523eec7. I looked up the digest and it matches the previous harden's. The docker:// scheme and the tag stay in the reference itself.

