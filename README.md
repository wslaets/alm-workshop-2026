# ALM Workshop 2026

## Introduction

Hi everyone! Welcome to the **ALM Workshop 2026**!

This workshop is designed to give you hands-on experience with:
* Learning new and unfamiliar technologies.
* Implementing **Continuous Integration (CI) and Application Lifecycle Management (ALM)** concepts.
* Applying the theory you’ve learned in a real-world setup.

To make things more interesting, we’ll be using technologies that you may not have worked with before:
* **Golang** – A modern programming language known for its efficiency and simplicity.
* **Quay** – A container registry for storing and managing container images.
* **GitHub Codespaces / Dev Containers** – A development environment that works in the cloud.
* **GitHub Actions** – A CI/CD pipeline tool for automating software workflows.
* **RedHat OpenShift** – A Kubernetes-based container platform for deploying applications.

## Workshop Structure

The workshop is divided into several tasks, each serving as a checkpoint. If you get stuck or run out of time, you can always check out the corresponding solution branch to catch up.

### What we're building

A typical ALM setup: every change is built automatically, releases get a version number, and each environment has its own branch and its own deployment.

```mermaid
gitGraph
    commit id: "initial"
    commit id: "build pipeline" tag: "1.0.0"
    branch dev
    commit id: "feature"
    commit id: "fix" tag: "1.1.0"
    branch tst
    commit id: "promote 1.1.0"
```

```mermaid
flowchart LR
    dev(["Developer"]) -->|push| repo["Git repository<br/>one branch per environment"]
    repo -->|every push, every release| ci["CI<br/>build and push image"]
    ci --> reg[("Container registry<br/>versioned images")]
    repo -->|push to an environment branch| cd["CD<br/>apply infrastructure as code"]
    cd --> DEV["DEV environment"]
    cd --> TST["TST environment"]
    reg -. image pull .-> DEV
    reg -. image pull .-> TST
```

---

## Before the workshop

Create these accounts at home, so we don't lose time on sign-ups and verification during the workshop:
1. A [**GitHub**](https://github.com/signup) account.
2. A [**Quay.io**](https://quay.io/) account. You sign in with a Red Hat account, which you can create on the same page.
3. Activate the [**Red Hat Developer Sandbox**](https://sandbox.redhat.com/) with that same Red Hat account. This needs a phone number for verification.
    * The Sandbox is a free 30-day trial, so don't activate it more than a few weeks before the workshop.

---

## Prerequisites

Before starting, follow these steps:
1. **Fork** this repository to your own GitHub account.
    * Uncheck **Copy the main branch only**, so you also get the solution branches.
2. Start a **GitHub CodeSpace** from the `main` branch.

    ![Create Codespace](docs/github-create-codespace.png)
    * This may take **2+ minutes**, so be patient.
    * You may get pop-ups asking to install extensions—accept them.
    * Check that the OpenShift CLI is installed with `oc version --client`. If `oc` is not found, run `bash .devcontainer/install-oc.sh`.

3. Review the repository structure:
    * **.devcontainer/devcontainer.json** – Configures our development environment.
    * **.github/workflows/** - Contains our yaml files for our CI/CD pipelines.
    * **.github/cd.yaml** - A template for the deployment pipeline, which you will use in Task 4.
    * **infra/openshift.yaml** – Contains our Kubernetes resources.
    * **workshop-service/** – Contains the source code.
    * **Dockerfile** – A multi-stage build file for our Go application.


4. Test your Docker setup by building and running the image:
    ```sh
    docker build -t test-workshop . --progress=plain
    docker run -p 3000:3000 test-workshop
    ```
    * Your app should be accessible via the **GitHub workspace URL** or **localhost**.
      * If you missed the popup you can click on the little transmission tower in the bottom left

      ![VSCode Transmission Tower](docs/vscode-portforward.png)

    * Visit the `/workshop` endpoint to check if it works.
      * You can also share your links that GitHub codespaces generate when you're running your application, but by default the connection is set to private! 
      * You can change the visibilty in the same ports tab as before as you can see in the image.

      ![Change port visibility](docs/vscode-port-visiblity.png)

Now that we have a working development environment, let's move on!

### Names we all use

Use exactly these names, so your setup matches the solution branches and we can help you faster:

| What | Name |
|---|---|
| Quay repository | `alm-workshop`, **Public** |
| Quay robot account | any name, with **Write** permission on `alm-workshop` |
| GitHub repository **secrets** | `QUAY_USERNAME`, `QUAY_PASSWORD`, `OPENSHIFT_TOKEN` |
| Branches | `dev`, `tst` |
| Releases | `1.0.0`, `1.1.0`, without a `v` |
| OpenShift project | `<your-username>-dev`, created for you by the Sandbox |

---

## Tasks

### **Task 1: Setting Up a CI Pipeline**
#### **Problem Statement**
Currently, we only have a local development setup. Our goal is to:
* Work with multiple developers while ensuring **consistent, repeatable builds**.
* Follow **Software Development Lifecycle (SDLC)** best practices.
* Deploy our application publicly in a reliable manner.

#### **Solution Approach**
We'll set up a **GitHub Actions pipeline** to automate the build process.

#### **Steps**
1. A pre-configured **GitHub Actions workflow** file is already available in `.github/workflows/ci.yaml` for this task.
2. Make sure you enable workflows on your GitHub Actions tab.
   
   ![Enable GitHub Workflows](docs/enable-workflow.png)

3. Modify the steps to **build** and **push** the container image to [**Quay.io**](https://quay.io/).
4. Use a [**Robot Account**](https://docs.quay.io/glossary/robot-accounts.html) to authenticate with Quay.io.
   * **HINTS**: 
     * The full image name is `quay.io/<your-quay-username>/alm-workshop`. Does the push fail with an error about `docker.io`? Then check what you passed to `images`.
     * Create the repository in Quay first and make it **Public**. The free Quay plan has no private repositories, and OpenShift can't pull a private image without extra setup.
     * How will you manage your quay Robot User password in the pipeline?
     * Does the robot account have enough permissions on the repository in quay?
5. Validate the deployment by pulling the container image and running it locally:
    ```sh
    docker run -p 3000:3000 quay.io/<your-username>/alm-workshop:<tag>
    ```
   * You can find the tag in your `quay.io` repository
---

### **Task 2: Implementing Semantic Versioning (SemVer)**
#### **Problem Statement**
Currently, all builds result in an unversioned image, making it hard to track releases.

#### **Solution Approach**
We'll implement **Semantic Versioning (SemVer)** to tag images correctly upon release.

This means that when you create a GitHub release with a certain SemVer, the pipeline should be ran again and the docker-image should be `<quay-user>/alm-workshop:x.x.x`

#### **Steps**
1. Modify the CI pipeline to trigger on **GitHub Releases**.
   * **HINT**: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#release
   * **HINT**: the image tags are decided in the **metadata** step. Look at [`type=semver`](https://github.com/docker/metadata-action#typesemver).
   * **HINT**: setting `tags:` yourself replaces the default tags. Do you still get your branch tag?
2. Create a **GitHub release** for version `1.0.0`.
   * You'll also get a `latest` tag: the SemVer rule adds it for every release.
   * Fixed your pipeline after a failed release? Re-running the release uses the old workflow file. Delete the release and its tag, then create the release again.

---

### **Task 3: Deploying to OpenShift (Manual)**
#### **Problem Statement**
Right now, our application is only running locally. We need a **publicly accessible deployment**.

#### **Solution Approach**
We'll deploy our container to **RedHat OpenShift Sandbox**.

#### **Steps**
1. Log in to the [Red Hat Developer Sandbox](https://sandbox.redhat.com/).
2. You should be able to launch OpenShift
   
   ![OpenShift Launch](docs/redhat-dev-sandbox.png)
   
3. Click the **+** button in the top right corner and choose **Container images**.
4. Deploy your Quay.io container image by using the image registry URL.
   * Runtime icon = Golang
   * Deploy resource type = deployment
   * Rest should be OK by default
5. Verify the deployment in **Workloads > Topology** and try to access the remote endpoint.
   * Click the little arrow icon above your application to open the route.
   
   ![OpenShift Route](docs/openshift-topology-open-route.png)

---

### **Task 4: Automating OpenShift Deployments**
#### **Problem Statement**
Manually deploying an application for every change is time-consuming and error-prone.

#### **Solution Approach**
We'll use **Infrastructure as Code (IaC)** to automate OpenShift deployments.

#### **Steps**
1. Delete the manual deployment from **Workloads > Topology**.

    ![Delete application](docs/openshift-delete-app.png)

2. Create a new branch `dev` from `main`.
3. Read the openshift.yaml to understand the Kubernetes resources and what they do.
4. Modify `openshift.yaml` to use your Quay.io image.
5. Login to the cluster from a CLI: click your username in the top right corner and choose **Copy login command**.
   
    ![OpenShift Login command](docs/openshift-login-command.png)

    * Run the `oc login ...` command in your Codespace terminal, then select your project with `oc project <your-username>-dev`. Without it, your commands run in `default` and fail with **Forbidden**.

6. You should now be able to do several commands using the OpenShift CLI:
   * `oc get pods` to see your pods that are running
   * `oc get deployments` will show you the deployment resource that OpenShift created for us in the previous step
   * `oc get svc` will show the services
   * `oc get routes` will show the routes & the urls from which you can connect
   * `oc apply -f infra/openshift.yaml` will deploy your application
7. Automate this deployment process by modifying the `cd.yaml` pipeline.
   * Move the file from `.github/` to `.github/workflows/` so the pipeline will automatically be picked up by GitHub Actions.
   * Provide the correct secrets to login to the OpenShift cluster from your repository.
     * The server URL is in the login command. Your namespace is shown as **Project** in the console, for example `<your-username>-dev`.
   * Make sure that this pipeline only runs from the dev branch.
   * Don't use your personal login token in the pipeline. The `oc-login` action runs `oc logout` at the end of every job, which revokes a personal token, so your next run fails with "The token provided is invalid or expired". Create a service account for the pipeline instead:
     ```sh
     oc project <your-username>-dev
     oc create serviceaccount github-deployer
     oc policy add-role-to-user edit -z github-deployer
     echo '{"apiVersion":"v1","kind":"Secret","metadata":{"name":"github-deployer-token","annotations":{"kubernetes.io/service-account.name":"github-deployer"}},"type":"kubernetes.io/service-account-token"}' | oc apply -f -
     ```
   * Store its token as the `OPENSHIFT_TOKEN` repository secret. The token is one very long line, so copy it from the editor instead of the terminal:
     ```sh
     oc get secret github-deployer-token -o jsonpath='{.data.token}' | base64 -d > /tmp/token.txt && code /tmp/token.txt
     ```
     Select all, copy, paste it into the secret, then `rm /tmp/token.txt`. The token starts with `eyJ`.
     * **HINT**: Why `edit` and not `admin`? Give the pipeline only the rights it needs.
8. Make a change in the openshift.yaml (update the replicas) and let the pipeline apply the changes.
9. Validate the changes via the UI or via the CLI.

---

### **Task 5: Updating the Application Code**
#### **Problem Statement**
Our `/workshop` endpoint lacks customization and fun elements.

#### **Solution Approach**
We'll update the application to:
* Add your **name** to the list of participants.
* Introduce a new field: `SweaterScore` that holds a numeric value of 1-10 on the presentators sweaters.
* Provide **validation** on this range.
* Set the **default SweaterScore via an environment variable**.

#### **Steps**
1. Modify the application code (`workshop.go`).
2. Validate that it works locally.
3. Set the environment variable in `openshift.yaml` too, so the deployed application also gets a default SweaterScore.
4. Release this update as **version 1.1.0**.

---

### **Task 6: Creating a New Environment (TST)**
#### **Problem Statement**
Right now, we only have a **DEV** environment. We need a **TST** (Test) environment.

#### **Solution Approach**
We'll create a separate **TST branch** and adjust configurations accordingly.

#### **Steps**
1. Create a new branch `tst` from `dev`.
2. Modify the `openshift.yaml` to:
    * Use different names for **Deployment, Service, and Route** by using `tst-` instead of `dev-`.
      * Normally we would use "Namespaces" to avoid naming conflicts, but the OpenShift Sandbox does not allow us to create multiple namespaces due to security risks.
    * Ensure it deploys only released versions (not latest dev builds).
3. Update the pipeline to trigger on the **TST branch**.
   * **HINT**: is there still a hardcoded `dev-` name in your pipeline?
4. Deploy version **1.0.0**, then later **update to 1.1.0**.

---

## **Congratulations! 🎉**
You now have a fully functional **CI/CD pipeline**, supporting automated builds, releases, and deployments!

The next step is to now improve upon this, so that you as a developer can focus solely on producing the code. Choose some of the extra tasks below.

## **Extra tasks**
The extra tasks are ordered from most to least important for a complete ALM setup, but you can pick them in any order. Each task lists a rough time, and there are no solution branches for these.

### **Extra 1: Tests in the pipeline** (~30 min)
#### **Problem Statement**
The pipeline builds and ships code without ever testing it.

#### **Steps**
1. Write a Go test for the SweaterScore validation (`workshop_test.go`, using `net/http/httptest`).
2. Run it locally with `go test ./...`.
3. Add a `RUN go test ./...` to the build stage of the `Dockerfile`, so a failing test fails the image build.
4. Break the validation on purpose and watch the pipeline go red.

---

### **Extra 2: Protecting `main` with pull requests** (~15 min)
#### **Problem Statement**
Anyone can push straight to `main`, even code that doesn't build, and nobody reviews it.

#### **Steps**
1. Let the CI pipeline also run on `pull_request`.
2. Go to **Settings > Rules > Rulesets** and create a branch ruleset for `main`.
3. Require a pull request before merging and a passing CI run as status check.
4. Try to push directly to `main`, then do the same change through a pull request.

---

### **Extra 3: Traceability from issue to deployment** (~15 min)
#### **Problem Statement**
Months later, nobody knows why a change was made or in which version it shipped.

#### **Steps**
1. Create a GitHub issue for a small change, for example "Add a sweater to the participant list".
2. Create a branch from the issue (**Development > Create a branch** on the issue page).
3. Open a pull request with `Fixes #<issue number>` in the description and merge it. The issue closes automatically.
4. Create a release with **Generate release notes** and check that your pull request is listed.
5. Check **Deployments** on your repository page: you can see which commit runs in which environment.

---

### **Extra 4: Automatic versioning** (~45 min)
#### **Problem Statement**
Someone has to decide the next version number and create every release by hand.

#### **Steps**
1. Write your commit messages as [Conventional Commits](https://www.conventionalcommits.org/): `fix:` gives a patch version, `feat:` a minor version.
2. Add [release-please](https://github.com/googleapis/release-please-action) to `main`. It keeps a release pull request open with the next version and a changelog. Merging it creates the release.
   * **HINT**: a release created with the default `GITHUB_TOKEN` does not trigger other workflows, so your CI won't build the image. Build it in the same workflow when release-please reports `release_created`.
   * **HINT**: release-please tags as `v1.2.0`. Does your SemVer tag rule still produce `1.2.0`?

---

### **Extra 5: Deploy every release automatically** (~30 min)
#### **Problem Statement**
After every release you still edit the image tag in `openshift.yaml` by hand.

#### **Steps**
1. Trigger your CD pipeline when a release is published.
2. Deploy exactly the image of that release to DEV, for example with `oc set image`, or with `kustomize edit set image` if you did Extra 10.
   * **HINT**: the version is in `github.event.release.tag_name`.
   * **HINT**: if the pipeline sets the tag, what does the tag in `openshift.yaml` still mean? Which one is the truth?

---

### **Extra 6: Promote one image with an approval** (~45 min)
#### **Problem Statement**
With a branch per environment, DEV and TST can drift apart. A better practice is to build once and promote the same image.

#### **Steps**
1. Create a GitHub Environment `tst` with yourself as **required reviewer**.
2. Extend the CD pipeline with a second job that deploys the same image tag to TST after DEV succeeds.
3. The TST job waits for your approval before it runs.
   * **HINT**: pass the image tag from one job to the next with job `outputs`.

---

### **Extra 7: Rollback** (~15 min)
#### **Problem Statement**
A bad release reached TST. How fast can you go back?

#### **Steps**
1. Deploy a release with a visible bug.
2. Roll back in two ways and time both:
   * directly on the cluster with `oc rollout undo`.
   * through your pipeline, by deploying the previous version again.
3. Which way keeps Git as the source of truth? What happens at the next deploy after an `oc rollout undo`?

---

### **Extra 8: Health probes** (~15 min)
#### **Problem Statement**
OpenShift only knows that your container process runs, not whether the application inside actually answers.

#### **Steps**
1. The application already has a `/health` endpoint (see `main.go`).
2. Add a `livenessProbe` and a `readinessProbe` to the container in `openshift.yaml` that call it.
3. Push and check the probes in the console (**Workloads > Pods > your pod > Events**).
   * **HINT**: what happens if you point the probe at a path that doesn't exist?

---

### **Extra 9: Code quality and security scanning** (~20 min)
#### **Problem Statement**
Tests check behaviour, but not code smells or known vulnerabilities.

#### **Steps**
1. Add [golangci-lint](https://github.com/golangci/golangci-lint-action) to your CI pipeline.
2. Turn on CodeQL in your repository settings: **Code scanning > Default setup**.
3. Check the **Security** scan of your image tags in Quay. Which vulnerabilities come from the base image?

---

### **Extra 10: Kustomize** (~30 min)
#### **Problem Statement**
For TST you copied the whole `openshift.yaml` and renamed every resource. Every change now has to be made twice.

#### **Steps**
1. Move the manifest into a `base` folder, with overlays for `dev` and `tst` that only set what differs: name prefix, image tag and replicas.
2. Deploy with `oc apply -k` instead of `oc apply -f`.
   * See the [Kustomize docs](https://kubectl.docs.kubernetes.io/references/kustomize/).

---

### **Extra 11: Securing your supply chain** (~20 min)
#### **Problem Statement**
Your pipeline trusts every action tag and base image it uses. If one of them gets compromised or moved, so does your build.

#### **Steps**
1. Pin the actions in your workflows to a full commit SHA instead of a tag.
2. Add a `.github/dependabot.yml` that keeps your actions, Go modules and Docker base image up to date with [Dependabot](https://docs.github.com/en/code-security/dependabot).
3. Turn on [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases), so a release tag like `1.0.0` can never be moved.

---

### **Extra 12: A smaller container image** (~20 min)
#### **Problem Statement**
The run stage of the `Dockerfile` uses the full Go image, so the final image is much bigger than the one binary it runs. A smaller image also has fewer vulnerabilities (see Extra 9).

#### **Steps**
1. Note the current image size in Quay.
2. Swap the run stage for a minimal base image, for example `gcr.io/distroless/static` or `scratch`.
   * **HINT**: a minimal image has no C libraries. Build with `CGO_ENABLED=0`.
3. Compare the size and the vulnerability count, and check that the app still starts on OpenShift.

---

### **Extra 13: Custom image tags** (~20 min)
#### **Problem Statement**
Builds on a branch overwrite one tag per branch name, so you can't tell which commit an image came from.

#### **Steps**
1. Change the `tags:` of the metadata action so that:
   * builds on other branches than `main` are tagged `<name>:dev-<commitHash>`, with the first 8 characters of the commit hash.
   * releases keep their SemVer tag.
   * **HINT**: look at `type=sha` in the [metadata action docs](https://github.com/docker/metadata-action#tags-input).

---

### **Extra 14: Horizontal Pod Autoscaling** (~30 min)
#### **Problem Statement**
A fixed number of replicas is either too many when it's quiet or too few under load.

#### **Steps**
1. Add CPU `resources.requests` to your container. The autoscaler needs them to calculate the usage.
2. Add a `HorizontalPodAutoscaler` that scales between 1 and 3 pods on CPU.
3. Generate load with a `while true; do curl ...; done` loop and watch the pods with `oc get hpa -w`.

---

### **Extra 15: A metrics endpoint** (~30 min)
#### **Problem Statement**
You can't see how your application behaves once it runs.

#### **Steps**
1. Add a `/metrics` endpoint with the [Prometheus Go client](https://github.com/prometheus/client_golang).
2. Count the requests on `/workshop` with a counter.
3. Check the endpoint via your route.

---

### **Extra 16: Helm charts** (~45 min)
#### **Problem Statement**
Same problem as Extra 10, solved with the most popular packaging tool for Kubernetes.

#### **Steps**
1. Turn `openshift.yaml` into a [Helm chart](https://helm.sh/) with a `values-dev.yaml` and a `values-tst.yaml`.
2. Replace `oc apply` in the pipeline with `helm upgrade --install`.

---

### **Extra 17: Coding with an AI assistant** (~20 min)
#### **Problem Statement**
AI assistants can write code fast, but you stay responsible for what you merge.

#### **Steps**
1. Ask GitHub Copilot (in agent mode) to write the test from Extra 1, or a new field like SweaterScore.
2. Review its work critically in a pull request before you merge it. Does it test what you think it tests?

---

Happy coding! 🚀