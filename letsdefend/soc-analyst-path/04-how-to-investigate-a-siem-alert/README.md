# How to Investigate a SIEM Alert

**Platform:** LetsDefend | **Path:** SOC Analyst | **Status:** Completed (7 lessons)
**Goal:** Learn the step-by-step process an analyst follows from the moment an alert fires until it is closed.

---

## 1. Introduction to SIEM Alerts
A SIEM alert is a notification that collected logs matched a **detection rule**. An alert is a *lead*, not a verdict. A typical alert shows: rule name, severity, time, source and destination, affected host or user, and a short description.

## 2. Detection
Understand **why the rule fired** before anything else: what behavior does it look for, and what would a real hit versus a false alarm look like? Knowing the rule's logic stops you from either panicking or dismissing too quickly.

## 3. Case Creation and Playbook Initiation
- Open a **case/ticket** so the work is tracked
- Pick the matching **playbook** (phishing, malware, web attack, and so on) so every analyst handles it the same way
- Set the initial **severity** and note what you already know

## 4. Email Analysis
If the alert involves an email: check sender, headers (SPF/DKIM/DMARC), links, and attachments, and look for other recipients. (Details in the [Phishing Email Analysis](../02-phishing-email-analysis/README.md) note.)

## 5. Network and Log Analysis
Gather evidence from logs around the alert's **time window**:
- **Firewall / proxy:** what did the host connect to?
- **DNS:** which domains were requested?
- **Reputation checks:** IPs, domains, and URLs against threat intel
- **Related events:** other alerts from the same host, user, or IP

## 6. Endpoint Analysis
Use **EDR or host logs** to see what happened on the machine: the process tree, files created, network connections, and persistence. If the host looks compromised, **isolate it** and collect evidence.

## 7. Result
Reach and record a conclusion:
- **True positive** (real threat): contain, escalate, document
- **False positive:** close with a clear explanation, and suggest rule tuning if it keeps happening
- Always write what you checked, what you found, and why you decided

---

## Investigation checklist
1. Read and understand the alert and its rule
2. Open the case and follow the playbook
3. Collect evidence (email, network, logs, endpoint)
4. Correlate: does the evidence agree across sources?
5. Decide: true or false positive
6. Respond or escalate
7. Document and close

## Course reflections

### Takeaways
- An alert is a starting point. The investigation is where I earn the verdict.
- Understanding **why a rule fired** is the fastest way to tell true from false positives.
- Evidence should come from **more than one source** (email, network, endpoint). One data point can mislead.
- The playbook keeps my work consistent and makes handoffs easy.
- Good documentation matters as much as the verdict, because the next analyst (or an auditor) has to follow my reasoning.
- Repeated false positives should become a tuning suggestion, not just a closed ticket.

## Related notes
- [SOC Fundamentals](../01-soc-fundamentals/README.md)
- [Phishing Email Analysis](../02-phishing-email-analysis/README.md)
- [Detecting Web Attacks](../03-detecting-web-attacks/README.md)
