# DevOps Journey: Day 1 - Mastering Infrastructure as Code (IaC)

This documentation captures my Day 1 immersion into the foundations of **Infrastructure as Code (IaC)**, specifically focusing on **Terraform**.

## Objective

To transition from a developer-only mindset (Java/React) to a **Cloud-Native/DevOps mindset**, understanding how to provision and manage reliable cloud infrastructure using code.

---

## 📖 Key Concepts Exploded

### 1. Understanding Infrastructure as Code (IaC)

In the past, to get a server for my **Wallet API**, a sysadmin would manually log into the AWS Console, click "Launch Instance," and configure the network settings. If that sysadmin leaves or clicks the wrong button, the environment is impossible to recreate.

**IaC is the solution.** It is the practice of managing and provisioning computing infrastructure (servers, databases, networks) through **machine-readable definition files** rather than manual configuration tools.

> **Analogy:** Traditional Ops is like ordering a custom meal verbally; IaC is writing down the exact recipe so _anyone_ can cook the same meal, every single time.

### 2. Why We Need IaC

Modern applications are complex. We don’t just deploy code; we deploy complete systems. We need IaC to solve the fundamental "it works on my machine" problem _at the infrastructure level_.

We require IaC for:

- **Idempotence:** Running the same deployment script multiple times always results in the exact same infrastructure state.
- **Speed & Automation:** We can provision entire environments in minutes, not hours or days.
- **Cost Optimization:** We can "destroy" costly dev environments at the end of the day and "apply" them in the morning automatically.

### 3. What is Terraform and its Benefits

**Terraform by HashiCorp** is the industry-standard, **open-source**, **declarative** IaC tool. Declarative means I describe the "Final State" I want (e.g., "I want 3 servers, a load balancer, and a firewall"), and Terraform calculates the steps to make it happen.

**Key Benefits:**

- **Provider Agnostic:** I can use the same Terraform skills to build my **E-commerce app on AWS** and my **Wallet API on Azure**. This prevents "Vendor Lock-in."
- **State Management:** Terraform keeps track of what it built in a `terraform.tfstate` file. This is crucial for detecting configuration drift and collaboration.
- **Human-Readable Code (HCL):** HashiCorp Configuration Language is simple to write and read, making it easy to audit infrastructure changes during a Pull Request.

### 4. Challenges with the Traditional (Manual) Approach

Relying on "Click-Ops" (clicking around the cloud console) is a major liability, especially in high-compliance environments like banking (**Loop DFS/KCB**):

- **Human Error (The biggest risk):** A single typo or forgotten security rule during manual setup can leave an RDS database containing sensitive wallet data exposed to the public internet.
- **Lack of Traceability:** Who changed the firewall rule? In the console, you don't always know. With IaC, every change is a commit in Git.
- **Configuration Drift:** Over time, environments (Dev, Staging, Production) start to differ because of manual fixes, making debugging a nightmare.

---

## 🛠️ The Terraform Workflow (in Practice)

During my Day 1 testing, I ran into a classic scenario. I was working in **WSL Ubuntu** and tried to use a "short" command:
I had to run alias tf=terraform for tf to be accepted as a command

```bash
# My Attempt
tf init
```
