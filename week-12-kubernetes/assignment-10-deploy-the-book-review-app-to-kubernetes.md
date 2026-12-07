# Assignment 10 — Capstone: Deploy the Book Review App to Kubernetes

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Deploy the Book Review App as a production-style three-tier application using Kubernetes manifests or Helm charts, with an accessible frontend, an internal backend, and a managed or persistent MySQL database.

---

## Submission Details

**Full Name:** Evangeline Obeta

**Kubernetes Platform:** Azure

**Namespace:** book-review

**Frontend URL or IP:** http://20.72.128.224/

**Access Method:** Public Azure LoadBalancer Service (frontend, port 80) → Nginx sidecar → Next.js; /api requests are proxied to the internal backend Service (ClusterIP, port 3001).

**GitHub Manifests or Helm Chart URL:** https://github.com/EAgeless/devops-micro-internship-pravinmishra.git

**Architecture Diagram:** ![Architecture Diagram](screenshots/Wk-12-Ass-10-scrn-3.png)

---

# Task 1 — Prepare the Kubernetes Cluster and Project

## Goal

Prepare the cluster, application source, container images, and tooling needed for the deployment.

### Evidence

#### Screenshot 1 — Active Kubernetes context and Ready nodes

![Active Kubernetes context and Ready nodes](screenshots/Wk-12-Ass-10-scrn-1.png)

---

#### Screenshot 2 — If using Helm: Output of `helm version`

Not applicable

---

# Task 2 — Design the Three-Tier Kubernetes Architecture

## Goal

Document the workloads, networking, configuration, storage, and permitted communication paths before deployment.

### Evidence

#### Screenshot 3 — Completed Kubernetes architecture diagram

![Completed Kubernetes architecture diagram](screenshots/Wk-12-Ass-10-scrn-3.png)

---

# Task 3 — Create ConfigMaps and Secrets

## Goal

Provide application configuration and credentials without embedding sensitive values in images or committing them to Git.

### Evidence

#### Screenshot 4 — ConfigMap configuration or describe output showing non-sensitive values

![ConfigMap configuration](screenshots/Wk-12-Ass-10-scrn-4.png)

---

#### Screenshot 5 — Secret references or describe output showing names and keys without sensitive values

![Secret references](screenshots/Wk-12-Ass-10-scrn-5.png)

---

# Task 4 — Deploy and Configure the MySQL Data Tier

## Goal

Provide persistent MySQL storage and allow the backend to connect without exposing the database publicly.

### Evidence

#### Screenshot 6 — Managed MySQL status or MySQL StatefulSet and PVC status

![Managed MySQL status](screenshots/Wk-12-Ass-10-scrn-6.png)

---

#### Screenshot 7 — Successful database connectivity or schema verification with credentials hidden

![Successful database connectivity](screenshots/Wk-12-Ass-10-scrn-7.png)

---

# Task 5 — Deploy the Backend Application Tier

## Goal

Run one or two Node.js/Express backend replicas on port 3001 and expose them through an internal ClusterIP Service.

### Evidence

#### Screenshot 8 — Backend Deployment, ready Pods, and internal Service

![Backend Deployment, ready Pods, and internal Service](screenshots/Wk-12-Ass-10-scrn-8.png)

---

#### Screenshot 9 — Backend startup logs and database connectivity evidence

If the application does not log successful database connections, provide a successful database-backed request alongside the startup logs.

![Backend startup logs](screenshots/Wk-12-Ass-10-scrn-9.png)

---

# Task 6 — Deploy the Frontend and Configure Nginx

## Goal

Run the Next.js frontend behind Nginx on port 80 and proxy API requests to the internal backend Service.

### Evidence

#### Screenshot 10 — Frontend Deployment and Ready Pods

![Frontend Deployment and Ready Pods](screenshots/Wk-12-Ass-10-scrn-10.png)

---

#### Screenshot 11 — Nginx reverse-proxy configuration showing the internal backend Service name and port 3001

![Nginx reverse-proxy configuration](screenshots/Wk-12-Ass-10-scrn-11.png)

---

# Task 7 — Configure External and Internal Networking

## Goal

Expose the frontend and enforce the intended communication path between application tiers.

### Evidence

#### Screenshot 12 — Frontend LoadBalancer or Ingress configuration and assigned endpoint, or documented local access method

![Frontend LoadBalancer or Ingress](screenshots/Wk-12-Ass-10-scrn-12.png)

---

#### Screenshot 13 — Internal backend Service and NetworkPolicy or equivalent restriction, with access-test evidence

![Internal backend Service and NetworkPolicy](screenshots/Wk-12-Ass-10-scrn-13.png)

---

# Task 8 — Validate the Application End to End

## Goal

Prove that the frontend, backend, and MySQL database work together and collect operational evidence.

### Evidence

#### Screenshot 14 — `kubectl get all` output for the book-review namespace

![`kubectl get all` output](screenshots/Wk-12-Ass-10-scrn-14.png)

---

#### Screenshot 15 — Functional Book Review App in the browser with the URL visible, including evidence of a successful user flow

![Functional Book Review App in the browser](screenshots/Wk-12-Ass-10-scrn-15.png)

---

#### Screenshot 16 — Frontend or Nginx container logs

![Frontend or Nginx container logs](screenshots/Wk-12-Ass-10-scrn-16A.png)


![Frontend or Nginx container logs](screenshots/Wk-12-Ass-10-scrn-16B.png)

---

#### Screenshot 17 — Backend logs and evidence of a successful database-backed operation

![Backend logs and evidence of a successful database-backed](screenshots/Wk-12-Ass-10-scrn-17.png)

---

#### Screenshot 18 — Optional: Kubernetes dashboard

![Kubernetes dashboard](screenshots/Wk-12-Ass-10-scrn-18.png)

Multiple images may be included under a screenshot number when needed to demonstrate the complete user flow.

---

# Task 9 — Optional: Implement Production Improvements

## Goal

Add selected improvements without breaking the required three-tier architecture.

### Evidence

#### Screenshot 19 — Optional: Evidence of selected Helm, HPA, probe, or TLS improvements

Not applicable

---

# Task 10 — Publish Your Book Review App Deployment on LinkedIn

## Goal

Explain your three-tier architecture, demonstrate the working application, and share what you learned.

### Evidence

#### Screenshot 20 — Published LinkedIn post about your Book Review App deployment on Kubernetes

![LinkedIn post](screenshots/Wk-12-Ass-Lnkdn.jpeg)

### LinkedIn Post URL

https://lnkd.in/p/dGKrbfqg

---

# Final Summary

## What Worked

Describe the application components and user flows you successfully deployed and tested.

I deployed the Book Review App to Azure Kubernetes Service in the book-review namespace as three tiers. The Next.js frontend runs with an Nginx container in the same Pod and is exposed through a public Azure LoadBalancer Service. The Node.js/Express backend runs as 2 replicas behind an internal ClusterIP Service on port 3001. MySQL 8.0 runs as a StatefulSet with a 1Gi PersistentVolumeClaim, reached through an internal headless Service. Configuration comes from a ConfigMap and credentials from a Secret. A NetworkPolicy allows traffic to the backend only from the frontend.

I tested the full user flow in the browser at the LoadBalancer IP. Registration returned 201, login returned 200, and the home page loaded the book list from the backend and database. The Nginx and backend logs and kubectl get all confirmed all Pods were running.

## Issues and Fixes

Describe the main issues encountered, their causes, and how you resolved them.

VM size not allowed: az aks create failed because the chosen VM size wasn't permitted for my subscription in the region. I picked a size that my subscription allowed.

ImagePullBackOff: the Deployments used placeholder images. I built the backend and frontend images, pushed them to Docker Hub under lowercase repository names, and updated the manifests.

Docker push failures: the push failed with broken pipe and TLS handshake timeout on a large layer. Re-running the push until the layer finished fixed it.

504 Gateway Timeout: Nginx proxied page requests to the frontend Service instead of the Next.js container in the same Pod. I changed the target to localhost:3000.

CORS error: the backend rejected the browser origin because ALLOWED_ORIGINS in the ConfigMap was http://localhost:3000. I patched it to the frontend IP and restarted the backend.

Next.js chunk error: the frontend runs the Next.js dev server, and with two replicas the page and its chunks could come from different Pods. I scaled the frontend to one replica.

API 404s: the frontend called paths without /api while the backend serves routes under /api. I updated the Nginx ConfigMap to rewrite /users, /books and /reviews to /api/... and to accept /api/api/...

## Tools and Sources Used

List the documentation and tools that helped you complete the assignment.

Azure CLI and Azure Kubernetes Service

kubectl, with Kubernetes ConfigMaps, Secrets, StatefulSets, Services and NetworkPolicies

Docker and Docker Hub

Nginx, Next.js, Node.js/Express and MySQL 8.0

Git and GitHub

Source application: https://github.com/pravinmishraaws/book-review-app

Perplexity AI, used as a troubleshooting assistant

## Optional Improvements

Describe any optional improvements implemented, or write “Not attempted.”

Not attempted.

## Cleanup or Reuse Plan

State which resources were removed or why the environment is being retained.

I deleted the Azure resource group containing the AKS cluster, which removed the nodes, LoadBalancer public IP, and persistent disk. The Docker Hub images and the GitHub repository with the manifests are kept as evidence. The frontend IP in the report no longer responds after cleanup.

Before you submit, run az group exists --name evangeline-book-review-rg. It should print false. If you used a different group name, use that instead.

---

# Submission Instructions

- Include your Kubernetes manifests or Helm chart in the linked repository.
- Submit Secret examples containing placeholders only.
- Include Screenshot 1, Screenshots 3–17, and Screenshot 20.
- Include Screenshot 2 only if using Helm.
- Screenshots 18–19 are optional.
- Keep screenshot numbering consistent with the guidelines.
- Use clear, readable screenshots showing relevant configuration, commands, and outputs.
- Make your full name visible in required screenshots.
- Complete the submission details and Final Summary.
- Include your published LinkedIn post URL.
- Capture required evidence before cleanup.
- Do not expose passwords, tokens, JWT secrets, actual Secret values, kubeconfig contents, cloud credentials, or confidential account information.

---

# Completion Checklist

- [ ] Selected and configured a supported Kubernetes platform
- [ ] Confirmed the context and Ready nodes (Screenshot 1)
- [ ] Created and selected the book-review namespace
- [ ] Inspected the application repository
- [ ] Prepared images accessible to the cluster
- [ ] Confirmed Helm if using charts (Screenshot 2, conditional)
- [ ] Created the architecture diagram (Screenshot 3)
- [ ] Created ConfigMaps and Secrets (Screenshots 4–5)
- [ ] Excluded actual Secret values from Git and screenshots
- [ ] Provisioned private managed MySQL or persistent Kubernetes MySQL (Screenshot 6)
- [ ] Initialized the required database and schema
- [ ] Verified database connectivity or schema (Screenshot 7)
- [ ] Deployed one or two backend replicas listening on port 3001
- [ ] Created the backend ClusterIP Service (Screenshot 8)
- [ ] Verified backend-to-database connectivity (Screenshot 9)
- [ ] Deployed one or two frontend replicas behind Nginx (Screenshot 10)
- [ ] Configured API proxying through the internal backend Service (Screenshot 11)
- [ ] Configured and documented frontend access (Screenshot 12)
- [ ] Enforced backend access restrictions (Screenshot 13)
- [ ] Confirmed that the backend and database are not publicly exposed
- [ ] Captured resource status for book-review (Screenshot 14)
- [ ] Tested application functionality and database writes (Screenshots 15 and 17)
- [ ] Verified saved data after application restart
- [ ] Captured frontend and backend logs (Screenshots 16–17)
- [ ] Included optional dashboard or improvement evidence if attempted (Screenshots 18–19)
- [ ] Published the LinkedIn post (Screenshot 20)
- [ ] Included the LinkedIn post URL
- [ ] Documented issues, fixes, and useful sources
- [ ] Recorded cleanup status or reuse plans
- [ ] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
