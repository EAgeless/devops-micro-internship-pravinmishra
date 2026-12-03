# Assignment 4 — Auto-Scaling & Auto-Healing: Let Kubernetes React for You

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Create Deployments, test Pod auto-healing, configure CPU requests and limits, verify Metrics Server, and create a Horizontal Pod Autoscaler.

Optionally generate CPU load to observe how the HPA responds.

---

# Task 0 — Check the Existing Cluster Resources

## Goal

Confirm that you are connected to your learning cluster and inspect existing Deployments and HPAs.

### Evidence

No screenshots required.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the auto-scaling lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/autoscaling`

![working inside `~/k8s-labs/autoscaling`](screenshots/Wk-12-Ass-4-scrn-1.jpeg)

---

### Notes

**1. What is the difference between auto-healing and auto-scaling?**

Auto-healing is Kubernetes automatically restoring an application when something fails. For example, if a Pod is deleted or a container crashes, Kubernetes restarts the container or creates a replacement Pod so that the Deployment maintains its desired number of replicas. Auto-scaling is Kubernetes automatically changing the number of Pods based on demand or resource usage. For example, when CPU usage increases, Kubernetes can add more Pods; when usage decreases, it can remove Pods. Auto-healing maintains reliability, while auto-scaling adjusts capacity.

---

**2. Which Kubernetes feature will you use for CPU-based auto-scaling?**

I will use a Horizontal Pod Autoscaler (HPA). An HPA automatically increases or decreases the number of replicas in a Deployment based on observed metrics such as average CPU utilization. For example, I can configure an HPA to keep average CPU utilization at 50%, with a minimum of 1 replica and a maximum of 10 replicas. When CPU usage rises above the target, the HPA adds Pods; when it falls, it removes Pods.

---

# Task 2 — Test Auto-Healing with a Deployment

## Goal

Create a Deployment with two replicas, delete one Pod, and observe Kubernetes create a replacement Pod.

### Evidence

#### Screenshot 2 — Completed `autohealing-deployment.yaml` manifest

![Completed `autohealing-deployment.yaml`](screenshots/Wk-12-Ass-4-scrn-2.jpeg)

---

#### Screenshot 3 — Output of `kubectl get pods` showing two running Pods before deletion

![Output of `kubectl get pods`](screenshots/Wk-12-Ass-4-scrn-3.jpeg)

---

#### Screenshot 4 — Output of the `kubectl delete pod` command

![Output of the `kubectl delete pod`](screenshots/Wk-12-Ass-4-scrn-4.jpeg)

---

#### Screenshot 5 — Output of `kubectl get pods` showing the replacement Pod and two running Pods

![howing the replacement Pod](screenshots/Wk-12-Ass-4-scrn-5.jpeg)

---

### Notes

**1. What happened after you deleted one Pod?**

After I deleted one Pod, Kubernetes detected that the number of running Pods was below the desired replica count. The ReplicaSet immediately created a replacement Pod with a new name and IP address. The Deployment eventually returned to the desired number of healthy, running Pods.

---

**2. What Kubernetes resource maintains the desired replica count for this Deployment?**

The ReplicaSet maintains the desired replica count for the Deployment. The Deployment manages the ReplicaSet, while the ReplicaSet creates or deletes Pods as needed to keep the specified number of replicas running.

---

**3. What proves that auto-healing worked?**

The new replacement Pod appearing after the original Pod was deleted proves that auto-healing worked. The Pod count returned to the desired number, the replacement Pod reached the Running and Ready state, and the Deployment maintained its configured replica count.

---

# Task 3 — Create a Deployment for HPA

## Goal

Create a Deployment with CPU resource requests and limits so that HPA can calculate CPU utilization.

### Evidence

#### Screenshot 6 — Completed `hpa-deployment.yaml` manifest showing CPU requests and limits

![Completed `hpa-deployment.yaml`](screenshots/Wk-12-Ass-4-scrn-6.jpeg)

---

#### Screenshot 7 — Output showing `nginx-deployment` and its running Pods

![showing `nginx-deployment`](screenshots/Wk-12-Ass-4-scrn-7.jpeg)

---

### Notes

**1. What does `cpu: "100m"` mean?**

cpu: "100m" means 100 milliCPU, which is 0.1 of one CPU core. In Kubernetes, m means milli, so 100m is one-tenth of a CPU core. This means the container is requesting 10% of one CPU core.

---

**2. What is the difference between a CPU request and a CPU limit?**

A CPU request is the amount of CPU Kubernetes reserves for a container when scheduling it onto a node. A CPU limit is the maximum amount of CPU the container is allowed to use. For example, a request of 100m reserves 0.1 CPU, while a limit of 200m allows the container to use up to 0.2 CPU when capacity is available

---

**3. Why does CPU-based HPA require CPU requests?**

CPU-based HPA requires CPU requests because it calculates CPU utilization as a percentage of the Pod’s requested CPU. Without a CPU request, Kubernetes cannot accurately calculate the utilization percentage needed to decide whether to scale the Deployment up or down.

---

# Task 4 — Enable and Verify Metrics Server

## Goal

Ensure the cluster can collect resource metrics for the HPA.

### Evidence

#### Screenshot 8 — Output showing Metrics Server running, or `kubectl top pods` displaying Pod metrics

![showing Metrics Server running](screenshots/Wk-12-Ass-4-scrn-8.jpeg)

---

### Notes

**1. Why does HPA need Metrics Server?**

HPA needs Metrics Server because it provides the CPU and memory usage metrics that the HPA uses to make scaling decisions. Metrics Server collects resource usage from the kubelets and exposes it through the Kubernetes Metrics API, allowing the HPA to compare current CPU utilization with its configured target.

---

**2. What issue can occur if Metrics Server is not working?**

If Metrics Server is not working, the HPA cannot retrieve CPU utilization metrics, so it cannot calculate whether to scale the Deployment up or down. The HPA may show an unknown metric condition, and CPU-based autoscaling will not work correctly.

---

**3. What does `kubectl top pods` help you check?**

kubectl top pods helps you check the recent CPU and memory usage of Pods in the cluster. It is useful for verifying whether Pods are consuming more or less CPU than expected and for checking the metrics that an HPA uses for scaling decisions.

---

# Task 5 — Create a Horizontal Pod Autoscaler

## Goal

Create an HPA that keeps at least two Pods running and can scale up to five Pods when average CPU utilization exceeds 50%.

### Evidence

#### Screenshot 9 — The imperative command output OR completed `hpa-nginx.yaml` manifest

![The imperative command output](screenshots/Wk-12-Ass-4-scrn-9.jpeg)

---

#### Screenshot 10 — Output of `kubectl get hpa` and the relevant `kubectl describe hpa` command

![Output of `kubectl get hpa`](screenshots/Wk-12-Ass-4-scrn-10.jpeg)

---

### Notes

**1. What does `minReplicas: 2` mean?**

minReplicas: 2 means the HPA will never scale the Deployment below 2 Pods. Even if CPU usage is very low, Kubernetes will keep at least 2 replicas running to maintain availability.

---

**2. What does `maxReplicas: 5` mean?**

maxReplicas: 5 means the HPA will never scale the Deployment above 5 Pods. Even if CPU usage remains high, Kubernetes will not create more than 5 replicas.

---

**3. What does `averageUtilization: 50` mean?**

averageUtilization: 50 means the HPA tries to keep the average CPU utilization across all matching Pods at 50% of their requested CPU. For example, if a Pod requests 100m CPU, 50% utilization means it should use about 50m CPU on average. If average usage rises above 50%, the HPA may add Pods; if it falls below 50%, it may remove Pods.

---

**4. Why should only one HPA manage a Deployment at a time?**

Only one HPA should manage a Deployment at a time because multiple HPAs can make conflicting scaling decisions. One HPA may try to increase replicas while another tries to decrease them, causing unstable or unpredictable behavior. A single HPA should be responsible for managing the replica count of a workload.

---

# Task 6 — Optional: Generate CPU Load and Observe Scaling

## Goal

Generate CPU load in one NGINX Pod and observe how HPA responds.

### Evidence

If you skip this task, write “Not completed — optional” and leave the remaining Task 6 placeholders blank.

Task status: Completed

#### Screenshot 11 — Terminal showing the CPU-load command running inside the selected Pod

![Terminal showing the CPU-load](screenshots/Wk-12-Ass-4-scrn-11.jpeg)

---

#### Screenshot 12 — Output of `kubectl get hpa` and `kubectl get pods` while HPA evaluates or changes the replica count

![Terminal showing the CPU-load](screenshots/Wk-12-Ass-4-scrn-11.jpeg)

---

### Notes

Complete these answers only if you perform the optional test.

**1. Did the HPA change the number of Pods? Explain what you observed.**

Yes. After I generated CPU load, the HPA increased the number of NGINX Pods from 2 to 4 because average CPU utilization rose above the configured target of 50%. After the load stopped and CPU usage decreased, the HPA scaled the Deployment back down toward its configured minimum. The HPA automatically changed the replica count without me manually running kubectl scale.


---

**2. If scaling did not happen, what are two possible reasons?**

Not applicable — scaling occurred.

---

**3. Why is automatic scale-down useful after traffic decreases?**

Automatic scale-down is useful because it removes Pods that are no longer needed, reducing CPU, memory, and cloud resource consumption. It also helps control costs while keeping enough Pods available to handle normal traffic.

---

# LinkedIn Requirement

### Evidence

#### Screenshot 13 — Published LinkedIn post showing your name, the required explanation, and the attached Kubernetes screenshot

![LinkedIn post](screenshots/Wk-12-Ass-Lnkdn.jpeg)

#### Linkedin Post Link

https://lnkd.in/p/dGKrbfqg

---

# Submission Instructions

- Include required Screenshots 1–10 and Screenshot 13.
- Include Screenshots 11–12 only if you complete Task 6.
- Full Name must be visible in required screenshots.
- Ensure screenshots are clear and readable.
- Include the completed `autohealing-deployment.yaml` and `hpa-deployment.yaml` files.
- Include `hpa-nginx.yaml` if you selected the declarative HPA method.
- Complete the Notes sections for Tasks 1–5 in your own words.
- Complete Task 6 notes only if you perform the optional test.
- Do not expose passwords, tokens, private keys, kubeconfig files, or account IDs.

---

# Completion Checklist

- [ ] Checked the active context and existing cluster resources
- [ ] Created the autoscaling working directory (Screenshot 1)
- [ ] Created `autohealing-deployment.yaml` (Screenshot 2)
- [ ] Confirmed two auto-healing Pods were running (Screenshot 3)
- [ ] Deleted one managed Pod (Screenshot 4)
- [ ] Confirmed that the Pod was automatically replaced (Screenshot 5)
- [ ] Created `hpa-deployment.yaml` with CPU requests and limits (Screenshot 6)
- [ ] Verified `nginx-deployment` and its running Pods (Screenshot 7)
- [ ] Verified Metrics Server and confirmed Pod metrics are available (Screenshot 8)
- [ ] Created one HPA using the selected method (Screenshot 9)
- [ ] Verified minimum replicas of 2, maximum replicas of 5, and a CPU target of 50% (Screenshot 10)
- [ ] Completed Notes for Tasks 1–5
- [ ] Completed Task 6 evidence and notes, or marked it “Not completed — optional”
- [ ] Stopped the CPU-load command and exited the container shell, if Task 6 was completed
- [ ] Published the LinkedIn post with the required explanation and attached screenshot (Screenshot 13)
- [ ] Included the required manifest files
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
