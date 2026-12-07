# Assignment 09 — Kubernetes Services: LoadBalancer on AKS

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Deploy a healthy NGINX application to Azure Kubernetes Service (AKS), expose it publicly using a LoadBalancer Service, observe readiness behavior, and scale the application behind the same public endpoint.

---

# Task 1 — Create or Connect to an AKS Cluster

## Goal

Create a small AKS cluster for this lab, or connect to an existing approved AKS lab cluster.

### Evidence

#### Screenshot 1 — Output of `kubectl get nodes` showing ready AKS node(s)

![Output of `kubectl get nodes`](screenshots/Wk-12-Ass-9-scrn-1.png)

### Notes

**1. Why does this lab use a cloud-capable Kubernetes environment such as AKS for the LoadBalancer Service?**

This lab uses a cloud-capable Kubernetes environment such as AKS because a LoadBalancer Service needs a cloud provider to create and manage an external load balancer and public IP address. In AKS, Azure automatically provisions the required Azure networking resources, assigns an external IP, and routes Internet traffic to the NGINX Pods.

A local Kubernetes cluster cannot reliably provide a real, publicly reachable external IP and managed cloud load balancer in the same way. AKS integrates Kubernetes with Azure networking, so the Service can be accessed from outside the cluster through a public endpoint.

**2. What Azure resources can Kubernetes provision when a LoadBalancer Service is created?**

When you create a Kubernetes Service of type LoadBalancer, AKS can provision:

  A Standard SKU Azure Load Balancer

  A public IP address for inbound Internet access

  Load-balancer backend pool configuration that connects the Service to the NGINX Pods

  Network security group rules needed to allow service traffic

  Outbound Internet access through the load balancer and its public IP

In your lab, AKS assigned the public IP 48.216.159.23 to the nginx-service, which allowed curl http://48.216.159.23 to reach NGINX.

**3. Why is it important to delete unused AKS resources after the lab?**

It is important to delete unused AKS resources because they continue to incur Azure charges even when no one is using the application. An AKS cluster uses VMs, managed disks, load balancers, and public IP addresses, all of which can generate costs while running.

Deleting the Resource Group after the lab removes the AKS cluster, node VM, public IP, load balancer, and related resources, preventing unnecessary spending. It also improves resource hygiene and avoids leaving orphaned cloud resources behind.

---

# Task 2 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the LoadBalancer Service manifests.

### Evidence

#### Screenshot 2 — Terminal showing the output of `pwd` confirming that you are working inside `~/k8s-labs/services/loadbalancer`

![showing the output of `pwd`](screenshots/Wk-12-Ass-9-scrn-2.png)

### Notes

**1. Why is it useful to keep Kubernetes manifests organized in dedicated directories?**

It is useful to keep Kubernetes manifests organized in dedicated directories because it makes the project easier to understand, maintain, and apply. Related YAML files for one application or lab can be stored together, so you can find, edit, version, and deploy them consistently.

It also allows you to apply an entire directory with one command, such as:

kubectl apply -f .

This reduces mistakes and makes it easier to manage multiple resources like Deployments and Services.



**2. What are the names of the main Deployment and LoadBalancer Service YAML files you will create in this assignment?**

The main Deployment and LoadBalancer Service YAML files you create in this assignment are:

nginx-deployment.yaml
nginx-service.yaml

nginx-deployment.yaml defines the NGINX Deployment and its Pods. nginx-service.yaml defines the LoadBalancer Service that exposes NGINX through a public IP.

---

# Task 3 — Deploy a Healthy NGINX Application

## Goal

Create a healthy NGINX Deployment with readiness and liveness probes.

### Evidence

#### Screenshot 3 — Completed `00-nginx-deploy.yaml` manifest

![Completed `00-nginx-deploy.yaml` manifest](screenshots/WK-12-Ass-9-scrn-3.png)

---

#### Screenshot 4 — Output showing successful rollout and two ready NGINX Pods

![Output showing successful rollout](screenshots/Wk-12-Ass-9-scrn-4.png)

### Notes

**1. Why must Pods be ready before they should receive public traffic?**

Pods must be ready before receiving public traffic because they may still be starting, loading configuration, or unable to serve requests correctly. Sending traffic to an unready Pod can cause failed requests, slow responses, or a poor user experience. Kubernetes uses readiness to ensure only healthy Pods receive Service traffic.

**2. What is the role of the readiness probe in this Deployment?**

The readiness probe checks whether each NGINX Pod is ready to receive traffic. In the working configuration, it sends an HTTP GET request to / on port 80; if NGINX responds successfully, the Pod is marked Ready and added to the Service endpoints.

In the broken configuration, the probe checked /broken, which NGINX could not serve successfully. Therefore, the new Pod remained NotReady and was not added to the LoadBalancer endpoints.

**3. What is the role of the liveness probe in this Deployment?**

The liveness probe checks whether a container is still healthy and should continue running. If a container repeatedly fails its liveness probe, Kubernetes restarts it.

In this Deployment, the readiness probe was the main probe used to control traffic flow. A liveness probe would be useful if NGINX became permanently unresponsive and needed to be restarted automatically.

---

# Task 4 — Create and Test the LoadBalancer Service

## Goal

Create a public LoadBalancer Service and verify that the NGINX application is reachable from the internet.

### Evidence

#### Screenshot 5 — Completed `01-nginx-svc-loadbalancer.yaml` manifest

![Completed `01-nginx-svc-loadbalancer.yaml` manifest](screenshots/Wk-12-Ass-9-scrn-5.png)

---

#### Screenshot 6 — Output showing the Service with an assigned EXTERNAL-IP

![showing the Service with an assigned EXTERNAL-IP](screenshots/Wk-12-Ass-9-scrn-6.png)

---

#### Screenshot 7 — Successful curl output from the public IP

![Successful curl output from the public IP](screenshots/Wk-12-Ass-9-scrn-7.png)

### Notes

**1. What does `type: LoadBalancer` instruct AKS to do?**

'type: LoadBalancer' instructs AKS to create an Azure Load Balancer, configure an external IP address, and connect the Service’s selected Pods to the load-balancer backend pool. This exposes the NGINX application outside the AKS cluster.

**2. What public IP was assigned to your Service?**

The public IP assigned to your Service was:

48.216.159.23

**3. How does the public request eventually reach the NGINX Pods?**

A user sends a request to http://48.216.159.23. The Azure Load Balancer receives the request on port 80, forwards it to a healthy NGINX Pod in the Service’s backend pool, and the Pod returns the NGINX welcome page.

**4. Why should you wait for EXTERNAL-IP before testing the Service?**

You should wait for EXTERNAL-IP because <pending> means Azure has not finished creating or assigning the public IP yet. Testing before the IP is assigned may fail because there is no public endpoint to reach.

---

# Task 5 — Observe How Readiness Protects Public Traffic

## Goal

Intentionally break readiness and observe how Kubernetes excludes unready Pods from ready Service backends while existing healthy Pods continue serving public traffic.

### Evidence

#### Screenshot 8 — Completed `02-readiness-broken.yaml` patch file

![`02-readiness-broken.yaml` patch file](screenshots/Wk-12-Ass-9-scrn-8.png)

---

#### Screenshot 9 — Output showing the expected incomplete rollout or readiness failure

![showing the expected incomplete rollout](screenshots/Wk-12-Ass-9-scrn-9.png)

---

#### Screenshot 10 — EndpointSlice output showing ready healthy backends and the effect of the readiness failure

![EndpointSlice output showing](screenshots/Wk-12-Ass-9-scrn-10.png)

---

#### Screenshot 11 — Successful public curl response after recovery

![Successful public curl response after recovery](screenshots/Wk-12-Ass-9-scrn-11.png)

### Notes

**1. Why did the rollout not complete?**

The rollout did not complete because the new Pod used a readiness probe pointing to /broken, which NGINX could not serve successfully. The Pod stayed NotReady, so Kubernetes could not consider the rollout complete.

**2. Why can the public endpoint still work while new Pods fail readiness?**

The public endpoint still worked because the old Ready Pods remained in the Service endpoints and continued serving traffic. Kubernetes did not send traffic to the new NotReady Pod.

**3. What would happen if Kubernetes routed traffic to Pods before they were ready?**

If Kubernetes routed traffic to unready Pods, users could receive errors, timeouts, or incomplete responses. The application would appear unstable because some requests would reach Pods that cannot serve them properly.

**4. How did you restore the Deployment successfully?**

You restored the Deployment by applying 03-readiness-fixed.yaml, which changed the readiness probe path from /broken back to /. Kubernetes then replaced the unhealthy Pod with a healthy one, and the rollout completed successfully.

---

# Task 6 — Scale the Deployment Behind the Load Balancer

## Goal

Scale the NGINX Deployment and confirm that more ready Pods become available behind the same public endpoint.

### Evidence

#### Screenshot 12 — Two ready NGINX Pods verified initially; four ready Pods verified after scaling

![Two ready NGINX Pods verified initially](screenshots/Wk-12-Ass-9-scrn-12.png)

---

#### Screenshot 13 — Successful public curl response after scaling

![Successful public curl response](screenshots/Wk-12-Ass-9-scrn-13.png)

### Notes

**1. What changed after scaling the Deployment from two to four replicas?**

The number of NGINX Pods increased from 2 to 4. All four Pods became Running and 1/1 Ready, giving the Service more capacity to handle requests.

**2. Did the public IP change after scaling? Explain why or why not.**

No, the public IP did not change. Scaling the Deployment only adds or removes Pods behind the same Service; it does not recreate the LoadBalancer or change its assigned public IP.

**3. Why does scaling behind a LoadBalancer Service not require users to change the URL or IP they use?**

Users do not need to change the URL or IP because the LoadBalancer Service provides a stable public endpoint. Kubernetes and Azure automatically route traffic from that endpoint to the current healthy Pods, whether there are 2 or 4 replicas.

---

# Task 7 — Share Your LoadBalancer Lab on LinkedIn

## Goal

Share what you learned about exposing an NGINX application publicly through a LoadBalancer Service on AKS.

### Evidence

#### Screenshot 14 — Published LinkedIn post about your LoadBalancer lab on AKS

![LinkedIn post](screenshots/Wk-12-Ass-Lnkdn.jpeg)

#### LinkedIn post link

https://lnkd.in/p/dGKrbfqg

---

# Submission Instructions

- Include the completed YAML files:
  - `00-nginx-deploy.yaml`
  - `01-nginx-svc-loadbalancer.yaml`
  - `02-readiness-broken.yaml`
- Add all required screenshots, numbered 1–14, under their corresponding Evidence sections.
- Use clear, readable screenshots showing the relevant commands, configuration, and outputs.
- Ensure your full name is visible in the required screenshots.
- Complete the Notes for Tasks 1–6 in your own words.
- Capture all required evidence before cleaning up Azure resources.
- Plan or complete Azure cleanup according to your lab ownership and reuse arrangements.
- Do not expose passwords, tokens, private keys, cluster credentials, kubeconfig contents, subscription IDs, account IDs, or infrastructure details you are not permitted to share.

---

# Completion Checklist

- [ ] Created or connected to an approved AKS lab cluster
- [ ] Confirmed ready AKS node(s) (Screenshot 1)
- [ ] Created and entered the LoadBalancer lab directory (Screenshot 2)
- [ ] Created the NGINX Deployment manifest (Screenshot 3)
- [ ] Verified successful rollout and two ready NGINX Pods initially (Screenshot 4)
- [ ] Created the LoadBalancer Service manifest (Screenshot 5)
- [ ] Verified the assigned external IP (Screenshot 6)
- [ ] Verified successful public access using curl (Screenshot 7)
- [ ] Created the broken readiness patch (Screenshot 8)
- [ ] Observed the expected incomplete rollout or readiness failure (Screenshot 9)
- [ ] Inspected EndpointSlices during the readiness failure (Screenshot 10)
- [ ] Restored the healthy Deployment and verified public access (Screenshot 11)
- [ ] Scaled the Deployment to four ready Pods and verified updated Service backends (Screenshot 12)
- [ ] Verified public access after scaling (Screenshot 13)
- [ ] Completed the Notes for Tasks 1–6
- [ ] Published the LinkedIn post (Screenshot 14)
- [ ] Included all required YAML files and screenshots
- [ ] Planned or completed Azure cleanup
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
