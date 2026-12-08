# k8s deployment for simple-job-queue
## Bootstrap
To bootstrap this project and its objects, you'll need a k8s cluster, this doc will use `kind`, but alternatives like `k3d` or full-fledged `k8s` are fine.

Instructions on how to bootstrap a `kind` cluster and install `argocd` is shown below:
1. Create a `kind` cluster
```bash
kind create cluster --config cluster/kind.yaml
```
2. Install `argocd`
```bash
kubectl --context kind-sjq apply -k argocd/install --server-side
```
3. Wait for the Deployments to be Available
```bash
kubectl --context kind-sjq -n argocd wait --for=condition=Available deploy --all
```
4. Apply the `root` ArgoCD Application. This application creates the `argocd` and `sjq-dev` applications
```bash
kubectl --context kind-sjq apply -f argocd/root.yaml
```
## How it fits together
```
root (automatically prunes and selfHeal) -> sjq-dev (overlays/dev) (automatically prunes and selfHeal)
                                         -> argocd (argocd/install) (syncs manually)
```

The `argocd` application needs to be manually synced due to the effect of when a bad commit gets in - it could break the tools that are required to fix it. A human needs to read the diff before each sync

## After a fresh bootstrap
0. Port-forward the argocd deployment on another terminal window/tab then access it in a browser window at `https://localhost:18443`.
    ```bash
    kubectl --context kind-sjq -n argocd port-forward svc/argocd-server 18443:443
    ```
    Note: The HTTPS certificate for the `https://localhost:18443` is self-signed.
1. Get the admin password
    ```bash
    kubectl --context kind-sjq -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d | pbcopy
    ```
    ```ps1
    kubectl --context kind-sjq -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d | Set-Clipboard
    ```
    This command gets the default admin password, copy it into the clipboard without printing it to the terminal
2. Log into the argocd dashboard
3. Change the password in User Info -> Update Password
4. Log in again with the new password
5. Delete the secret
    ```bash
    kubectl --context kind-sjq -n argocd delete secret argocd-initial-admin-secret
    ```
## Disaster recovery
There are cases where a major disaster happens, to the cluster itself or to the argocd deployment
### The entire cluster gets deleted
- Bootstrap the whole cluster again.

Note: ArgoCD will rebuild itself, all of data in database, admin password, sync history will be **deleted**. GitOps only restores the configuration, and does not restore data
### ArgoCD breaks itself due to a bad commit
- Revert the bad commit
- Pull the revert commit
- Bootstrap the ArgoCD deployment by hand (step 2 of Bootstrap section)

Note: If the faulty commit deletes CRD in all applications (all applications are gone), then a full `root` application bootstrap is needed to rebuild `sjq-dev` and `argocd`
## Rules
- The `argocd` application MUST be manually synced
- Never tick the Replace/Force checkbox while syncing as these options will re-create all CRD and results in a loss of all applications
- Do not force-push to `master`, the action itself is blocked by the branch ruleset
- Edit the applications in `argocd/apps`, never use `kubectl edit` (`root` will revert it in ~1s)
