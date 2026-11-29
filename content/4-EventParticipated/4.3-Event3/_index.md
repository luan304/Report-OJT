---
title: "Event 3 - AWS First Cloud AI Journey Community Day"
date: 2026-10-31
weight: 3
chapter: false
pre: "<b>4.3. </b>"
---

# Event Report: AWS First Cloud AI Journey Community Day

## Event Overview

- **Event Name:** AWS First Cloud AI Journey Community Day
- **Date:** Saturday, October 31, 2026
- **Role:** Participant

On **October 31, 2026**, I attended the **Community Day** organized by the **First Cloud AI Journey (FCAJ)** community

The sessions gave me practical perspectives on how to learn AWS effectively, organize AI-assisted software development workflows, and build Serverless applications connected to real-world product operations

---

## 1. New to AWS? Where Should You Start?

The opening session addressed a common question for beginners: where to start with AWS, which resources to follow, and how to leverage AWS credits for hands-on practice

### Suggested Learning Path

The **A Suggested AWS Learning Order** slide outlined four core steps:

1. **Foundations:** Build core knowledge of cloud concepts, Regions, Availability Zones, IAM, and security
2. **Hands-on:** Practice through lab exercises to understand how each service works
3. **Take Notes:** Document concepts, encountered errors, and solutions
4. **Connect:** Engage with the community to exchange knowledge and stay motivated

Beyond the slides, I also saw a live walkthrough of AWS learning portals and community channels

My key takeaway was to combine reading documentation, hands-on labs, and note-taking rather than skimming through too many services without understanding how to use them

---

## 2. Lessons Learned from Building Software Factories

**Henry (Duc) Bui**, Head of Engineering at **CloudThinker**, shared practical lessons through the topic **Lessons Learned from Building Software Factories**

This session helped me visualize how a team structures its workflow when working with coding agents: preparing context, managing repositories, running tests, and providing clear evidence for code reviewers

### A Shared Control Folder

The **One folder runs everything** slide introduced a `control` folder as the starting point for every working session

This folder holds notes, skills, and environment guidelines, allowing the agent to access application repositories, infrastructure, documentation, and target machines

From my perspective, centralizing this information ensures the agent always has consistent context instead of starting each session from scratch

### Merge Requests with Visual Evidence

Another slide demonstrated attaching before-and-after screenshots in both light/dark modes and wide/narrow viewports

This allows reviewers to visually verify UI changes directly inside the merge request

Since I am currently building the UI for my own project, I noted this habit of saving result screenshots and clearly describing edits to make reviews smoother

### Sharing Test Results Across Sessions

The **Many sessions, one shared test cache** section explained how multiple coding sessions share a unified test result cache

When related source code has not changed, previous test results are reused and tests are only re-run when new changes occur

This showed me that optimizing development speed is not only about writing code faster, but also about reducing test wait times

---

## 3. Building a Game Application with Serverless

Another session explored building a game application on **Serverless**, from service selection to organizing system components

The **Why Serverless?** slide highlighted reduced server management overhead, automatic scaling, and pay-as-you-go pricing

I also noted the shared responsibility model: while AWS manages the underlying infrastructure, developers remain responsible for application code, IAM permissions, and data

### Comparing Before and After Architectures

Two slides—**Architecture — Then** and **Architecture — Now**—showed how the application architecture evolved across two stages, covering the frontend, authentication, APIs, Lambda processing, data storage, and monitoring

Although I did not dive into every connection detail, comparing the two diagrams showed how architecture evolves as workflows and product requirements become clearer

### Chrono Genesis TCG Project

The **Chrono Genesis TCG** showcase demonstrated the **Host Private Duel** feature, displaying private room creation, room codes, and opponent waiting states

Seeing the live product alongside its architecture diagram helped me connect a specific UI action to the Backend components supporting it

---

## 4. Lambda Web Functions: Native HTTP Engine

One slide introduced **Lambda Web Functions: Native HTTP Engine** with three main capabilities:

- **Native HTTP Socket:** Direct HTTP traffic handling with low latency
- **Full Container Support:** Full container support for custom runtimes
- **Direct Framework Routing:** Direct routing to web frameworks

This gave me a clear direction to explore how Backend frameworks are packaged and how HTTP requests are handled inside Lambda for future development phases

---

## 5. AWS SQS: Asynchronous Systems

The talk by **Luong Cam Dao (FCAJ)** covered **AWS SQS: Asynchronous Systems**

This introduced me to message queues and asynchronous processing—decoupling request intake from heavy downstream processing

I noted this topic for deeper study when my project needs to handle independent background tasks

---

## 6. Key Outcomes and Takeaways

After Community Day, I summarized my main takeaways:

- Established a clearer AWS learning roadmap: foundations, hands-on practice, note-taking, and community connection
- Learned how to organize consistent context and documentation when working with coding agents
- Recognized the value of visual evidence in merge request reviews
- Gained a new perspective on sharing test caches across development sessions
- Connected product UI interactions with Serverless Backend architecture through a real game case study
- Noted Lambda and SQS topics for further exploration

---

## Personal Reflection

At the time of this event, my project was mainly focused on building the UI, initializing the Backend, and shaping the system structure

Therefore, the most useful takeaway for me was organizing work cleanly and separating the system into components with clear responsibilities

I can apply this immediately through small habits like structuring source code, documenting workflows, and saving UI screenshots before moving on to Serverless, Lambda, or SQS in later stages

Community Day was also a great opportunity to meet FCAJ members and learn practical lessons from builders in the community

---

## Event Photos

![Photo at FCAJ Community Day on 31/10/2026](images/community-day-photo.png)
