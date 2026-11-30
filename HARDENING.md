<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-deploy-argocd/v1.11.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-deploy-argocd/v1.11.0** was hardened automatically. 40 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'Install git-url-parse' puts an expression straight into the run: script: `mkdir -p ${{ runner.temp }}/action-deps` and `cd ${{ runner.temp }}/action-deps`.

Locations:

- `action.yml:158`

### script-injection (severity: high)

Rule (a): step 'Read platform context' puts input expressions straight into the run: script: `chamber --verbose export ${{ inputs.ssm-path }}/${{ inputs.environment }} ...`.

Locations:

- `action.yml:242`

### script-injection (severity: high)

Rule (a): step 'Read platform metadata' puts an input expression straight into the run: script: `chamber --verbose export ${{ inputs.ssm-path }}/_metadata ...`.

Locations:

- `action.yml:261`

### script-injection (severity: high)

Rule (a): step 'Resolve kube version' puts expressions straight into the run: script: `kube_version="${{ inputs.kube-version }}"`, `[ -n "${{ inputs.ssm-path }}" ]` and `kube_version="${{ steps.metadata.outputs.kube_version }}"`.

Locations:

- `action.yml:277`

### script-injection (severity: high)

Rule (a): step 'Ensure argocd repo structure' puts an expression straight into the run: script: `mkdir -p ${{ steps.config.outputs.tmp }}/manifests`. This path is built from inputs.namespace, inputs.application and the parsed cluster URL.

Locations:

- `action.yml:300`

### script-injection (severity: high)

Rule (a): step 'Helmfile render' puts many unquoted expressions straight into the run: script: `helmfile --namespace ${{ inputs.namespace }}`, `--environment ${{ inputs.environment }}`, `--file ${{ inputs.path}}`, `--args="${{ steps.arguments.outputs.kube_version }}"`, `${{ inputs.helmfile-args }} > ${{ steps.config.outputs.tmp }}/manifests/resources.yaml`.

Locations:

- `action.yml:306`

### script-injection (severity: high)

Rule (a): step 'Build Helm Dependencies' puts an input expression straight into the run: script: `helm dependency build ${{ inputs.path }}`.

Locations:

- `action.yml:321`

### script-injection (severity: high)

Rules (a) and (b): step 'Helm raw render' puts expressions straight into the run: script: `read -r -a array <<< "${{ inputs.values_file }}"`, `helm template ${{ inputs.application }} ${{ inputs.path }}`, `--set image.repository=${{ inputs.image }}`, `--set image.tag=${{ inputs.image-tag }}`, `--namespace ${{ inputs.namespace }}`, `${{ inputs.helm-args }}`, `${{ steps.arguments.outputs.kube_version }}`, `> ${{ steps.config.outputs.tmp }}/...`. It also expands input-derived data unquoted with no shellcheck directive: `for element in ${array[@]}` and `${VALUES_STR}`.

Locations:

- `action.yml:327`

### script-injection (severity: high)

Rule (a): step 'Get Webapp' puts an expression straight into the run: script: `${{ steps.config.outputs.tmp }}/manifests/resources.yaml`.

Locations:

- `action.yml:354`

### script-injection (severity: high)

Rule (a): step 'Push to Github' runs a bash script through nick-fields/retry `command:` with expressions inserted directly: `pushd ./${{ steps.destination_dir.outputs.name }}`, `git reset --hard origin/${{ steps.destination.outputs.ref }}`, `case '${{ inputs.operation }}' in`, `rm -rf ./${{ steps.destination_dir.outputs.name }}/${{ steps.config.outputs.path }}`, `git commit -m "Deploy ${{ github.repository }} ..."`, `git push origin ${{ steps.destination.outputs.ref }}`.

Locations:

- `action.yml:401`

### script-injection (severity: high)

Rule (a): step 'Select GitHub Token for Sync Mode' puts input expressions straight into the run: script: `if [ -z "${{ inputs.commit-status-github-token }}" ]`, `echo "token=${{ inputs.github-pat }}"` and `echo "token=${{ inputs.commit-status-github-token }}"`.

Locations:

- `action.yml:446`

### github-env-injection (severity: high)

Step 'YQ Platform settings' (id: metadata) loops over key=value lines from the SSM metadata file, which is fetched using the path in inputs.ssm-path. It writes each line with `echo "${output}" >> $GITHUB_OUTPUT` and never runs printf '%s' | tr -d '\n\r' on it.

Locations:

- `action.yml:269`

### github-env-injection (severity: high)

Step 'Resolve kube version' writes `echo "value=$kube_version" >> $GITHUB_OUTPUT` without sanitizing it. kube_version comes from inputs.kube-version or steps.metadata.outputs.kube_version.

Locations:

- `action.yml:281`

### github-env-injection (severity: high)

Step 'Get Webapp' writes `echo "webapp_url=${WEBAPP_URL}" >> $GITHUB_OUTPUT` without the newline strip. WEBAPP_URL is read from manifests rendered from the input-supplied chart or helmfile.

Locations:

- `action.yml:356`

### github-env-injection (severity: high)

Step 'Select GitHub Token for Sync Mode' writes inputs straight to $GITHUB_OUTPUT without sanitizing them: `echo "token=${{ inputs.github-pat }}" >> $GITHUB_OUTPUT` and `echo "token=${{ inputs.commit-status-github-token }}" >> $GITHUB_OUTPUT`.

Locations:

- `action.yml:447`

### unpinned-uses (severity: high)

action.yml has these uses: refs that are not commit SHAs: dcarbone/install-yq-action@v1.3.1 (line 136), mamezou-tech/setup-helmfile@v2.2.0 (line 143), actions/setup-node@v6 (line 151), cloudposse/github-action-yaml-config-query@v1.0.1 (lines 197, 286, 361), 1arp/create-a-file-action@0.4 (line 372), nick-fields/retry@v4 (line 394).

Locations:

- `action.yml:136`
- `action.yml:143`
- `action.yml:151`
- `action.yml:197`
- `action.yml:286`
- `action.yml:361`
- `action.yml:372`
- `action.yml:394`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ssm-path }}" appears directly in run: block of step "Read platform context"; move to env: map

Locations:

- `action.yml:242`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.environment }}" appears directly in run: block of step "Read platform context"; move to env: map

Locations:

- `action.yml:242`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ssm-path }}" appears directly in run: block of step "Read platform metadata"; move to env: map

Locations:

- `action.yml:261`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.kube-version }}" appears directly in run: block of step "Resolve kube version"; move to env: map

Locations:

- `action.yml:277`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.ssm-path }}" appears directly in run: block of step "Resolve kube version"; move to env: map

Locations:

- `action.yml:278`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.namespace }}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:306`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.environment }}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:307`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path}}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:308`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.helmfile-args }}" appears directly in run: block of step "Helmfile render"; move to env: map

Locations:

- `action.yml:312`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Build Helm Dependencies"; move to env: map

Locations:

- `action.yml:321`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.values_file }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:327`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.application }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:330`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:330`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:331`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:332`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image-tag }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:333`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.image-tag }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:334`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.environment }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:335`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.namespace }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:337`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.helm-args }}" appears directly in run: block of step "Helm raw render"; move to env: map

Locations:

- `action.yml:341`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.commit-status-github-token }}" appears directly in run: block of step "Select GitHub Token for Sync Mode"; move to env: map

Locations:

- `action.yml:447`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.github-pat }}" appears directly in run: block of step "Select GitHub Token for Sync Mode"; move to env: map

Locations:

- `action.yml:448`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.commit-status-github-token }}" appears directly in run: block of step "Select GitHub Token for Sync Mode"; move to env: map

Locations:

- `action.yml:450`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index e42166a..0cbf906 100644
--- a/action.yml
+++ b/action.yml
@@ -132,15 +132,32 @@ outputs:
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
@@ -148,24 +165,25 @@ runs:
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
@@ -185,7 +203,7 @@ runs:
               core.setFailed(error.message);
             }
           }
-          run("${{ inputs.cluster }}")
+          run(process.env.CLUSTER_URL)
 
     - id: destination_dir
       shell: bash
@@ -194,14 +212,14 @@ runs:
 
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
@@ -238,8 +256,11 @@ runs:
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
@@ -257,8 +278,10 @@ runs:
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
@@ -266,24 +289,30 @@ runs:
       id: metadata
       run: |
         for output in $(yq --exit-status --no-colors eval-all '. | to_entries | map( .key + "=" + .value ) | join("\n")' ./_metadata.yaml); do
-          echo "${output}" >> $GITHUB_OUTPUT ;
+          safe=$(printf '%s' "${output}" | tr -d '\n\r')
+          echo "${safe}" >> "$GITHUB_OUTPUT" ;
         done
 
     - name: Resolve kube version
       id: resolved_kube_version
       if: ${{ inputs.operation == 'deploy' }}
       shell: bash
+      env:
+        INPUT_KUBE_VERSION: ${{ inputs.kube-version }}
+        SSM_PATH: ${{ inputs.ssm-path }}
+        ME
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, unpinned-uses, static-inline-injection, prior-fix

**Notes:**

I hardened action.yml and re-applied the previous harden's changes. Nothing was run to test it.

- **Pinned actions:** every `uses:` now points to a full commit SHA, with the tag kept as a comment. Covers dcarbone/install-yq-action, mamezou-tech/setup-helmfile, actions/setup-node, cloudposse/github-action-yaml-config-query (3 uses), 1arp/create-a-file-action and nick-fields/retry.
- **Expressions moved out of scripts:** in every run: script, and in the retry `command:`, the `${{ }}` expressions now come in through the step's env: block and are referenced as quoted shell variables. In the github-script step, inputs.cluster is now read from `process.env.CLUSTER_URL`. The commit message in the push step uses the built-in GITHUB_REPOSITORY, GITHUB_SHA, GITHUB_RUN_ID and GITHUB_RUN_ATTEMPT variables. This assumes nick-fields/retry passes the step's environment through to its command; I believe it does but did not confirm it.
- **Argument lists:** helm-args and helmfile-args were pasted straight into the script before, so the shell honoured quotes inside them. To keep that behaviour they are split with the quote-aware xargs method, including the empty-value guard and the unmatched-quote check.
- **values_file:** still split on commas and spaces as before, but now builds an array of `--values <file>` pairs. The loop stays unquoted, with a shellcheck note, so file patterns still expand the same way.
- **kube-version flag:** this optional value is passed as `${KUBE_VERSION_ARG:+"$KUBE_VERSION_ARG"}` in the helm step, so an empty value adds no argument. The helmfile step keeps `--args="$KUBE_VERSION_ARG"` as before.
- **Outputs:** every value written to `$GITHUB_OUTPUT` now has newlines stripped first: the metadata loop, the kube version, the webapp URL and the selected token.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In action.yml, in the 'Helm raw render' step, I quoted the array in the loop: `for element in "${array[@]}"`. I also removed the `# shellcheck disable=SC2068` comment, which no longer applies. Each entry from values_file now reaches helm as its own `--values` argument, and no entry is expanded as a glob any more. I didn't run the action after the change.

