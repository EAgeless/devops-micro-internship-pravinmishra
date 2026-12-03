# Assignment 8 — Kubernetes Services (NodePort)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Create a healthy NGINX Deployment, expose it through a NodePort Service, test access using a node IP and NodePort, and observe how the Service behaves when a backend Pod is replaced.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the NodePort Service lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/services/nodeport`

![working inside `~/k8s-labs/services/nodeport`](screenshots/Wk-12-Ass-8-scrn-1.jpeg)

### Notes

**1. What is the difference between ClusterIP and NodePort?**

ClusterIP provides stable internal access; NodePort exposes the Service through a port on every node.

**2. What does a NodePort Service allow users to do?**

NodePort allows users or systems outside the cluster to access an application through <node-ip>:<node-port>.

---

# Task 2 — Create a Healthy NGINX Deployment

## Goal

Create a healthy NGINX Deployment that can act as the backend for the NodePort Service.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy.yaml` manifest

![Completed `00-nginx-deploy.yaml`](screenshots/Wk-12-Ass-8-scrn-2.jpeg)

---

#### Screenshot 3 — Output showing successful rollout and two ready NGINX Pods

![Output showing successful rollout](screenshots/Wk-12-Ass-8-scrn-3.jpeg)

### Notes

**1. Which label will the NodePort Service use to find the NGINX Pods?**

The Service will use the app: nginx label.

**2. Why must the Pods be ready before they can receive Service traffic?**

Pods must be Ready so the Service does not route traffic to unhealthy backends.

**3. What port does the NGINX container listen on?**

NGINX listens on port 80.

---

# Task 3 — Create the NodePort Service

## Goal

Create a NodePort Service that exposes the NGINX application through a port on every cluster node.

### Evidence

#### Screenshot 4 — Completed `01-nginx-svc-nodeport.yaml` manifest

![Completed `01-nginx-svc-nodeport.yaml`](screenshots/Wk-12-Ass-8-scrn-4.jpeg)

---

#### Screenshot 5 — Output showing the NodePort Service and its endpoints or EndpointSlices

![Output showing the NodePort Service](screenshots/Wk-12-Ass-8-scrn-5A.jpeg)

![Output showing the NodePort Service](screenshots/Wk-12-Ass-8-scrn-5B.jpeg)

### Notes

**1. What is the purpose of `type: NodePort`?**

type: NodePort exposes the Service through a port on every Kubernetes node.

**2. What is the difference between `port`, `targetPort`, and `nodePort`?**

port: 80 is the Service port; targetPort: 80 is the NGINX container port; nodePort is the port opened on each node.

**3. What NodePort was assigned or selected in your environment?**

Record the assigned NodePort, for example 30000–32767.

**4. Why do Service endpoints need ready Pods?**

Endpoints must be Ready so traffic is only sent to healthy Pods.

---

# Task 4 — Find a Node IP and Test the NodePort

## Goal

Find a reachable node IP and access the NodePort Service.

### Evidence

#### Screenshot 6 — Output of `kubectl get nodes -o wide`

![Output of `kubectl get nodes -o wide`](screenshots/Wk-12-Ass-8-scrn-6.jpeg)

---

#### Screenshot 7 — Output showing the `tester` Pod running

![Output showing the `tester` Pod running](screenshots/Wk-12-Ass-8-scrn-7.jpeg)

---

#### Screenshot 8 — Successful NodePort response from the laptop or the `tester` Pod

If neither route is supported by your environment, include the failed request output and ready endpoint evidence, and explain the limitation in your Notes.

![Successful NodePort response](screenshots/Wk-12-Ass-8-scrn-8.jpeg)

### Notes

**1. Which node IP and NodePort did you test?**

Record the node IP and NodePort you tested.

**2. Was your laptop able to reach the NodePort directly? Explain your result.**

Explain whether laptop access worked; Minikube may provide a tunnel URL rather than direct node access.

**3. Why can external NodePort access behave differently in Minikube, kind, Docker Desktop, and cloud clusters?**

External access differs between Minikube, kind, Docker Desktop, and cloud clusters because of networking, NAT, firewalls, and node reachability.

---

# Task 5 — Optional: Test the Label-Selector Contract

## Goal

Break the Service selector, observe that usable endpoints disappear, and restore the correct selector.

Complete the Evidence and Notes below only if you attempted this optional task.

### Evidence

#### Screenshot 9 — `02-nginx-svc-selector-broken.yaml` showing the incorrect selector

![`02-nginx-svc-selector-broken.yaml`](screenshots/Wk-12-Ass-8-scrn-9.jpeg)

---

#### Screenshot 10 — Empty endpoints or EndpointSlice output after applying the broken selector

![Empty endpoints or EndpointSlice](screenshots/Wk-12-Ass-8-scrn-10A.jpeg)

![Empty endpoints or EndpointSlice](screenshots/Wk-12-Ass-8-scrn-10B.jpeg)

---

#### Screenshot 11 — Restored endpoints or EndpointSlices after applying the original Service manifest

![Restored endpoints or EndpointSlices](screenshots/Wk-12-Ass-8-scrn-11.jpeg)

### Notes

**1. Why did the Service endpoints become empty?**

Endpoints became empty because the selector matched no Pods.

**2. Why is NodePort only useful when matching ready Pods exist?**

NodePort is only useful when matching ready Pods exist.

**3. How did you restore the backend connectivity?**

You restored connectivity by changing the selector back to app: nginx.

---

# Task 6 — Observe Resilience During Pod Churn

## Goal

Delete one NGINX Pod and observe its replacement while the Service continues routing traffic to available Pods.

### Evidence

#### Screenshot 12 — Output of the Pod deletion command

![Output of the Pod deletion command](screenshots/Wk-12-Ass-8-scrn-12.jpeg)

---

#### Screenshot 13 — Output showing the replacement Pod and two running, ready Pods

![Output showing the replacement Pod](screenshots/Wk-12-Ass-8-scrn-13.jpeg)

### Notes

**1. What happened after you deleted one Pod?**

Kubernetes deleted the selected Pod and the Deployment’s ReplicaSet created a replacement.

**2. Which Kubernetes resource created the replacement Pod?**

The ReplicaSet created the replacement Pod.

**3. Why can the NodePort Service continue working during Pod churn?**

The NodePort Service can continue working because it routes traffic to remaining ready Pods while the replacement starts.

---

# Task 7 — Share Your NodePort Learning on LinkedIn

## Goal

Share what you learned about NodePort Services, backend Pods, and network access in your Kubernetes environment.

### Evidence

#### Screenshot 14 — Published LinkedIn post about your NodePort Service lab

![LinkedIn post](screenshots/Wk-12-Ass-Lnkdn.jpeg)

#### Linkedin post link

https://lnkd.in/p/dGKrbfqg

---

# Submission Instructions

- Include the completed YAML manifests created during the lab.
- Add all required screenshots: Screenshots 1–8 and 12–14.
- Include Screenshots 9–11 only if you attempted optional Task 5.
- Complete the Notes for Tasks 1–4 and Task 6.
- Complete Task 5 Notes only if you attempted that task.
- Use clear, readable screenshots showing the relevant commands and outputs.
- Ensure your full name is visible in the required screenshots.
- If NodePort access is restricted by your environment, include the failed request output, ready endpoint evidence, and an explanation.
- Do not expose passwords, access tokens, private keys, kubeconfig contents, or account IDs.

---

# Completion Checklist

- [ ] Created and entered `~/k8s-labs/services/nodeport` (Screenshot 1)
- [ ] Created and applied the NGINX Deployment manifest (Screenshot 2)
- [ ] Confirmed successful rollout and two ready NGINX Pods (Screenshot 3)
- [ ] Created the NodePort Service manifest (Screenshot 4)
- [ ] Verified the Service and its endpoints or EndpointSlices (Screenshot 5)
- [ ] Recorded the assigned or selected NodePort
- [ ] Identified a node IP (Screenshot 6)
- [ ] Confirmed that the `tester` Pod is running (Screenshot 7)
- [ ] Tested NodePort access, or documented the environment limitation with evidence (Screenshot 8)
- [ ] Optional: Tested and restored the Service selector (Screenshots 9–11)
- [ ] Deleted one NGINX Pod (Screenshot 12)
- [ ] Confirmed the replacement Pod and two running, ready Pods (Screenshot 13)
- [ ] Completed all required Notes
- [ ] Published the LinkedIn post (Screenshot 14)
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
