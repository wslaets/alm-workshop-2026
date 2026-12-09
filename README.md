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
2. Start a **GitHub CodeSpace** from the `main` branch.

    ![Create Codespace](docs/github-create-codespace.png)
    * This may take **2+ minutes**, so be patient.
    * You may get pop-ups asking to install extensions—accept them.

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
     * The image name should be as such `quay.io/<your-username>/alm-workshop` to properly push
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
2. Create a **GitHub release** for version `1.0.0`.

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
4. Deploy version **1.0.0**, then later **update to 1.1.0**.

---

## **Congratulations! 🎉**
You now have a fully functional **CI/CD pipeline**, supporting automated builds, releases, and deployments!

The next step is to now improve upon this, so that you as a developer can focus solely on producing the code. Choose some of the extra tasks to do.

### **Extras**
Try improving your setup with:
* Custom Docker tags
  * Do custom tags for your docker builds, right now it takes the branch name but try something as followed:
    * On `main` branch, should be tagged as such `<name>:latest`.
    * On other branches, should be tagged as such `<name>:dev-<commitHash>` with the hash being a substring of 8 characters.
* Automatic deployment triggers
  * The `dev` Openshift environment should always the use the `:latest` image that is created when a developer pushes code to main and the build succeeds.
  * Create a trigger in your pipeline that automatically restarts the deployment on Openshift.
* Lightweight container images
  * Right now we're using the default Golang Docker image but we can speed up the build process by picking a smaller base image.
* Automated tests in Docker
  * Write a Go test & add tests execution to the multi-stage Dockerfile.
* Adding a metrics endpoint
  * Add a metrics endpoint to your application that will give you insights into the application performance.
* Implementing Helm Charts
  * [Helm charts](https://helm.sh/) are the most popular way of managing Kubernetes resources, because you can use advanced templating features.
  * Helm charts will replace our current kubectl apply and deploy method.
* Configuring Horizontal Pod Autoscaling
  * Add a Horizontal Pod Autoscaler that automatically spins up extra pods when the CPU usage goes up.
  * The autoscaler needs CPU `resources.requests` on your container to calculate the usage.
  * Simulate a load with Postman or just a bash while loop with curl.
* Health probes
  * The application already has a `/health` endpoint. Add a liveness and readiness probe to the Deployment that use it.
* Protecting `main`
  * Add a ruleset so changes to `main` can only go through a pull request with a successful CI build.
* Promoting one image instead of rebuilding per environment
  * Instead of a branch per environment, deploy the same image to DEV and then to TST.
  * Use [GitHub Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) with a required reviewer to approve the deployment to TST.
* Securing your supply chain
  * Pin the actions in your workflows to a full commit SHA instead of a tag.
  * Let [Dependabot](https://docs.github.com/en/code-security/dependabot) keep your actions, Go modules and Docker base image up to date.
  * Turn on [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases), so a release tag like `1.0.0` can never be moved.
* Kustomize
  * Use [Kustomize](https://kubectl.docs.kubernetes.io/references/kustomize/) overlays for `dev` and `tst`, instead of copying the whole `openshift.yaml` and renaming every resource.
* Coding with an AI assistant
  * Let GitHub Copilot (in agent mode) write a Go test or the SweaterScore change, and review its work before you merge it.

Happy coding! 🚀