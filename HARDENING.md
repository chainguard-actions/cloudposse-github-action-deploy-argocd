<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-deploy-argocd/v1.10.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-deploy-argocd/v1.10.0** was hardened automatically. 40 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite-step `uses:` refs pinned to tags, not 40-character commit SHAs: dcarbone/install-yq-action@v1.3.1, mamezou-tech/setup-helmfile@v2.2.0, actions/setup-node@v6, cloudposse/github-action-yaml-config-query@v1.0.1 (3 times), actions/checkout@v6, 1arp/create-a-file-action@0.4, nick-fields/retry@v4, cloudposse/github-action-wait-commit-status@v0.2.1. Only actions/github-script is pinned to a SHA.

Locations:

- `action.yml:132`
- `action.yml:139`
- `action.yml:147`
- `action.yml:193`
- `action.yml:200`
- `action.yml:282`
- `action.yml:359`
- `action.yml:370`
- `action.yml:383`
- `action.yml:441`

### script-injection (severity: high)

Rule (a): step 'Install git-url-parse' puts `${{ runner.temp }}` directly in the run script: `mkdir -p ${{ runner.temp }}/action-deps`.

Locations:

- `action.yml:154`

### script-injection (severity: high)

Rule (a): step 'Read platform context' puts inputs directly in the run script: `chamber --verbose export ${{ inputs.ssm-path }}/${{ inputs.environment }} ...`.

Locations:

- `action.yml:238`

### script-injection (severity: high)

Rule (a): step 'Read platform metadata' puts an input directly in the run script: `chamber --verbose export ${{ inputs.ssm-path }}/_metadata ...`.

Locations:

- `action.yml:257`

### script-injection (severity: high)

Rule (a): step 'Resolve kube version' puts expressions directly in the run script: `kube_version="${{ inputs.kube-version }}"`, `[ -n "${{ inputs.ssm-path }}" ]`, `kube_version="${{ steps.metadata.outputs.kube_version }}"`.

Locations:

- `action.yml:273`

### script-injection (severity: high)

Rule (a): step 'Ensure argocd repo structure' puts a step output directly in the run script: `mkdir -p ${{ steps.config.outputs.tmp }}/manifests` (this value comes from inputs.namespace and inputs.application).

Locations:

- `action.yml:296`

### script-injection (severity: high)

Rule (a): step 'Helmfile render' puts many expressions directly in the run script without quotes: `helmfile --namespace ${{ inputs.namespace }} --environment ${{ inputs.environment }} --file ${{ inputs.path}} ... --args="${{ steps.arguments.outputs.kube_version }}" ${{ inputs.helmfile-args }} > ${{ steps.config.outputs.tmp }}/manifests/resources.yaml`.

Locations:

- `action.yml:302`

### script-injection (severity: high)

Rule (a): step 'Build Helm Dependencies' puts an input directly in the run script: `helm dependency build ${{ inputs.path }}`.

Locations:

- `action.yml:317`

### script-injection (severity: high)

Rule (a): step 'Helm raw render' puts many expressions directly in the run script: `IFS=', ' read -r -a array <<< "${{ inputs.values_file }}"`, `helm template ${{ inputs.application }} ${{ inputs.path }} --set image.repository=${{ inputs.image }} ... --set image.tag=${{ inputs.image-tag }} ... --namespace ${{ inputs.namespace }} ... ${{ inputs.helm-args }} ${{ steps.arguments.outputs.kube_version }} > ${{ steps.config.outputs.tmp }}/...`. Rule (b) also fails: `${array[@]}` and `${VALUES_STR}` expand input-derived data without quotes.

Locations:

- `action.yml:323`

### script-injection (severity: high)

Rule (a): step 'Get Webapp' puts `${{ steps.config.outputs.tmp }}/manifests/resources.yaml` directly in the run script.

Locations:

- `action.yml:352`

### script-injection (severity: high)

Rule (a): step 'Select GitHub Token for Sync Mode' puts inputs directly in the run script: `if [ -z "${{ inputs.commit-status-github-token }}" ]`, `echo "token=${{ inputs.github-pat }}"`, `echo "token=${{ inputs.commit-status-github-token }}"`.

Locations:

- `action.yml:435`

### script-injection (severity: high)

Rule (a), applied to scripts that act like run blocks: step 'Push to Github' passes a bash `command:` to nick-fields/retry, and that command interpolates `${{ steps.destination_dir.outputs.name }}`, `${{ steps.destination.outputs.ref }}` (parsed from inputs.cluster), `case '${{ inputs.operation }}'`, `${{ steps.config.outputs.path }}` and github.* values. Step 'Parse git URL for destination' (github-script) puts `run("${{ inputs.cluster }}")` straight into JavaScript.

Locations:

- `action.yml:396`
- `action.yml:403`
- `action.yml:184`

### github-env-injection (severity: high)

Step 'YQ Platform settings' (id: metadata) writes `echo "${output}" >> $GITHUB_OUTPUT` for each entry from the external SSM metadata file. The path comes from inputs.ssm-path. Newlines are not stripped and no random delimiter is used, so the data can inject arbitrary outputs.

Locations:

- `action.yml:265`

### github-env-injection (severity: high)

Step 'Resolve kube version' writes `echo "value=$kube_version" >> $GITHUB_OUTPUT`. kube_version comes from inputs.kube-version or steps.metadata.outputs.kube_version, and `printf '%s' | tr -d '\n\r'` is not applied first.

Locations:

- `action.yml:277`

### github-env-injection (severity: high)

Step 'Get Webapp' writes `echo "webapp_url=${WEBAPP_URL}" >> $GITHUB_OUTPUT`. WEBAPP_URL comes from manifests rendered from user-controlled inputs and charts, and newlines are not stripped first.

Locations:

- `action.yml:354`

### github-env-injection (severity: high)

Step 'Select GitHub Token for Sync Mode' writes `echo "token=${{ inputs.github-pat }}" >> $GITHUB_OUTPUT` and `echo "token=${{ inputs.commit-status-github-token }}" >> $GITHUB_OUTPUT` directly from inputs, with no newline stripping.

Locations:

- `action.yml:436`
- `action.yml:438`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ssm-path }}" appears directly in run: block of step "Read platform context"; move to env: map

Locations:

- `action.yml:238`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.environment }}" appears directly in run: block of step "Read platform context"; move to env: map

Locations:

- `action.yml:238`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ssm-path }}" appears directly in run: block of step "Read platform metadata"; move to env: map

Locations:

- `action.yml:257`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.kube-version }}" appears directly in run: block of step "Resolve kube version"; move to env: map

Locations:

- `action.yml:273`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ssm-path }}" appears directly in run: block of step "Resolve kube version"; move to env: map

Locations:

- `action.yml:274`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.namespace }}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:302`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.environment }}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:303`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path}}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:304`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.helmfile-args }}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:308`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Build Helm Dependencies"; move to env: map

Locations:

- `action.yml:317`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.values_file }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:323`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.application }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:326`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:326`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:327`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:328`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image-tag }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:329`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image-tag }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:330`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.environment }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:331`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.namespace }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:333`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.helm-args }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:337`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.commit-status-github-token }}" appears directly in run: block of step "Select GitHub Token for Sync Mode"; move to env: map

Locations:

- `action.yml:434`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.github-pat }}" appears directly in run: block of step "Select GitHub Token for Sync Mode"; move to env: map

Locations:

- `action.yml:435`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.commit-status-github-token }}" appears directly in run: block of step "Select GitHub Token for Sync Mode"; move to env: map

Locations:

- `action.yml:437`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 865ed9d..8cc6b06 100644
--- a/action.yml
+++ b/action.yml
@@ -128,15 +128,32 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: Setup yq
       uses: dcarbone/install-yq-action@v1.3.1
       with:
         version: v4.28.1
         download-compressed: true
         force: true
 
     - name: Setup helmfile
       uses: mamezou-tech/setup-helmfile@v2.2.0
       if: ${{ inputs.operation == 'deploy' }}
       with:
         helmfile-version: "${{ inputs.helmfile-version }}"
@@ -144,24 +161,25 @@ runs:
         install-kubectl: false
 
     - name: Setup node
       uses: actions/setup-node@v6
       with:
         node-version: 24
 
     - name: Install git-url-parse
       shell: bash
       run: |
-        mkdir -p ${{ runner.temp }}/action-deps
-        cd ${{ runner.temp }}/action-deps
+        mkdir -p "$RUNNER_TEMP/action-deps"
+        cd "$RUNNER_TEMP/action-deps"
         npm install git-url-parse@14.0.0 --no-save
       env:
         NPM_CONFIG_USERCONFIG: /dev/null
 
     - name: Parse git URL for destination
       uses: actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3 # v9.0.0, node 20
       id: destination
       env:
         NODE_PATH: ${{ runner.temp }}/action-deps/node_modules
+        CLUSTER_URL: ${{ inputs.cluster }}
       with:
         script: |
           const GitUrlParse = require("git-url-parse");
@@ -181,7 +199,7 @@ runs:
               core.setFailed(error.message);
             }
           }
-          run("${{ inputs.cluster }}")
+          run(process.env.CLUSTER_URL)
 
     - id: destination_dir
       shell: bash
@@ -190,14 +208,14 @@ runs:
 
     - name: Config
       id: config
       uses: cloudposse/github-action-yaml-config-query@v1.0.1
       with:
         config: |-
           tmp: ./tmp/${{ steps.destination.outputs.filepath }}/${{ inputs.namespace }}/${{ inputs.application }}
           path: ${{ steps.destination.outputs.filepath }}/${{ inputs.namespace }}/${{ inputs.application }}
 
     - name: Checkout Argo Configuration
       uses: actions/checkout@v6
       with:
         repository: ${{ steps.destination.outputs.owner }}/${{ steps.destination.outputs.name }}
         ref: ${{ steps.destination.outputs.ref }}
@@ -234,8 +252,11 @@ runs:
     - name: Read platform context
       if: ${{ inputs.operation == 'deploy' && inputs.ssm-path != '' }}
       shell: bash
+      env:
+        SSM_PATH: ${{ inputs.ssm-path }}
+        HELM_ENVIRONMENT: ${{ inputs.environment }}
       run: |
-        chamber --verbose export ${{ inputs.ssm-path }}/${{ inputs.environment }} --format yaml --output-file ./platform.yaml
+        chamber --verbose export "$SSM_PATH/$HELM_ENVIRONMENT" --format yaml --output-file ./platform.yaml
 
     - name: YQ Platform settings
       if: ${{ inputs.operation == 'deploy' && inputs.ssm-path != '' }}
@@ -253,8 +274,10 @@ runs:
     - name: Read platform metadata
       if: ${{ inputs.operation == 'deploy' && inputs.ssm-path != '' }}
       shell: bash
+      env:
+        SSM_PATH: ${{ inputs.ssm-path }}
       run: |
-        chamber --verbose export ${{ inputs.ssm-path }}/_metadata --format yaml --output-file ./_metadata.yaml
+        chamber --verbose export "$SSM_PATH/_metadata" --format yaml --output-file ./_metadata.yaml
 
     - name: YQ Platform settings
       if: ${{ inputs.operation == 'deploy' && inputs.ssm-path != '' }}
@@ -262,24 +285,30 @@ runs:
       id: metadata
       run: |
         for output in $(yq --exit-status --no-colors eval-all '. | to_entries | map( .key + "=" + .value ) | join("\n")' ./_metadata.yaml); do
-          echo "${output}" >> $GITHUB_OUTPUT ;
+          safe=$(printf '%s' "${output}" | tr -d '\n\r')
+          printf '%s\n' "${safe}" >> "$GITHUB_OUTPUT" ;
         done
 
     - name: Resolve kube version
       id: resolved_kube_version
       if: ${{ inputs.operation == 'deploy' }}
       shell: bash
+      env:
+        INPUT_KUBE_VERSION: ${{ inputs.kube-version }}
+        SSM_PATH: ${{ inputs.ssm-path }}
+        METADATA_KUBE_VERSION: ${{ ste
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

I fixed every finding in action.yml. Nothing was run or tested after the edits.

- **Pinned actions:** every `uses:` now points to a full commit SHA from lookup_action_sha, with the original tag kept as a trailing comment.
- **Expressions moved out of scripts:** every `${{ }}` that sat inside a `run:` script, the github-script code or the nick-fields/retry `command:` now goes through the step's `env:` block. The script reads it as a quoted shell variable, or as `process.env.CLUSTER_URL` in the JavaScript. The retry step gets its values through step-level `env:`; that assumes the retry action passes its environment on to the command it runs.
- **Argument lists:** upstream pasted `helm-args` and `helmfile-args` straight into the script, so the shell honoured quotes inside them. They are now split the same quote-aware way with the guarded `xargs` loop into arrays. The helmfile kube-version stays one quoted `--args` value; for helm it uses `${VAR:+"$VAR"}` so an empty value adds no argument.
- **Values files:** `values_file` is still split on commas and spaces with upstream's `IFS=', ' read -a`. Each file then becomes a quoted `--values` entry in an array. One behaviour change: upstream's unquoted expansion would also have expanded a glob pattern in `values_file` into matching files, and that no longer happens.
- **Step outputs:** the values written to `$GITHUB_OUTPUT` (SSM metadata entries, kube version, webapp URL, token) now have newlines and carriage returns stripped with `tr -d '\n\r'` before being written.
- **Previous harden:** its changes (`$RUNNER_TEMP`, `CLUSTER_URL`, and the env variables for the SSM path, kube version and so on) are all back in place.

