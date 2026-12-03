<!-- markdownlint-disable -->

# Hardening Report: dokku--github-action/v1.9.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **dokku--github-action/v1.9.0** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/build-and-deploy.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/build-and-deploy.yaml b/example-workflows/build-and-deploy.yaml
index 49e7b9e..b7d12be 100644
--- a/example-workflows/build-and-deploy.yaml
+++ b/example-workflows/build-and-deploy.yaml
@@ -12,30 +12,30 @@ jobs:
     runs-on: ubuntu-latest
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Set up qemu
-        uses: docker/setup-qemu-action@v3
+        uses: docker/setup-qemu-action@c7c53464625b32c7a7e944ae62b3e17d2b600130 # v3
 
       - name: Set up docker buildx
-        uses: docker/setup-buildx-action@v3
+        uses: docker/setup-buildx-action@8d2750c68a42422c14e847fe6c8ac0403b4cbd6f # v3
 
       - name: Login to docker hub
-        uses: docker/login-action@v3
+        uses: docker/login-action@c94ce9fb468520275223c153574b00df6fe4bcc9 # v3
         with:
           username: ${{ secrets.DOCKERHUB_USERNAME }}
           password: ${{ secrets.DOCKERHUB_TOKEN }}
 
       - name: Build and push
-        uses: docker/build-push-action@v6
+        uses: docker/build-push-action@10e90e3645eae34f1e60eeb005ba3a3d33f178e8 # v6
         with:
           push: true
           tags: ${{ github.repository }}:${{ github.sha }}
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           git_remote_url: 'ssh://dokku@dokku.me:22/appname'
           ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}

```

Locations:

- `example-workflows/build-and-deploy.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/cancel-previous-runs.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/cancel-previous-runs.yaml b/example-workflows/cancel-previous-runs.yaml
index d722117..68be8a7 100644
--- a/example-workflows/cancel-previous-runs.yaml
+++ b/example-workflows/cancel-previous-runs.yaml
@@ -13,17 +13,17 @@ jobs:
     steps:
       # third-party action that cancels previous runs
       - name: Cancel Previous Runs
-        uses: styfle/cancel-workflow-action@0.12.1
+        uses: styfle/cancel-workflow-action@85880fa0301c86cca9da44039ee3bb12d3bedbfa # 0.12.1
         with:
           access_token: ${{ github.token }}
 
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           git_remote_url: 'ssh://dokku@dokku.me:22/appname'
           ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}

```

Locations:

- `example-workflows/cancel-previous-runs.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/custom-deploy-branch.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/custom-deploy-branch.yaml b/example-workflows/custom-deploy-branch.yaml
index 14681c2..97fed05 100644
--- a/example-workflows/custom-deploy-branch.yaml
+++ b/example-workflows/custom-deploy-branch.yaml
@@ -12,12 +12,12 @@ jobs:
     runs-on: ubuntu-latest
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           # specify the `main` branch as the remote branch to push to
           branch: 'main'

```

Locations:

- `example-workflows/custom-deploy-branch.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/force-push.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/force-push.yaml b/example-workflows/force-push.yaml
index 3e63973..3ef4e7f 100644
--- a/example-workflows/force-push.yaml
+++ b/example-workflows/force-push.yaml
@@ -12,12 +12,12 @@ jobs:
     runs-on: ubuntu-latest
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           # specify `--force` as a flag for git pushes
           git_push_flags: '--force'

```

Locations:

- `example-workflows/force-push.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/review-app.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/review-app.yaml b/example-workflows/review-app.yaml
index 4aab159..9fbb9fd 100644
--- a/example-workflows/review-app.yaml
+++ b/example-workflows/review-app.yaml
@@ -13,12 +13,12 @@ jobs:
     if: github.event_name == 'pull_request' && github.event.action == 'opened'
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Create and push the review app
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           # create a review app
           command: review-apps:create
@@ -34,12 +34,12 @@ jobs:
     if: github.event_name == 'pull_request' && github.event.action != 'opened' && github.event.action != 'closed'
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           # create a review app
           git_remote_url: 'ssh://dokku@dokku.me:22/appname'
@@ -53,7 +53,7 @@ jobs:
     if: github.event_name == 'pull_request' && github.event.action == 'closed'
     steps:
       - name: Destroy the review app
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           # destroy a review app
           command: review-apps:destroy

```

Locations:

- `example-workflows/review-app.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/simple.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/simple.yaml b/example-workflows/simple.yaml
index 9bbaad5..06df47a 100644
--- a/example-workflows/simple.yaml
+++ b/example-workflows/simple.yaml
@@ -12,12 +12,12 @@ jobs:
     runs-on: ubuntu-latest
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           git_remote_url: 'ssh://dokku@dokku.me:22/appname'
           ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}

```

Locations:

- `example-workflows/simple.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/specify-ssh-host-key.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/specify-ssh-host-key.yaml b/example-workflows/specify-ssh-host-key.yaml
index 02dbd17..78b3142 100644
--- a/example-workflows/specify-ssh-host-key.yaml
+++ b/example-workflows/specify-ssh-host-key.yaml
@@ -12,12 +12,12 @@ jobs:
     runs-on: ubuntu-latest
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         with:
           git_remote_url: 'ssh://dokku@dokku.me:22/appname'
           # specify an alternative ssh host key

```

Locations:

- `example-workflows/specify-ssh-host-key.yaml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed example-workflows/verbose-logging.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/example-workflows/verbose-logging.yaml b/example-workflows/verbose-logging.yaml
index 7358c56..34e276e 100644
--- a/example-workflows/verbose-logging.yaml
+++ b/example-workflows/verbose-logging.yaml
@@ -12,12 +12,12 @@ jobs:
     runs-on: ubuntu-latest
     steps:
       - name: Cloning repo
-        uses: actions/checkout@v5
+        uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
         with:
           fetch-depth: 0
 
       - name: Push to dokku
-        uses: dokku/github-action@master
+        uses: dokku/github-action@6a74219fbab2441a36df6a32a61d72f05d43a21b # master
         # enable verbose ssh output
         env:
           GIT_SSH_COMMAND: 'ssh -vvv'

```

Locations:

- `example-workflows/verbose-logging.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I pinned every action reference in the 8 example-workflows/*.yaml files to a full commit SHA, with the tag kept in a trailing comment. I looked each SHA up again rather than copying the old patch, so two differ from it: actions/checkout v5 is now fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09, and dokku/github-action master is now a38b28b1f65617ee2b12e0ca96315fd5f889292f. The others are unchanged: docker/setup-qemu-action v3, setup-buildx-action v3, login-action v3, build-push-action v6 and styfle/cancel-workflow-action 0.12.1. A final search found no unpinned uses: left in example-workflows/. Nothing else was changed.

