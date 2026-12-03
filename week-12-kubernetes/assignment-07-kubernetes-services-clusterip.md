# Assignment 7 — Kubernetes Services (ClusterIP)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will create and test a Kubernetes ClusterIP Service. You will connect it to a healthy NGINX Deployment, access it using DNS and its ClusterIP, break and restore its selector, and observe how readiness affects Service routing.

---

# Task 0 — Prepare the Lab Environment

## Goal

Confirm your learning-cluster context and remove previous lab resources where applicable before starting this assignment.

No screenshot or written notes are required for this pre-check.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the ClusterIP Service lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/services/clusterip`

![inside `~/k8s-labs/services/clusterip`](screenshots/Wk-12-Ass-7-scrn-1.jpeg)

---

### Notes

**1. Why is it not reliable to communicate with an application using a Pod IP address?**

Pod IPs are temporary because Pods can be replaced, rescheduled, or scaled.

**2. What Kubernetes resource provides a stable internal address for a group of Pods?**

A Kubernetes Service provides a stable internal address and DNS name for a group of Pods.

---

# Task 2 — Create a Healthy NGINX Deployment

## Goal

Create an NGINX Deployment with labels, readiness probes, and liveness probes that can act as the backend for a Service.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy.yaml` manifest

![Completed `00-nginx-deploy.yaml`](screenshots/Wk-12-Ass-7-scrn-2.jpeg)

---

#### Screenshot 3 — Output showing successful rollout and two ready NGINX Pods

![Output showing successful rollout](screenshots/Wk-12-Ass-7-scrn-3.jpeg)

---

### Notes

**1. Which label will the Service use to find these Pods?**

The Service will use the app: nginx label.

**2. Why is readiness important before connecting Pods to a Service?**

Readiness ensures only Pods able to serve traffic become Service backends.

**3. What port does the NGINX container listen on?**

NGINX listens on port 80.

---

# Task 3 — Create a ClusterIP Service

## Goal

Create a stable internal Service that routes traffic to the NGINX Pods.

### Evidence

#### Screenshot 4 — Completed `01-nginx-svc-clusterip.yaml` manifest

![Completed `01-nginx-svc-clusterip.yaml` manifest](screenshots/Wk-12-Ass-7-scrn-4.jpeg)

---

#### Screenshot 5 — Output showing the ClusterIP Service, endpoints, or EndpointSlices

![Output showing the ClusterIP Service](screenshots/Wk-12-Ass-7-scrn-5.jpeg)

![Output showing the ClusterIP Service](screenshots/Wk-12-Ass-7-scrn-5B.jpeg)

---

### Notes

**1. What is the purpose of a ClusterIP Service?**

A ClusterIP Service provides a stable internal virtual IP and DNS name for Pods.

**2. What is the difference between `port` and `targetPort`?**

port: 80 is the port clients use to reach the Service; targetPort: 80 is the port on the NGINX container.

**3. Why must the Service selector match the Pod labels?**

The selector must match the Pod labels, or the Service cannot find its backends.

**4. What information do EndpointSlices contain?**

EndpointSlices contain backend Pod IPs, ports, and readiness conditions.

---

# Task 4 — Access the Service from Inside the Cluster

## Goal

Create a client Pod and access the NGINX Service using DNS and its ClusterIP.

### Evidence

#### Screenshot 6 — Output showing the `tester` Pod running

![Output showing the `tester` Pod running](screenshots/Wk-12-Ass-7-scrn-6.jpeg)

---

#### Screenshot 7 — Successful Service request using DNS name and ClusterIP

![Successful Service request](screenshots/Wk-12-Ass-7-scrn-7.jpeg)

---

#### Screenshot 8 — Successful DNS lookup for the Service

![Successful DNS lookup for the Service](screenshots/Wk-12-Ass-7-scrn-8.jpeg)

---

### Notes

**1. Why should an application use `nginx-svc` instead of a Pod IP address?**

Applications should use nginx-svc, not Pod IPs, because Pod IPs change.

**2. What does the DNS name `nginx-svc.default.svc.cluster.local` represent?**

nginx-svc.default.svc.cluster.local means Service nginx-svc in namespace default, within the cluster domain cluster.local.

**3. Why can the client access the Service even if the backend Pod IPs change?**

The client can keep using the Service because its ClusterIP and DNS name remain stable even when backend Pod IPs change.

---

# Task 5 — Break and Restore the Label-Selector Contract

## Goal

Break the Service selector, observe that usable endpoints disappear, and then restore the correct selector.

### Evidence

#### Screenshot 9 — `02-nginx-svc-selector-broken.yaml` showing the incorrect selector

![`02-nginx-svc-selector-broken.yaml`](screenshots/Wk-12-Ass-7-scrn-9.jpeg)

---

#### Screenshot 10 — Empty endpoints or EndpointSlice output after applying the broken selector

![Empty endpoints or EndpointSlice output](screenshots/Wk-12-Ass-7-scrn-10A.jpeg)

![Empty endpoints or EndpointSlice output](screenshots/Wk-12-Ass-7-scrn-10B.jpeg)

---

#### Screenshot 11 — Failed request output from the `tester` Pod

![Failed request output](screenshots/Wk-12-Ass-7-scrn-11.jpeg)

---

#### Screenshot 12 — Restored endpoints and successful Service request

![Restored endpoints](screenshots/Wk-12-Ass-7-scrn-12A.jpeg)

![Restored endpoints](screenshots/Wk-12-Ass-7-scrn-12B.jpeg)

---

### Notes

**1. Why did the Service endpoints become empty?**

Endpoints became empty because app: does-not-match matched no Pods.

**2. What caused the request from the client Pod to fail?**

The request failed because the Service had no ready backend to send traffic to.

**3. How did you restore connectivity to the NGINX Pods?**

I restored connectivity by changing the selector back to app: nginx.

---

# Task 6 — Observe How Readiness Affects Service Routing

## Goal

Observe how a new Pod that fails readiness is excluded from ready Service backends while the existing healthy Pod continues serving traffic.

### Evidence

#### Screenshot 13 — Output showing the Deployment scaled to one ready Pod

![Deployment scaled to one ready Pod](screenshots/Wk-12-Ass-7-scrn-13.jpeg)

---

#### Screenshot 14 — Completed `03-readiness-broken.yaml` patch file

![Completed `03-readiness-broken.yaml`](screenshots/Wk-12-Ass-7-scrn-14A.jpeg)

![Completed `03-readiness-broken.yaml`](screenshots/Wk-12-Ass-7-scrn-14B.jpeg)

---

#### Screenshot 15 — Output showing the expected incomplete rollout or NotReady Pod

![incomplete rollout or NotReady Pod](screenshots/Wk-12-Ass-7-scrn-15.jpeg)

---

#### Screenshot 16 — EndpointSlice output showing the healthy Pod with `ready: true` and the new NotReady Pod with `ready: false`

![EndpointSlice output](screenshots/Wk-12-Ass-7-scrn-16.jpeg)

---

#### Screenshot 17 — Service EndpointSlice output showing ready backends after restoring the Deployment

![Service EndpointSlice output](screenshots/Wk-12-Ass-7-scrn-17.jpeg)

---

### Notes

**1. Why was the new NotReady Pod excluded from ready Service backends?**

The new Pod was excluded because its readiness probe failed.

**2. What is the relationship between readiness probes and Service routing?**

Readiness probes determine whether a Pod is added to Service routing.

**3. Why does this behavior protect users from unhealthy application instances?**

This protects users because unhealthy Pods do not receive traffic.

---

# Task 7 — Share Your ClusterIP Service Learning on LinkedIn

## Goal

Share what you learned about ClusterIP Services, Kubernetes DNS, selectors, and readiness-aware Service routing.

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
- Include the completed NGINX Deployment and ClusterIP Service manifests in your repository.
- Answer all Notes questions for Tasks 1–6 in your own words.
- Include evidence of the intentional failures and successful recovery.
- Do not expose tokens, passwords, kubeconfig files, account IDs, or other sensitive information.

---

# Completion Checklist

- [ ] Learning-cluster context confirmed and previous lab resources removed where applicable
- [ ] ClusterIP lab directory created (Screenshot 1)
- [ ] Healthy NGINX Deployment manifest completed (Screenshot 2)
- [ ] Successful rollout and two ready NGINX Pods verified (Screenshot 3)
- [ ] ClusterIP Service manifest completed (Screenshot 4)
- [ ] Service and backend endpoints or EndpointSlices verified (Screenshot 5)
- [ ] Client Pod created and running (Screenshot 6)
- [ ] Service accessed using DNS name and ClusterIP (Screenshot 7)
- [ ] Service DNS resolution verified (Screenshot 8)
- [ ] Broken selector manifest created (Screenshot 9)
- [ ] Empty endpoints observed (Screenshot 10)
- [ ] Failed Service request captured (Screenshot 11)
- [ ] Original selector restored and connectivity verified (Screenshot 12)
- [ ] Deployment scaled to one ready Pod (Screenshot 13)
- [ ] Broken readiness patch created (Screenshot 14)
- [ ] Incomplete rollout or NotReady Pod observed (Screenshot 15)
- [ ] Readiness effect on Service backends verified (Screenshot 16)
- [ ] Deployment restored and ready Service backends verified (Screenshot 17)
- [ ] LinkedIn post published (Screenshot 18)
- [ ] Notes for Tasks 1–6 completed
- [ ] Required manifests included
- [ ] All required screenshots are clear and readable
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
