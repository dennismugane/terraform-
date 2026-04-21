# Transitioning from Java Developer to DevOps: My Day 1 with Terraform

**Date:** April 21, 2026  
**Author:** Dennis Muigo  
**Tags:** #DevOps #Java #Terraform #Cloud #LearningInPublic

---

## Introduction: Why I stepped out of my Java bubble

For the past few months, I’ve been deep in the world of **Spring Boot**, **React**, and **Java**. I’ve been building a Wallet API and an e-commerce platform, focusing on business logic, transactional integrity, and REST endpoints.

But yesterday, I hit a wall. I realized that writing great code is only half the battle. If I can't deploy that code reliably, securely, and repeatedly, then my application is just a "cool project" on my local machine.

**Today, I officially started my DevOps journey.** My tool of choice? **Terraform.**

---

## The "Aha!" Moment: Why a Full-Stack Dev needs IaC

As developers, we often suffer from "Click-Ops." We log into the AWS or Azure console, click around, launch a database, and hope we remember the settings we chose.

**Infrastructure as Code (IaC)** changes that. It treats your servers, networks, and databases exactly like your Java code.

### Why this matters for the Java ecosystem:

1. **Consistency:** No more "it works on my staging server but not in production."
2. **Version Control:** If I accidentally delete a subnet, I don't panic. I just look at my Git history and revert.
3. **Speed:** I can spin up a complete environment for my Wallet API in minutes, not hours.

---

## My Day 1 Workflow: The Terraform Lifecycle

I spent today setting up Terraform in my **WSL (Ubuntu)** environment. Here is the mental model I built for how Terraform actually works:

1. **`terraform init`**: Think of this like `mvn install` or `npm install`. It downloads the "providers" (the drivers) for AWS or Azure.
2. **`terraform plan`**: This is the "Dry Run." It’s like a code review from the cloud. It tells you exactly what it's about to build before you spend a single cent.
3. **`terraform apply`**: The "Go" button. This makes the real API calls to the cloud.
4. **`terraform.tfstate`**: The "Source of Truth." It’s a JSON file that remembers everything Terraform has built.

---

## Hard Lessons Learned (The Blooper Reel)

DevOps isn't always smooth. I ran into a few issues that taught me more than any tutorial could:

- **The Command Trap:** I tried running `tf init`. Ubuntu told me to install a package called `tf`. **Don't do it!** That's a text-game client from the 90s. I learned to use an alias instead: `alias tf='terraform'`.
- **The Security Scare:** I accidentally initialized Git in my Home directory. Suddenly, Git was trying to track my private `.aws` and `.azure` keys.
- **The Fix:** I learned the importance of a `.gitignore` file immediately. **Pro-tip:** Never commit your `.tfstate` files; they can contain sensitive data!

---

## Looking Ahead

My goal is to become a **Multi-Cloud DevOps Engineer**, bridging the gap between Java development and cloud infrastructure. By the end of this journey, my Wallet API & e-commerce application won't just be code—it will be a self-healing, automated system running on AWS/Azure.

**Are you a developer moving into DevOps? Let's connect! What was your biggest "Day 1" mistake?**

---

_Follow my journey on GitHub: [dennismugane](https://github.com/dennismugane)_
