# Assignment 5 — Kubernetes Health Probes (Readiness)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will configure and test a Kubernetes readiness probe. You will create a baseline NGINX Deployment, add an HTTP readiness probe, intentionally break it, observe a stalled rollout, and restore the working configuration.

You will also demonstrate how readiness probes protect rolling updates.

---

# Task 0 — Prepare the Lab Environment

## Goal

Confirm that you are connected to your learning cluster and remove the previous assignment’s HPA and NGINX Deployment before starting this lab.

No screenshot or written notes are required for this pre-check.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the readiness-probe lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/health-probes-readiness`

![working inside `~/k8s-labs/health-probes-readiness`](screenshots/Wk-12-Ass-5-scrn-1.jpeg)

---

### Notes

**1. What is the purpose of a readiness probe?**

A readiness probe tells Kubernetes whether a Pod can safely receive traffic.

**2. Why is a Pod being Running not always enough to confirm it can serve traffic?**

Running only means the container process is running; the application may still be starting, loading configuration, or waiting for a dependency.

---

# Task 2 — Create a Baseline Deployment Without Probes

## Goal

Create a baseline NGINX Deployment with two replicas and no readiness probe.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy-baseline.yaml` manifest

![Completed `00-nginx-deploy-baseline.yaml`](screenshots/Wk-12-Ass-5-scrn-2.jpeg)

---

#### Screenshot 3 — Output showing a successful rollout and two running NGINX Pods

![successful rollout and two running NGINX Pods](screenshots/Wk-12-Ass-5-scrn-3.jpeg)

---

#### Screenshot 4 — Relevant output from `kubectl describe deployment nginx-deployment`

![output from `kubectl describe deployment nginx-deployment`](screenshots/Wk-12-Ass-5-scrn-4.jpeg)

---

### Notes

**1. How many replicas does this Deployment maintain?**

This Deployment maintains 2 replicas.

**2. What does `maxUnavailable: 0` mean during a rolling update?**

maxUnavailable: 0 means Kubernetes will not remove an old healthy Pod until a new Pod is Ready.

**3. Is a readiness probe configured in this baseline Deployment?**

No readiness probe is configured in the baseline manifest.

---

# Task 3 — Add a Readiness Probe

## Goal

Add an HTTP readiness probe so Kubernetes checks whether each NGINX container is ready to accept requests.

### Evidence

#### Screenshot 5 — Completed `01-nginx-deploy-readiness.yaml` manifest showing the readiness probe

![Completed `01-nginx-deploy-readiness.yaml`](screenshots/Wk-12-Ass-5-scrn-5.jpeg)

---

#### Screenshot 6 — Output of the successful rollout and ready Pods

![Output of the successful rollout and ready Pods](screenshots/Wk-12-Ass-5-scrn-6.jpeg)

---

#### Screenshot 7 — Pod description showing readiness conditions and readiness probe details

![Pod description showing readiness](screenshots/Wk-12-Ass-5-scrn-7.jpeg)

---

### Notes

**1. What path and port does the readiness probe check?**

The probe checks GET / on port 80.

**2. What does `initialDelaySeconds: 2` do?**

initialDelaySeconds: 2 waits 2 seconds before the first probe.

**3. What does `periodSeconds: 5` do?**

periodSeconds: 5 checks every 5 seconds.

**4. What must happen before Kubernetes considers this Pod ready?**

Kubernetes considers the Pod Ready only after the HTTP request to / succeeds.

---

# Task 4 — Break and Restore Readiness

## Goal

Intentionally fail the readiness probe, observe the NotReady behavior, and then restore the working probe configuration.

### Evidence

#### Screenshot 8 — `02-nginx-readiness-broken.yaml` showing `/does-not-exist`

![`02-nginx-readiness-broken.yaml`](screenshots/Wk-12-Ass-5-scrn-8.jpeg)

---

#### Screenshot 9 — Output showing the rollout timeout or incomplete rollout

![showing the rollout timeout](screenshots/Wk-12-Ass-5-scrn-9.jpeg)

---

#### Screenshot 10 — Pod details showing `Ready: False` or readiness-probe failure events

![od details showing `Ready: False`](screenshots/Wk-12-Ass-5-scrn-10.jpeg)

---

#### Screenshot 11 — Output showing successful rollout and ready Pods after the fix

![successful rollout and ready Pods](screenshots/Wk-12-Ass-5-scrn-11.jpeg)

---

### Notes

**1. Why did the readiness probe fail?**

The probe failed because /does-not-exist returns an HTTP error.

**2. What happened to the Pod readiness status?**

The new Pod’s readiness status became False.

**3. Why did the rollout fail to complete?**

The rollout could not complete because Kubernetes will not remove healthy old Pods while the replacement is NotReady.

**4. How did you restore the Deployment successfully?**

You restored it by changing the probe path back to /.

---

# Task 5 — See How Readiness Protects Rolling Updates

## Goal

Observe how readiness prevents a bad new Pod from replacing healthy Pods during a rolling update.

### Evidence

#### Screenshot 12 — Successful update command and rollout status

![Successful update command and rollout status](screenshots/Wk-12-Ass-5-scrn-12.jpeg)

---

#### Screenshot 13 — ReplicaSets and Pods after the successful rolling update

![ReplicaSets and Pods after the successful rolling update](screenshots/Wk-12-Ass-5-scrn-13.jpeg)

---

#### Screenshot 14 — Completed `04-readiness-broken-patch.yaml`

![Completed `04-readiness-broken-patch.yaml`](screenshots/Wk-12-Ass-5-scrn-14.jpeg)

---

#### Screenshot 15 — Output showing the expected stalled rollout or timeout

![Output showing the expected stalled rollout](screenshots/Wk-12-Ass-5-scrn-15.jpeg)

---

#### Screenshot 16 — Deployment or Pod output showing the effect of the broken readiness probe

![Deployment or Pod output](screenshots/Wk-12-Ass-5-scrn-16.jpeg)

---

#### Screenshot 17 — Successful rollout status after restoring the fixed configuration

![Successful rollout status](screenshots/Wk-12-Ass-5-scrn-17.jpeg)

---

### Notes

**1. What happened during the successful rolling update?**

During the successful update, Kubernetes created a new ReplicaSet and gradually replaced old Pods only after new Pods became Ready.

**2. Why did Kubernetes create a new ReplicaSet?**

Kubernetes created a new ReplicaSet because the Pod template changed — the image changed.

**3. Why were the new Pods unable to replace the existing healthy Pods after readiness was broken?**

The broken readiness probe kept new Pods NotReady, so they could not replace healthy old Pods.

**4. How does `maxUnavailable: 0` protect availability during this rollout?**

maxUnavailable: 0 protected availability by preventing Kubernetes from removing old healthy Pods before a replacement became Ready.

---

# Task 6 — Share Your Readiness-Probe Learning on LinkedIn

## Goal

Share what you learned about Kubernetes readiness probes and how they protect rolling updates.

### Evidence

#### Screenshot 18 — Published LinkedIn post

![LinkedIn post](screenshots/Wk-12-Ass-Lnkdn.jpeg)

#### Linkedin post link

https://lnkd.in/p/dGKrbfqg

---

# Submission Instructions

- Add all required screenshots numbered 1–18.
- Ensure your full name is visible in required screenshots.
- Use clear, readable screenshots showing the relevant manifest or output.
- Include the completed baseline and readiness-probe manifests in your repository.
- Answer all Notes questions for Tasks 1–5 in your own words.
- Include evidence of the intentional readiness failure and successful recovery.
- Do not expose tokens, passwords, kubeconfig files, account IDs, or other sensitive information.

---

# Completion Checklist

- [ ] Learning cluster confirmed and previous assignment resources removed where applicable
- [ ] Readiness-probe lab directory created (Screenshot 1)
- [ ] Baseline Deployment created successfully (Screenshot 2)
- [ ] Two baseline Pods running and successful rollout verified (Screenshot 3)
- [ ] Baseline Deployment details reviewed (Screenshot 4)
- [ ] Readiness probe added successfully (Screenshot 5)
- [ ] Successful readiness rollout verified (Screenshot 6)
- [ ] Pod readiness conditions and probe details inspected (Screenshot 7)
- [ ] Broken readiness configuration created (Screenshot 8)
- [ ] Stalled rollout or timeout observed (Screenshot 9)
- [ ] NotReady status or readiness-probe failure events captured (Screenshot 10)
- [ ] Working readiness configuration restored (Screenshot 11)
- [ ] Successful image update completed (Screenshot 12)
- [ ] ReplicaSets and Pods inspected after the update (Screenshot 13)
- [ ] Broken-readiness patch created (Screenshot 14)
- [ ] Stalled rollout observed after the patch (Screenshot 15)
- [ ] Effect of broken readiness captured (Screenshot 16)
- [ ] Final recovery completed (Screenshot 17)
- [ ] LinkedIn post published (Screenshot 18)
- [ ] Notes for Tasks 1–5 completed
- [ ] Required manifests included
- [ ] All screenshots are clear and readable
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
