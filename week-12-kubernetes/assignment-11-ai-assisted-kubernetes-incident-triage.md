# Assignment 11 — AI-Assisted Kubernetes Incident Triage

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Configure a read-only Bash triage script for your Book Review App, connect it to Claude Code through `/k8s-triage`, simulate one controlled failure, recover the application manually, and verify recovery.

**Workflow: Gather → Analyze → Human Act → Verify**

---

## Submission Details

**Full Name:** Evangeline Obeta

**Kubernetes Platform:** Azure Kubernetes Service (AKS)

**Selected Workload:** backend Deployment (container backend, 2 replicas, Pod selector app=backend, Service backend)

**Namespace:** book-review

**GitHub Repository URL:** https://github.com/EAgeless/devops-micro-internship-pravinmishra.git

**Simulated Incident:** Invalid image. I set a non-existent tag on the backend container, which caused ErrImagePull / ImagePullBackOff.

**Baseline Status:** HEALTHY (exit code 0). 

**Recovery Status:** HEALTHY (exit code 0) with no FAIL.

---

# Task 1 — Discover the Application and Capture a Healthy Baseline

## Goal

Identify the actual application configuration and prove that the selected workload is healthy before incident simulation.

### Evidence

#### Screenshot 1 — Healthy Pods and ready Service backends

![Healthy Pods and ready](screenshots/Wk-12-Ass-11-scrn-1.png)

---

#### Screenshot 2 — Workspace directory structure

![Workspace directory structure](screenshots/Wk-12-Ass-11-scrn-2.png)

### Notes

**1. What proves the selected Pods are ready, not merely running?**

The READY column shows all containers ready (for example 1/1) alongside STATUS Running. A Pod can be Running while its container is still failing its readiness check, so Running alone proves nothing. The Pod's Ready condition must be True.

**2. What proves the Service has ready backends?**

The EndpointSlice for the backend Service lists Pod IP addresses with conditions.ready: true. The Endpoints output shows the same Pod IPs on port 3001. An empty list would mean no Pod can receive traffic.

**3. Why must the original image be recorded before incident simulation?**

The failure replaces the working image with a bad one. The recorded image, docker.io/agelesseva/book-review-backend:latest, gives me the exact value to restore, so I'm not guessing during an incident.

---

# Task 2 — Configure CLAUDE.md

## Goal

Define the project configuration, incident workflow, and safety boundary for Claude Code.

### Evidence

#### Screenshot 3 — CLAUDE.md showing application configuration, workflow, safety rules, and output rules

![CLAUDE.md showing application configuration](screenshots/Wk-12-Ass-11-scrn-3.png)

### Notes

**1. Why does Claude need project-specific cluster rules?**

Claude doesn't know my namespace, labels, Service name or safety limits. CLAUDE.md gives it the real configuration, so it inspects the right workload. It also sets boundaries, such as read-only diagnosis and no credential disclosure.

**2. Why must a human execute recovery commands?**

A human understands the business impact and takes responsibility for changes. Restarting or rolling back the wrong thing can make an outage worse. Human execution also keeps the record of who changed what.

**3. Which rule prevents an unsupported diagnosis?**

The rule that conclusions must be based on evidence from the report. If a required Kubernetes query fails, Claude must report the failure and not guess a cause.

---

# Task 3 — Plan the Read-Only Triage Workflow

## Goal

Ask Claude Code to explain the five health checks before running the supplied script.

### Evidence

#### Screenshot 4 — Claude Code showing the five-check read-only plan

![Claude Code showing the five-check](screenshots/Wk-12-Ass-11-scrn-4.png)

### Notes

**1. Which part represents the Gather phase?**

The five read-only checks: Pod status, readiness, restart counts, namespace Warning events and ready Service backends. The triage script performs them and saves the report.

**2. How did you verify that Claude did not change anything?**

I reviewed Claude's tool activity and confirmed it requested no file edits and no cluster-changing commands. Afterwards I checked that the Deployment and Pods were unchanged.

**3. Why is planning before coding useful for incident triage?**

It lets me review the exact commands and confirm they are read-only before anything runs. It also defines what healthy and unhealthy look like, so the later results are easy to interpret.

---

# Task 4 — Configure and Validate the Bash Script

## Goal

Configure the supplied triage script for the selected workload and validate its syntax.

### Evidence

#### Screenshot 5 — Script configuration variables and checks array

![Script configuration variables](screenshots/Wk-12-Ass-11-scrn-5.png)

---

#### Screenshot 6 — Functions for status, readiness, restarts, events, and Service backends

![Functions for status, readiness, restarts](screenshots/Wk-12-Ass-11-scrn-6.png)

---

#### Screenshot 7 — Preflight, summary, and exit-code logic

![Preflight, summary, and exit-code logic](screenshots/Wk-12-Ass-11-scrn-7.png)

---

#### Screenshot 8 — Successful syntax validation and executable permission

![Successful syntax validation](screenshots/Wk-12-Ass-11-scrn-8.png)

### Notes

**1. Why must the script fail when no Pods match the configured selector?**

No matching Pods is itself an outage, or a sign of a wrong selector. A script that printed "no problems found" would be falsely reassuring. Failing loudly prevents a false healthy result.

**2. How does the readiness check detect a running but unready Pod?**

It reads each Pod's Ready condition, or the ready container count, and not just the phase. A Pod with phase Running but Ready=False (such as 0/1) is flagged.

**3. Why are Service backends checked separately from Pod health?**

Healthy Pods don't guarantee the Service routes to them. A selector mismatch or readiness failure can leave the Service with no backends. The Service check shows whether users can actually be served.

**4. What do exit codes 0, 1, and 2 represent?**

0: HEALTHY, all checks passed.

1: WARN, no failed checks but warnings need review.

2: FAIL, at least one required check failed.

---

# Task 5 — Run the Healthy Baseline Report

## Goal

Run the script on the healthy application and confirm that it contains no failed checks.

### Evidence

#### Screenshot 9 — Baseline report showing your full name and all checks

![Baseline report showing your full name](screenshots/Wk-12-Ass-11-scrn-9.png)

---

#### Screenshot 10 — Captured exit code and final summary

![Captured exit code and final summary](screenshots/Wk-12-Ass-11-scrn-10.png)

### Notes

**1. What is the baseline status?**

HEALTHY, exit code 0. [confirm] If yours showed WARN, state the warning and why it was understood.

**2. Which evidence proves the Service has a ready backend?**

The report's Service backends check, backed by the EndpointSlice or Endpoints output, lists the backend Pods' IP addresses as ready.

**3. What is the difference between a warning and a failure?**

A warning means something deserves review but the workload still works, such as an old Warning event or a past restart. A failure means a required check failed, such as Pods not ready or no backends.

---

# Task 6 — Configure and Run the Claude Code Skill

## Goal

Connect the Bash script to a manually invoked Claude Code evidence-analysis workflow.

### Evidence

#### Screenshot 11 — SKILL.md showing frontmatter and safety rules

![SKILL.md showing frontmatter and safety rules](screenshots/Wk-12-Ass-11-scrn-11.png)

---

#### Screenshot 12 — Baseline `/k8s-triage` analysis

![Baseline `/k8s-triage` analysis](screenshots/Wk-12-Ass-11-scrn-12.png)

### Notes

**1. What does Bash do in this workflow?**

Bash runs the same fixed read-only kubectl checks every time and writes the report. It collects facts in a repeatable way.

**2. What does Claude do in this workflow?**

Claude reads the report, summarizes the evidence, explains the likely cause, and suggests a next step as text. It doesn't execute changes.

**3. Why are instructions alone insufficient to guarantee read-only access?**

CLAUDE.md and SKILL.md are guidance, not technical enforcement. A model can misunderstand or be approved to run a command it shouldn't. Real protection needs human review of tool requests and read-only Kubernetes credentials.

---

# Task 7 — Simulate One Controlled Incident

## Goal

Create one controlled failure, save its evidence, and let Claude analyze it without executing recovery.

### Evidence

#### Screenshot 13 — Failed or unready Pod evidence and current Service backends

![Failed or unready Pod evidence](screenshots/Wk-12-Ass-11-scrn-13.png)

---

#### Screenshot 14 — Failed `/k8s-triage` analysis with evidence and a suggested manual recovery command

![Failed `/k8s-triage` analysis](screenshots/Wk-12-Ass-11-scrn-14.png)

---

#### Screenshot 15 — Saved `incident-failure-report.txt`

![Saved `incident-failure-report.txt`](screenshots/Wk-12-Ass-11-scrn-15.png)

### Notes

**1. Which failure did you choose?**

An invalid image tag on the backend Deployment's backend container, applied with kubectl set image using a tag that doesn't exist.

**2. Which checks failed, and what evidence proved it?**

The Pod status check failed because the new Pod showed ErrImagePull / ImagePullBackOff. The readiness check failed because that Pod was 0/1. Warning events recorded the failed image pull. The overall result was FAIL with exit code 2.

**3. Did Claude execute recovery? Why is that important?**

No. It only suggested the recovery command as text, and I ran it myself. That keeps a human in control of cluster changes.

**4. Why might the Service retain ready backends during the incident?**

With 2 replicas and a rolling update, the older healthy Pods keep running until new ones become ready. The bad Pod never becomes ready, so the Service keeps routing to the old Pods.

---

# Task 8 — Recover Manually and Verify

## Goal

Restore the healthy configuration yourself and verify recovery using a second triage report.

### Evidence

#### Screenshot 16 — Recovered Pods and ready Service backends

![Recovered Pods and ready Service backends](screenshots/Wk-12-Ass-11-scrn-16.png)

---

#### Screenshot 17 — Recovered `/k8s-triage` analysis

![Recovered `/k8s-triage` analysis](screenshots/Wk-12-Ass-11-scrn-17.png)

---

#### Screenshot 18 — Reports directory showing failure and recovery reports

![Reports directory showing failure](screenshots/Wk-12-Ass-11-scrn-18.png)

---

#### Screenshot 19 — `incident-summary.md` with all required sections

![`incident-summary.md` with all required sections](screenshots/Wk-12-Ass-11-scrn-19.jpeg)

### Notes

**1. What manual recovery action did you execute?**

I ran kubectl set image deployment/backend backend=docker.io/agelesseva/book-review-backend:latest -n book-review to restore the original image. 

**2. What proves the workload recovered?**

The rollout completed, the failed Pod disappeared, and all backend Pods showed Running and Ready. The Service had ready backends again, and the second report had no FAIL.

**3. Why is the second triage run necessary?**

Looking at Pods once isn't proof. Running the same script again gives repeatable, comparable evidence that recovery worked, using the same checks as the failure report.

**4. Why should AI not automatically restart every failing production workload?**

A restart can hide the root cause, lose evidence, or make an outage worse. It could also hit the wrong workload or cause data loss. Restarting doesn't fix real causes such as a bad image, configuration or dependency. A human must judge the impact first.

### Remaining WARN Results

Explain any WARN results remaining after recovery, or write “None.”

None

---

# Task 9 — Publish Your Kubernetes Incident-Triage Workflow on LinkedIn

## Goal

Share the incident-triage workflow you completed and explain the role of human control.

### Evidence

#### Screenshot 20 — Published LinkedIn post about your Kubernetes incident-triage workflow

![LinkedIn post](screenshots/Wk-12-Ass-Lnkdn.jpeg)

### LinkedIn Post URL

https://lnkd.in/p/dGKrbfqg

---

# Required Project Files

Include these files in your project repository:

- `CLAUDE.md`
- `lab-config.md`
- `scripts/k8s-triage.sh`
- `.claude/skills/k8s-triage/SKILL.md`
- `reports/incident-failure-report.txt`
- `reports/recovery-report.txt`
- `incident-summary.md`

Your `incident-summary.md` must contain:

1. Reported Symptom
2. Evidence Collected
3. Most Likely Cause
4. Human-Approved Recovery Action
5. Verification
6. Safety Decision
7. Agentic Loop Mapping

---

# Final Summary

## Evidence and Cause

Summarize the evidence and the supported cause of the incident.

The baseline triage report was HEALTHY. After I set an invalid image tag on the backend container of the backend Deployment in the book-review namespace, a new Pod could not start. The report showed FAIL (exit code 2). The Pod status check showed ErrImagePull / ImagePullBackOff, and the readiness check showed the new Pod at 0/1. The Warning events recorded the failed image pull. The evidence supported one cause: the Deployment referenced an image tag that did not exist. The older Pods stayed ready, so the Service kept ready backends and the app kept serving. I saved the failure report as incident-failure-report.txt before recovery. 

## Manual Recovery

Describe the command or configuration change you performed.

I restored the recorded original image myself in a regular terminal, not through Claude:

kubectl set image deployment/backend backend=docker.io/agelesseva/book-review-backend:latest -n book-review
kubectl rollout status deployment/backend -n book-review --timeout=180s

I ran these after confirming the context and the target namespace, Deployment and container.

## Verification

Explain how the recovery report and Kubernetes outputs confirmed recovery.

The rollout completed and the failed Pod disappeared. All backend Pods returned to Running and Ready, and the Service's EndpointSlice again listed ready backend addresses. I then ran /k8s-triage a second time. The recovery report had no FAIL, and I saved it as recovery-report.txt next to the failure report. Historical Warning events from the incident can remain after recovery without meaning the workload is still unhealthy.

## Safety Decision

Explain how you kept Claude’s role limited to evidence gathering and analysis.

Claude's role was limited to analyzing evidence and suggesting a next step. The Bash script performed all the read-only data collection and only wrote local report files. CLAUDE.md and SKILL.md set read-only rules and required evidence-based conclusions. I reviewed Claude's tool requests and approved nothing that changed the cluster. Claude suggested the recovery command as text, and I executed it myself. I knew instructions alone are not a technical guarantee, so human review was my real control. I also kept credentials and secrets out of the reports and screenshots.

---

# Submission Instructions

- Include all 20 required screenshots under their corresponding Evidence sections.
- Complete all Notes questions in your own words.
- Include the required project files in your linked repository.
- Include your published LinkedIn post URL.
- Use clear, readable screenshots showing relevant commands, configuration, and outputs.
- Display your full name before taking required terminal screenshots.
- Preserve the failure report before recovery.
- Ensure the baseline and recovery reports contain no FAIL results.
- Explain any WARN results remaining after recovery.
- Review reports, logs, configuration records, and screenshots before publishing.
- Do not expose credentials, kubeconfig contents, tokens, certificates, JWT secrets, or confidential account information.

---

# Completion Checklist

- [ ] Confirmed the personal lab context
- [ ] Discovered and recorded application configuration
- [ ] Recorded the original working image
- [ ] Captured healthy Pods and ready Service backends (Screenshot 1)
- [ ] Created the workspace (Screenshot 2)
- [ ] Configured CLAUDE.md (Screenshot 3)
- [ ] Reviewed the five-check triage plan (Screenshot 4)
- [ ] Configured and reviewed the supplied script (Screenshots 5–7)
- [ ] Passed Bash syntax validation and set executable permission (Screenshot 8)
- [ ] Captured a baseline report with no FAIL (Screenshot 9)
- [ ] Captured the correct exit code (Screenshot 10)
- [ ] Configured and invoked `/k8s-triage` (Screenshots 11–12)
- [ ] Simulated one controlled incident manually (Screenshot 13)
- [ ] Reviewed Claude’s failed-state analysis (Screenshot 14)
- [ ] Saved failure evidence before recovery (Screenshot 15)
- [ ] Executed recovery manually and waited for rollout completion
- [ ] Confirmed recovered Pods and ready Service backends (Screenshot 16)
- [ ] Captured recovery analysis with no FAIL (Screenshot 17)
- [ ] Explained any remaining warnings
- [ ] Saved failure and recovery reports (Screenshot 18)
- [ ] Completed the seven-section incident summary (Screenshot 19)
- [ ] Answered all Notes questions
- [ ] Published the LinkedIn post (Screenshot 20)
- [ ] Included the LinkedIn post URL
- [ ] Included all required project files
- [ ] Checked that no sensitive information is exposed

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
