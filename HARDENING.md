<!-- markdownlint-disable -->

# Hardening Report: yegor256--latexmk-action/0.19.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **yegor256--latexmk-action/0.19.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action's runs.image uses a mutable tag rather than a SHA256 digest: `image: 'docker://yegor256/latexmk-action:0.19.0'`. Pin it to a digest, e.g. `docker://yegor256/latexmk-action@sha256:<digest> # 0.19.0`.

Locations:

- `action.yml:11`

### script-injection (severity: high)

Rule (a)/(b) equivalent in the entrypoint script: entry.sh passes workflow-controlled inputs to eval: `eval "${INPUT_CMD} ${opts[*]}"`. INPUT_CMD, INPUT_OPTS and INPUT_DOCUMENT come from action inputs. The shell re-parses the joined string, so metacharacters (;, |, &, $(...), backticks) in any of these values run as commands. Run the command as an argv array instead, e.g. read INPUT_CMD into an array and run "${cmd[@]}" "${opts[@]}", so the values are never evaluated.

Locations:

- `entry.sh:52`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 7944232..b17ae86 100644
--- a/action.yml
+++ b/action.yml
@@ -8,7 +8,7 @@ branding:
   color: orange
 runs:
   using: 'docker'
-  image: 'docker://yegor256/latexmk-action:0.19.0'
+  image: 'docker://yegor256/latexmk-action:0.19.0@sha256:644c63a8253f73a52d157b85d5edfd6443c36c789423531c9f9228d56e084f12'
 inputs:
   path:
     description: 'The directory with Makefile'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://yegor256/latexmk-action:0.19.0@sha256:644c63a8253f73a52d157b85d5edfd6443c36c789423531c9f9228d56e084f12. The digest comes from a registry lookup and matches the previous harden's patch, so that fix is back in place. In entry.sh, the line `eval "${INPUT_CMD} ${opts[*]}"` is gone. INPUT_CMD and INPUT_OPTS are now split into bash arrays with the guarded `xargs -r` split, which respects quotes the way eval did but never runs anything in the values. INPUT_DOCUMENT is added as a single argument, and the command runs as `"${cmd[@]}" "${opts[@]}"`. Note: the action runs the prebuilt Docker Hub image, not this repo's Dockerfile, so the image keeps its own copy of entry.sh. The entry.sh fix only takes effect where that script is built into an image.

