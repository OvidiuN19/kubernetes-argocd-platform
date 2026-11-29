# Kubernetes + Argo CD Platform

## Overview

This project demonstrates a containerized application delivery workflow built with **Docker, Kubernetes, GitHub Actions, Docker Hub and Argo CD**.

The application is a static web page served by Nginx and has three visually distinct versions (`v1`, `v2` and `v3`). Each version is built as a separate Docker image and published to Docker Hub. GitHub Actions automates image building and publishing, while Argo CD monitors Kubernetes manifests in Git and reconciles the cluster with the declared desired state.

The project includes hands-on validation of Kubernetes scaling, Pod self-healing, worker-node failure and recovery, rolling updates, rollback, GitOps synchronization, Argo CD self-healing and resource pruning.

## Table of Contents

- [Overview](#overview)
- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Architecture Diagram](#architecture-diagram)
- [Project Goals](#project-goals)
- [Technologies](#technologies)
- [Component Responsibilities](#component-responsibilities)
- [Project Summary](#project-summary)
- [Project Evolution](#project-evolution)
- [Docker – Containerization](#docker--containerization)
- [Kubernetes Components](#kubernetes-components)
- [GitHub Actions – CI Pipeline](#github-actions--ci-pipeline)
- [GitOps – Argo CD](#gitops--argo-cd)
- [Rolling Updates & Rollback](#rolling-updates--rollback)
- [Deployment Workflow](#deployment-workflow)
- [Testing & Validation](#testing--validation)
- [Problems Encountered & Resolutions](#problems-encountered--resolutions)
- [Cleanup](#cleanup)
- [Future Improvements](#future-improvements)
- [Contact](#contact)

## Project Overview

The project was developed on **Windows 11** using Docker Desktop and its three-node Kubernetes environment. The cluster is identified by the kind cluster name `desktop` and accessed through the kubectl context `docker-desktop`.

The application has three versions:

| Version | Visual identity | Application text |
|---|---|---|
| `v1` | Blue | `Version: v1` |
| `v2` | Green | `Version: v2` and `Deployed with ArgoCD` |
| `v3` | Yellow | `Version: v3` and `Deployed with Kubernetes and ArgoCD` |

Each version has its own application directory and Docker image. The images are published to the Docker Hub repository `ovidiun19/kubernetes-argocd-platform`.

Kubernetes resources for the application are deployed in the `kubernetes-dashboard` namespace. This is the name selected for this project's application resources; it is **not** the official Kubernetes Dashboard project.

The Kubernetes Deployment maintains three application replicas, and a NodePort Service exposes the application within the cluster environment. For browser access from the Windows host, the project uses `kubectl port-forward`.

Argo CD monitors the `kubernetes` directory on the `main` branch of the GitHub repository and automatically synchronizes changes to the cluster.

## Project Structure

The repository is organized as follows:

```text
kubernetes-argocd-platform/
├── .github/
│   └── workflows/
│       └── docker-publish.yml
├── app-v1/
│   ├── Dockerfile
│   ├── index.html
│   └── style.css
├── app-v2/
│   ├── Dockerfile
│   ├── index.html
│   └── style.css
├── app-v3/
│   ├── Dockerfile
│   ├── index.html
│   └── style.css
├── argocd/
│   └── application.yaml
├── kubernetes/
│   ├── deployment.yaml
│   ├── namespace.yaml
│   └── service.yaml
├── screenshots/
├── .gitignore
└── README.md
```

- `app-v1/`, `app-v2/` and `app-v3/` contain the source files and Dockerfile for each application version.
- `.github/workflows/docker-publish.yml` defines the image build-and-publish workflow.
- `argocd/application.yaml` defines the Argo CD Application.
- `kubernetes/` contains the namespace, Deployment and Service manifests.
- `screenshots/` contains the evidence images referenced in the relevant sections below.

## Architecture Diagram

![Kubernetes and Argo CD platform architecture](screenshots/kubernetes-argocd-architecture.png)

*Architecture of the Kubernetes + Argo CD platform: CI image delivery, GitOps synchronization, and the local kind cluster.*

The workflow separates image publishing from Kubernetes deployment:

- **GitHub Actions** detects changed application directories, builds the corresponding image and publishes it to Docker Hub.
- **Docker Hub** stores the versioned application images.
- **Argo CD** monitors the Kubernetes manifests in the GitHub repository and applies the declared desired state.
- **Kubernetes** runs the application and maintains the requested workload state.

## Project Goals

- Containerize three distinguishable versions of a static web application using Docker and Nginx.
- Publish versioned Docker images to Docker Hub through a GitHub Actions workflow.
- Deploy the application to a three-node local Kubernetes cluster.
- Configure Kubernetes workload management, service access, health probes and resource requirements.
- Demonstrate scaling, Pod self-healing, worker-node failure recovery, rolling updates and rollback.
- Implement GitOps delivery with Argo CD automated synchronization.
- Validate Argo CD self-healing, pruning and Git-based rollback.

## Technologies

| Technology | Version / details | Purpose |
|---|---|---|
| Windows | Windows 11 | Host operating system |
| Docker Desktop | 4.85.0 (235549) | Local container environment and Kubernetes environment |
| Docker Engine | 29.6.2 | Container image build and runtime engine |
| Docker CLI | 29.6.2 | Docker command-line interface |
| Kubernetes | v1.36.1 (server) | Container orchestration |
| kubectl | v1.36.1 (client) | Kubernetes cluster management |
| kind CLI | v0.32.0 | Cluster identification and loading local images into cluster nodes |
| containerd | 2.3.1 (Kubernetes node runtime) | Container runtime reported by the Kubernetes nodes |
| Argo CD | v3.6.3 | GitOps continuous delivery and reconciliation |
| Nginx | Not pinned | Static web application server |
| Git | — | Source and manifest versioning |
| GitHub | Public repository | Source code and Kubernetes manifest hosting |
| GitHub Actions | — | Automated image build and publishing |
| Docker Hub | Public repository: `ovidiun19/kubernetes-argocd-platform` | Container image registry |

**Runtime version note:** `docker version` also reported `containerd v2.2.5` as part of Docker Engine. This is separate from `containerd 2.3.1`, which was reported by the Kubernetes nodes. The Technologies table identifies the Kubernetes node runtime to avoid conflating the two environments.

## Component Responsibilities

**Application**

The three application directories contain separate HTML, CSS and Dockerfile definitions. Their different colours and version labels make application updates and rollbacks visible during testing.

**Docker**

Docker packages each application version into an Nginx-based image. Images are tagged by application version and published to Docker Hub. The CI workflow also generates commit-specific tags.

**GitHub**

GitHub stores the application source, Kubernetes manifests, Argo CD Application manifest and GitHub Actions workflow.

**GitHub Actions**

The CI workflow detects changed application directories and builds and publishes the corresponding images. It does not update the Kubernetes Deployment.

**Docker Hub**

Docker Hub stores the published images that Kubernetes uses for the application Deployment.

**Kubernetes**

Kubernetes runs the application using a Deployment with three replicas. The Service provides application access, while liveness and readiness probes report container health and readiness.

**Argo CD**

Argo CD monitors the Git repository's `kubernetes` directory. Automated sync, self-healing and pruning are enabled so that the live cluster is reconciled with the desired configuration stored in Git.

## Project Summary

The project combines a CI workflow for container image publishing with a separate GitOps workflow for Kubernetes delivery. GitHub Actions builds and publishes application images; a change to the Kubernetes Deployment manifest selects the image version; Argo CD detects that manifest change and synchronizes it to the cluster. Kubernetes then runs and maintains the configured three-replica workload.

## Project Evolution

The project was implemented and validated in stages:

1. Created the three application versions and their Docker build definitions.
2. Built and tested the local images `kubernetes-dashboard:v1`, `kubernetes-dashboard:v2` and `kubernetes-dashboard:v3`.
3. Created the `kubernetes-dashboard` namespace manually and checked the local Kubernetes cluster.
4. Ran `kind get clusters`, which returned the cluster name `desktop`.
5. Inspected the container images on `desktop-control-plane` with `docker exec desktop-control-plane crictl images`. The three local application images were not present in the node's container runtime image list.
6. Loaded all three local images into the three cluster nodes using:

   ```powershell
   kind load docker-image kubernetes-dashboard:v1 kubernetes-dashboard:v2 kubernetes-dashboard:v3 --name desktop
   ```

   The command output showed the three images being loaded into `desktop-control-plane`, `desktop-worker` and `desktop-worker2`. The kind cluster name was `desktop`; the kubectl context used to access it was `docker-desktop`.
7. Created the Kubernetes namespace, Deployment and Service manifests and tested application access.
8. Validated scaling, Pod self-healing, worker-node failure and recovery.
9. Performed a manual rolling update from `v1` to `v2` and rolled back to `v1`.
10. Created the GitHub repository and Docker Hub repository.
11. Configured GitHub Actions to detect changed application directories and build and publish the relevant images.
12. Installed Argo CD and configured the GitOps Application to monitor the `kubernetes` directory on `main`.
13. Changed the Deployment to use the published Docker Hub images and verified GitOps updates from `v1` to `v2` and `v3`.
14. Reverted the `v3` Deployment change in Git and verified that Argo CD restored `v2`.
15. Tested Argo CD self-healing and pruning, then performed final Kubernetes and Argo CD checks.

The local image loading step was necessary because the host Docker image store and the container runtime image stores inside the Kubernetes nodes are separate. The `kind load docker-image` command made the locally built images available to the cluster nodes for the local-image deployment tests.

## Docker – Containerization

### Application Versions

The project contains three independent application directories:

```text
app-v1/
app-v2/
app-v3/
```

Each directory contains:

```text
Dockerfile
index.html
style.css
```

The application is a static web page served by Nginx. Each version uses a different background colour and version label to make deployment changes visible in the browser.

![The three application versions running locally: v1, v2 and v3.](screenshots/kubernetes-dashboard-versions-comparison.png)

*Local comparison of the blue v1, green v2 and yellow v3 application versions.*

### Image Naming and Tags

The local images were built with version-specific tags:

```text
kubernetes-dashboard:v1
kubernetes-dashboard:v2
kubernetes-dashboard:v3
```

![Locally built images in Docker Desktop.](screenshots/docker-images-details.png)

*Docker Desktop Local Images view showing the locally built v1, v2 and v3 images.*

The published Docker Hub images use the repository:

```text
ovidiun19/kubernetes-argocd-platform
```

Version tags:

```text
ovidiun19/kubernetes-argocd-platform:v1
ovidiun19/kubernetes-argocd-platform:v2
ovidiun19/kubernetes-argocd-platform:v3
```

The CI workflow also publishes commit-specific tags:

```text
v1-<commit-sha>
v2-<commit-sha>
v3-<commit-sha>
```

The workflow does not use the `latest` tag. Explicit version tags identify the application version being deployed.

### Local Image Availability in kind

The local-image loading procedure is documented in [Project Evolution](#project-evolution). The Kubernetes Deployment used `imagePullPolicy: IfNotPresent`, allowing a node to use an image already available locally instead of pulling it again when that image was present.

## Kubernetes Components

### Cluster

The local Kubernetes environment contained three nodes:

| Node | Role |
|---|---|
| `desktop-control-plane` | Control plane |
| `desktop-worker` | Worker |
| `desktop-worker2` | Worker |

All three nodes were verified as `Ready`. The kind cluster name was `desktop`, while the kubectl context was `docker-desktop`.

The initial application Pod placement observed during testing was two Pods on `desktop-worker` and one Pod on `desktop-worker2`. This records the observed placement for that deployment, not a guaranteed scheduling rule.

### Namespace

The application namespace is:

```text
kubernetes-dashboard
```

It was first created manually:

```powershell
kubectl create namespace kubernetes-dashboard
```

The namespace was subsequently declared in `kubernetes/namespace.yaml` and committed to Git, so it became part of the repository's declared Kubernetes configuration.

The Argo CD Application also defines the sync option `CreateNamespace=true`. This allows Argo CD to create the destination namespace if it does not already exist.

The application Deployment, Service and Pods were checked in the namespace using commands such as:

```powershell
kubectl get pods -n kubernetes-dashboard
kubectl get deployments -n kubernetes-dashboard
kubectl get services -n kubernetes-dashboard
```

### Deployment

The `kubernetes-dashboard` Deployment manages the application Pods. It is configured with:

- Three replicas.
- A Docker Hub application image for the GitOps deployment.
- `IfNotPresent` image pull policy.
- Liveness and readiness probes.
- Container resource requests and limits:
  - **Requests:** CPU `100m`, memory `64Mi`.
  - **Limits:** CPU `250m`, memory `128Mi`.

The Deployment controller maintains the requested replica count and creates replacement Pods when necessary.

![Deployment, application Pods with their nodes, and the NodePort Service.](screenshots/kubernetes-deployment-service.png)

*Deployment, application Pods with their nodes, and the NodePort Service.*

### Service

The application is exposed through a Kubernetes NodePort Service:

| Setting | Value |
|---|---|
| Service name | `kubernetes-dashboard` |
| Namespace | `kubernetes-dashboard` |
| Service port | `80` |
| Target port | `80` |
| NodePort | `30080` |

For browser testing from the Windows host, the application was accessed with:

```powershell
kubectl port-forward service/kubernetes-dashboard 8083:80 -n kubernetes-dashboard
```

The application was then available at:

```text
http://localhost:8083
```

![Application served through Kubernetes port-forward.](screenshots/kubernetes-service-browser.png)

*The v1 application accessed through the Kubernetes Service port-forward.*

Port `8083` is the local host port selected for port-forwarding. It forwards traffic to port `80` on the Kubernetes Service.

### Liveness and Readiness Probes

The Deployment defines HTTP GET liveness and readiness probes:

| Setting | Liveness probe | Readiness probe |
|---|---:|---:|
| HTTP path | `/` | `/` |
| Port | `80` | `80` |
| Initial delay | `10s` | `5s` |
| Period | `10s` | `5s` |
| Timeout | `1s` | `1s` |
| Failure threshold | `3` | `3` |

Timeout and failure threshold use Kubernetes default values.

The liveness probe checks whether the container is still functioning. Repeated liveness failures can cause Kubernetes to restart the container.

The readiness probe checks whether the application is ready to receive traffic. A Pod that is not ready is not treated as an available Service endpoint.

![Configured liveness and readiness probes.](screenshots/probes-liveness-readiness.png)

*Probe configuration inspected with kubectl.*

### Scaling

The Deployment was scaled from three to five replicas and then restored to three. This verified that Kubernetes adjusted the number of application Pods to match the requested replica count.

**Scale-out:** the Deployment was increased to five replicas.

![Deployment scaled to five replicas.](screenshots/kubernetes-scaling-5-replicas.png)

**Scale restored:** the Deployment was returned to three replicas.

![Deployment restored to three replicas.](screenshots/kubernetes-scaling-restored-3-replicas.png)

### Kubernetes Pod Self-Healing

A running application Pod was manually deleted. The Deployment controller detected that the actual number of Pods was below the desired replica count and created a replacement.

This demonstrated Kubernetes workload self-healing: the Deployment maintained the requested number of replicas.

![Kubernetes replaced a deleted application Pod.](screenshots/kubernetes-self-healing.png)

*Pod self-healing verified by checking the replacement Pod and Deployment state.*

### Node Failure and Recovery

A worker node was stopped during testing. Kubernetes detected the node failure and recreated the affected application Pods on an available node. The stopped worker was then restarted and the cluster returned to a healthy state.

Kubernetes did not automatically rebalance the existing Pods back to the recovered node. The test focused on workload availability during node failure and cluster recovery.

**Failure state:** the worker-node failure was triggered and the application workload was rescheduled.

![Kubernetes workload during worker-node failure.](screenshots/kubernetes-node-failure-recovery.png)

**Recovery state:** the worker node was restarted and the cluster returned to a Ready state.

![Kubernetes nodes after worker recovery.](screenshots/kubernetes-node-failure-restored.png)

## GitHub Actions – CI Pipeline

### Workflow

The CI workflow is defined in:

```text
.github/workflows/docker-publish.yml
```

It runs on pushes to the `main` branch when files in one of the application directories change. Changes to the workflow file can also trigger it. A manual `workflow_dispatch` trigger is available.

### Change Detection

The workflow detects changes in the following application directories:

```text
app-v1/
app-v2/
app-v3/
```

For a normal push-triggered run, only the image corresponding to a changed application directory is built and published. This avoids rebuilding all application images when only one version changes.

### Build and Publish

A `detect-changes` job identifies the changed application directories. Each `build-and-push` job then checks out the repository, sets up Docker Buildx, logs in to Docker Hub, and builds and pushes its corresponding image using the version tag and commit-specific tag.

The Docker Hub credentials are stored as GitHub repository secrets:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

The token is not stored in the repository.

![GitHub Actions run showing successful change detection and all three image build-and-push jobs.](screenshots/github-actions-run.png)

*GitHub Actions run #2: `detect-changes` and the `build-and-push` jobs for v1, v2 and v3 all succeeded. The run also displayed a Node.js 20 deprecation warning for the listed actions, which is noted under Future Improvements.*

### CI Scope

GitHub Actions handles application image building and publishing. It does not update the Kubernetes Deployment or deploy the application to the cluster. The Kubernetes image reference is changed in the Deployment manifest, and Argo CD handles deployment and reconciliation.

## GitOps – Argo CD

### Installation and Access

Argo CD was installed in a dedicated namespace:

```text
argocd
```

The web interface was accessed locally using:

```powershell
kubectl port-forward svc/argocd-server -n argocd 8084:443
```

The interface was available at:

```text
https://localhost:8084
```

The installed Argo CD version was verified as `v3.6.3`.

### Argo CD Application

The Application manifest is stored at:

```text
argocd/application.yaml
```

Its source and destination configuration is:

| Setting | Value |
|---|---|
| Repository | `https://github.com/OvidiuN19/kubernetes-argocd-platform.git` |
| Branch / target revision | `main` |
| Manifest path | `kubernetes` |
| Destination | `https://kubernetes.default.svc` |
| Destination namespace | `kubernetes-dashboard` |

The Application has automated synchronization enabled, with pruning and self-healing. It also uses the `CreateNamespace=true` sync option.

![Argo CD Application in Synced and Healthy state.](screenshots/argocd-application-synced.png)

*Argo CD Application status after synchronization.*

### Automated Sync

Argo CD monitors the configured Git repository and manifest path. When the Deployment manifest changes in Git, Argo CD detects the new desired state and applies it to the cluster.

This was verified by changing the Deployment image in Git and pushing the changes. Argo CD automatically synchronized the new image without a manual Sync operation.

**Deployment to v2:** the Git change selected the v2 image, and the cluster reported the updated image.

![Argo CD GitOps deployment to v2.](screenshots/argocd-v2-deployment-CLI.png)

**Deployment to v3:** the next Git change selected v3, which Argo CD synchronized automatically.

![Argo CD GitOps deployment to v3.](screenshots/argocd-v3-deployment-CLI.png)


### Self-Heal

Argo CD self-healing was tested by manually scaling the Kubernetes Deployment from three replicas to two.

The live cluster temporarily differed from the desired state in Git. Argo CD detected this drift and restored the Deployment to three replicas.

This is different from Kubernetes Pod self-healing:

- **Kubernetes self-healing** replaces failed or deleted Pods to maintain the Deployment replica count.
- **Argo CD self-healing** reconciles manual changes in the cluster with the desired configuration stored in Git.

![Argo CD self-healing reconciliation logs.](screenshots/argocd-self-heal-logs.png)

*Argo CD detected live-state drift and reconciled the Deployment with the desired replica count in Git.*

### Pruning

Argo CD pruning was tested using a temporary ConfigMap manifest added to the tracked `kubernetes` directory.

After the manifest was committed and pushed, Argo CD created the ConfigMap in the cluster. The manifest was then removed from Git. With pruning enabled, Argo CD detected that the resource was no longer part of the desired state and deleted the ConfigMap from the cluster.

The ConfigMap was used only for this test. It is not a permanent application component.

**Before removal:** the temporary ConfigMap was created after its manifest was committed to Git.

![Temporary ConfigMap present before pruning.](screenshots/argocd-prune-resource-created.png)

**After removal:** the manifest was deleted from Git, and Argo CD pruned the ConfigMap from the cluster.

![Temporary ConfigMap removed by Argo CD pruning.](screenshots/argocd-prune-verified.png)

### Git-Based Rollback

The GitOps rollback test followed these steps:

1. The Deployment was updated to use image `v3`.
2. The change was committed and pushed.
3. Argo CD automatically synchronized the `v3` image.
4. The `v3` deployment change was reverted in Git.
5. The revert commit was pushed to `main`.
6. Argo CD detected the new Git revision and automatically restored image `v2`.

The final Argo CD Application status was `Synced` and `Healthy`.

![Argo CD events showing synchronization to the v3 commit and later to the revert commit.](screenshots/argocd-gitops-sync-logs.png)

*Argo CD events show the automated synchronization to commit `c34ecdd` and the later synchronization to revert commit `62df7c4`.*

### Argo CD Reconciliation Timing

The first verification after the revert still showed image `v3` and the previous revision. A later verification showed image `v2` and the new revert revision after Argo CD completed reconciliation.

![Initial verification still showing v3, followed by successful reconciliation to v2.](screenshots/argocd-git-revert.png)

*The first check shows the pre-reconciliation state (`v3`); the subsequent check confirms the recovered state (`v2`) and the updated Git revision.*

## Rolling Updates & Rollback

The project demonstrates two different update and rollback approaches.

### Manual Kubernetes Rolling Update

A manual Kubernetes rolling update was performed by changing the Deployment image from the local `v1` image to the local `v2` image.

The rollout was checked using:

```powershell
kubectl rollout status deployment/kubernetes-dashboard -n kubernetes-dashboard
```

The Deployment was then rolled back using:

```powershell
kubectl rollout undo deployment/kubernetes-dashboard -n kubernetes-dashboard
```

The rollback restored the previous Deployment revision, which used `v1`.

**Rolling update:** the Deployment rollout from v1 to v2 was monitored with kubectl.

![Manual Kubernetes rolling update CLI output.](screenshots/kubernetes-rolling-update-cli.png)

![Application showing v2 after the rolling update.](screenshots/kubernetes-rolling-update-v2.png)

**Rollback:** the previous Deployment revision was restored with `kubectl rollout undo`.

![CLI verification of rollback to v1.](screenshots/kubernetes-rollback-v1-cli.png)

### GitOps Deployment Update

After Argo CD was configured, the Deployment image was changed through Git commits:

```text
v1 → v2 → v3
```

Each manifest change was automatically synchronized by Argo CD.

### Git Revert

The `v3` change was reverted through Git rather than by manually changing the live Deployment. The revert commit restored the manifest to the `v2` image, and Argo CD reconciled the cluster with that Git revision.

These tests demonstrate the distinction between a Kubernetes rollout rollback and a GitOps rollback:

- `kubectl rollout undo` restores a previous Deployment revision directly in Kubernetes.
- `git revert` creates a new Git commit that reverses a previous change; Argo CD then applies the resulting desired state.

During the manual `kubectl rollout undo` operation, kubectl also displayed a warning that the Deployment had been managed with `kubectl apply`. The warning did not prevent the rollback and was not treated as a failed test.

## Deployment Workflow

The implemented delivery process separates image publishing from deployment:

1. A developer changes an application version and pushes the change to the GitHub `main` branch.
2. GitHub Actions detects the changed application directory, builds the corresponding Docker image and pushes it to Docker Hub.
3. When a new image version is to be deployed, the image tag in `kubernetes/deployment.yaml` is updated and the manifest change is committed to Git.
4. Argo CD detects the manifest change in the tracked Git path.
5. Argo CD synchronizes the desired state with the Kubernetes cluster.
6. Kubernetes performs the Deployment update and maintains the configured replicas.
7. The deployed application version is verified through the browser and Kubernetes/Argo CD status.

## Testing & Validation

The following table summarizes the behaviours tested during the project.

| Test | Result | Validation |
|---|---|---|
| Application versions | Passed | `v1`, `v2` and `v3` built and visually distinguished |
| Local Docker images | Passed | Three versioned images built and loaded into all three kind nodes |
| Cluster readiness | Passed | All three Kubernetes nodes reported `Ready` |
| Deployment and Service | Passed | Three application replicas available; browser access through port-forward |
| Liveness and readiness probes | Configuration verified | HTTP GET `/` on port `80`; delays, periods, timeout and failure threshold documented above |
| Kubernetes scaling | Passed | Replicas scaled from 3 to 5 and back to 3 |
| Kubernetes Pod self-healing | Passed | Deleted Pod was replaced |
| Worker-node failure and recovery | Passed | Affected Pods recreated on an available node; worker restarted |
| Manual rolling update and rollback | Passed | `v1` → `v2`, then `kubectl rollout undo` restored `v1` |
| GitHub Actions image publishing | Passed | Workflow jobs succeeded; version and commit-specific tags confirmed in Docker Hub |
| Argo CD automated sync | Passed | Git changes deployed `v1` → `v2` → `v3` automatically |
| Git-based rollback | Passed | Reverting the `v3` commit restored `v2` |
| Argo CD self-heal | Passed | Manual scale from 3 to 2 was reconciled back to 3 |
| Argo CD prune | Passed | Temporary ConfigMap was deleted after its manifest was removed from Git |
| Final application state | Passed | Deployment `3/3`; three Pods Running and ready; Argo CD `Synced` and `Healthy`; active image `v2` |

## Problems Encountered & Resolutions

### Kubernetes NodePort Access from the Host

The application Service was configured as NodePort `30080`, but accessing `localhost:30080` from Windows did not work in the local kind-based Docker Desktop environment because the kind node ports were not published to the host.

**Resolution:** The application was accessed using Kubernetes port-forwarding:

```powershell
kubectl port-forward service/kubernetes-dashboard 8083:80 -n kubernetes-dashboard
```

### Argo CD Installation – CRD Annotation Size

The initial standard installation command encountered an error related to the size of the Kubernetes CustomResourceDefinition annotations.

**Resolution:** The installation was completed using server-side apply with force-conflicts:

```powershell
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

The Argo CD components subsequently reached the Running state.

### Browser Cache After Application Version Changes

During version changes and rollback testing, the browser initially displayed an older visual style even though the Deployment image had changed.

**Resolution:** A hard refresh (`Ctrl + F5`) forced the browser to reload the application resources. The expected version and styling were then displayed. Kubernetes and Argo CD state were checked separately.

### GitOps Reconciliation

The first post-revert check still showed the previous revision; a later check confirmed image `v2` after reconciliation. See [Argo CD Reconciliation Timing](#argo-cd-reconciliation-timing) in the GitOps section for the evidence and sequence.

## Cleanup

The following commands remove the application resources:

```powershell
kubectl delete application kubernetes-dashboard -n argocd
kubectl delete namespace kubernetes-dashboard
```

To remove the Argo CD installation:

```powershell
kubectl delete namespace argocd
```

To stop the local Kubernetes environment, use Docker Desktop to stop or disable its Kubernetes cluster.

These commands are destructive and should only be used when the project environment is no longer needed.

## Future Improvements

The following items are possible extensions and are not part of the current implementation:

- **Pin the Argo CD installation version.** Argo CD was installed from the `stable` manifest URL; pinning a specific release would make installation more reproducible.
- **Automate image tag updates in the Kubernetes manifest.** The Deployment image reference is currently updated manually in Git after an image is published.
- **Protect published image tags from overwriting.** Add an image-tag immutability or equivalent protection strategy.
- **Add application tests to CI.** Extend the current build-and-publish workflow with automated application validation.
- **Add image vulnerability scanning.** Include a container image security scanning step in the CI pipeline.
- **Add monitoring and observability.** Introduce metrics, dashboards and alerting for the cluster and application.
- **Update GitHub Actions for runtime compatibility.** The workflow run displayed a Node.js 20 deprecation warning for actions that were being forced to run on Node.js 24. Review and update the action versions when appropriate.

## Contact

- **GitHub:** [OvidiuN19](https://github.com/OvidiuN19)
- **Repository:** [kubernetes-argocd-platform](https://github.com/OvidiuN19/kubernetes-argocd-platform)
- **LinkedIn:** [Ovidiu Neagu](https://linkedin.com/in/ovidiu-neagu-4680a8194)
