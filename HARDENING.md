<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-deploy-argocd/v1.10.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-deploy-argocd/v1.10.1** was hardened automatically. 40 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite-step `uses:` references pinned to tags (which can be moved) instead of 40-character commit SHAs: dcarbone/install-yq-action@v1.3.1 (line 132), mamezou-tech/setup-helmfile@v2.2.0 (line 139), actions/setup-node@v6 (line 147), cloudposse/github-action-yaml-config-query@v1.0.1 (lines 193, 282, 360), 1arp/create-a-file-action@0.4 (line 371), nick-fields/retry@v4 (line 384).

Locations:

- `action.yml:132`
- `action.yml:139`
- `action.yml:147`
- `action.yml:193`
- `action.yml:282`
- `action.yml:360`
- `action.yml:371`
- `action.yml:384`

### script-injection (severity: high)

Step 'Install git-url-parse' breaks rule (a): `mkdir -p ${{ runner.temp }}/action-deps` and `cd ${{ runner.temp }}/action-deps` put an expression straight into the run script.

Locations:

- `action.yml:154`

### script-injection (severity: high)

Step 'Read platform context' breaks rule (a): `chamber --verbose export ${{ inputs.ssm-path }}/${{ inputs.environment }} ...` puts inputs straight into the shell command without quotes.

Locations:

- `action.yml:238`

### script-injection (severity: high)

Step 'Read platform metadata' breaks rule (a): `chamber --verbose export ${{ inputs.ssm-path }}/_metadata ...` puts an input straight into the shell command.

Locations:

- `action.yml:257`

### script-injection (severity: high)

Step 'Resolve kube version' breaks rule (a): `kube_version="${{ inputs.kube-version }}"`, `[ -n "${{ inputs.ssm-path }}" ]` and `kube_version="${{ steps.metadata.outputs.kube_version }}"` put expressions straight into the script.

Locations:

- `action.yml:273`

### script-injection (severity: high)

Step 'Ensure argocd repo structure' breaks rule (a): `mkdir -p ${{ steps.config.outputs.tmp }}/manifests` puts a step output built from inputs.namespace and inputs.application straight into the script.

Locations:

- `action.yml:296`

### script-injection (severity: high)

Step 'Helmfile render' breaks rule (a): `helmfile --namespace ${{ inputs.namespace }} --environment ${{ inputs.environment }} --file ${{ inputs.path}} ... --args="${{ steps.arguments.outputs.kube_version }}" ${{ inputs.helmfile-args }} > ${{ steps.config.outputs.tmp }}/...` puts many unquoted expressions straight into the script.

Locations:

- `action.yml:302`

### script-injection (severity: high)

Step 'Build Helm Dependencies' breaks rule (a): `helm dependency build ${{ inputs.path }}` puts an input straight into the script.

Locations:

- `action.yml:318`

### script-injection (severity: high)

Step 'Helm raw render' breaks rule (a): `IFS=', ' read -r -a array <<< "${{ inputs.values_file }}"` and `helm template ${{ inputs.application }} ${{ inputs.path }} --set image.repository=${{ inputs.image }} ... ${{ inputs.helm-args }} ${{ steps.arguments.outputs.kube_version }} > ${{ steps.config.outputs.tmp }}/...` put many expressions straight into the script.

Locations:

- `action.yml:324`

### script-injection (severity: high)

Step 'Get Webapp' breaks rule (a): `${{ steps.config.outputs.tmp }}/manifests/resources.yaml` puts a step output built from inputs straight into the run script.

Locations:

- `action.yml:353`

### script-injection (severity: high)

Step 'Push to Github' breaks rule (a). Its nick-fields/retry `command:` is run as a bash script, and it puts expressions straight into the script: `pushd ./${{ steps.destination_dir.outputs.name }}`, `git reset --hard origin/${{ steps.destination.outputs.ref }}`, `case '${{ inputs.operation }}' in`, `rm -rf ./${{ steps.destination_dir.outputs.name }}/${{ steps.config.outputs.path }}`, `git commit -m "Deploy ${{ github.repository }} ..."`, `git push origin ${{ steps.destination.outputs.ref }}`.

Locations:

- `action.yml:397`

### script-injection (severity: high)

Step 'Select GitHub Token for Sync Mode' breaks rule (a): `if [ -z "${{ inputs.commit-status-github-token }}" ]` and `echo "token=${{ inputs.github-pat }}"` put input expressions straight into the script.

Locations:

- `action.yml:436`

### github-env-injection (severity: high)

Step 'YQ Platform settings' (id: metadata) writes each line read from SSM metadata (fetched with chamber from the path in inputs.ssm-path) to $GITHUB_OUTPUT with `echo "${output}" >> $GITHUB_OUTPUT`. There is no `printf '%s' | tr -d '\n\r'` sanitization, so the external data can set any output key.

Locations:

- `action.yml:265`

### github-env-injection (severity: high)

Step 'Resolve kube version' writes `echo "value=$kube_version" >> $GITHUB_OUTPUT`. kube_version comes from inputs.kube-version or steps.metadata.outputs.kube_version, and the newline-stripping step is missing.

Locations:

- `action.yml:277`

### github-env-injection (severity: high)

Step 'Get Webapp' writes `echo "webapp_url=${WEBAPP_URL}" >> $GITHUB_OUTPUT`. WEBAPP_URL is a manifest annotation from rendering an input-controlled chart, and the newline-stripping step is missing.

Locations:

- `action.yml:355`

### github-env-injection (severity: high)

Step 'Select GitHub Token for Sync Mode' writes `echo "token=${{ inputs.github-pat }}" >> $GITHUB_OUTPUT` and `echo "token=${{ inputs.commit-status-github-token }}" >> $GITHUB_OUTPUT` with no `printf '%s' | tr -d '\n\r'` sanitization.

Locations:

- `action.yml:437`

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
index 5d05ff6..76eeabd 100644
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
@@ -144,24 +161,26 @@ runs:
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
+        mkdir -p "$RUNNER_TEMP_DIR/action-deps"
+        cd "$RUNNER_TEMP_DIR/action-deps"
         npm install git-url-parse@14.0.0 --no-save
       env:
         NPM_CONFIG_USERCONFIG: /dev/null
+        RUNNER_TEMP_DIR: ${{ runner.temp }}
 
     - name: Parse git URL for destination
       uses: actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3 # v9.0.0, node 20
       id: destination
       env:
         NODE_PATH: ${{ runner.temp }}/action-deps/node_modules
+        INPUT_CLUSTER_URL: ${{ inputs.cluster }}
       with:
         script: |
           const GitUrlParse = require("git-url-parse");
@@ -181,7 +200,7 @@ runs:
               core.setFailed(error.message);
             }
           }
-          run("${{ inputs.cluster }}")
+          run(process.env.INPUT_CLUSTER_URL)
 
     - id: destination_dir
       shell: bash
@@ -190,14 +209,14 @@ runs:
 
     - name: Config
       id: config
       uses: cloudposse/github-action-yaml-config-query@v1.0.1
       with:
         config: |-
           tmp: ./tmp/${{ steps.destination.outputs.filepath }}/${{ inputs.namespace }}/${{ inputs.application }}
           path: ${{ steps.destination.outputs.filepath }}/${{ inputs.namespace }}/${{ inputs.application }}
 
     - name: Checkout Argo Configuration
       uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
       with:
         repository: ${{ steps.destination.outputs.owner }}/${{ steps.destination.outputs.name }}
         ref: ${{ steps.destination.outputs.ref }}
@@ -234,8 +253,11 @@ runs:
     - name: Read platform context
       if: ${{ inputs.operation == 'deploy' && inputs.ssm-path != '' }}
       shell: bash
+      env:
+        SSM_PATH: ${{ inputs.ssm-path }}
+        ENVIRONMENT: ${{ inputs.environment }}
       run: |
-        chamber --verbose export ${{ inputs.ssm-path }}/${{ inputs.environment }} --format yaml --output-file ./platform.yaml
+        chamber --verbose export "$SSM_PATH/$ENVIRONMENT" --format yaml --output-file ./platform.yaml
 
     - name: YQ Platform settings
       if: ${{ inputs.operation == 'deploy' && inputs.ssm-path != '' }}
@@ -253,8 +275,10 @@ runs:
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
@@ -262,24 +286,30 @@ runs:
       id: metadata
       run: |
         for output in $(yq --exit-status --no-colors eval-all '. | to_entries | map( .key + "=" + .value ) | join("\n")' ./_metadata.yaml); do
-          echo "${output}" >> $GITHUB_OUTPUT ;
+          safe_output=$(printf '%s' "${output}" | tr -d '\n\r')
+          echo "${safe_output}" >> "$GITHUB_OUTPUT" ;
         done
 
     - name: Resolve kube version
       id: resolved_kube_version
       if: ${{ inputs.operation == 'deploy' }}
       shell: bash
+      env:
+        INPUT_KUBE_VERSION: $
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

I pinned every composite uses: in action.yml to a full commit SHA (from lookup_action_sha), with the tag kept as a comment. In every run: step, and in the nick-fields/retry command, I moved each ${{ }} expression into the step's env: block and quoted the variables where they are used. I also re-applied the previous harden's changes: the runner.temp path, the cluster URL now read with process.env instead of pasted into the github-script, and the chamber SSM paths.

The two free-form argument inputs, helmfile-args and helm-args, are split with the quote-aware xargs-to-array method. Upstream pasted them in as expressions, so quotes in those values still group words the same way. The xargs check that fails on an unmatched quote is in place.

values_file is still split on commas and spaces as upstream did, but it now builds an array of --values arguments instead of an unquoted string. One difference from upstream: a values-file name containing a wildcard was expanded by the shell before and is now passed to helm as written.

The optional --kube-version argument uses ${VAR:+"$VAR"}, so nothing is passed when it is empty.

Four places that write to $GITHUB_OUTPUT now strip newlines first: the SSM metadata lines, the resolved kube_version, the webapp_url and the selected token.

Nothing was run or tested; the only check was a search confirming no tag-pinned uses: references remain.

