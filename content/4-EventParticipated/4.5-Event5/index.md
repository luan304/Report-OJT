---
title: "Event 5 - AWS Student Community Day Vietnam 2026"
date: 2026-11-21
weight: 5
chapter: false
pre: "<b>4.5.</b>"
---

# Event Report: AWS Student Community Day Vietnam 2026

## Event Information

- **Event:** AWS Student Community Day Vietnam 2026
- **Date:** Saturday, November 21, 2026, 09:00–11:30
- **Venue:** 26th floor, Bitexco Tower, Ho Chi Minh City
- **Role:** Attendee

## Overview

I attended AWS Student Community Day to learn how student clubs apply cloud knowledge in their projects and how to approach network security on AWS. Representatives from four AWS Student Builder Groups participated, along with technical talks, project experiences, and short knowledge challenges

## Key Topics

### 1. Builder journeys across universities

Representatives from AWS Student Builder Groups at HCMUTE, HUFLIT, PTIT HCM, and SGU shared their experiences in the student cloud community. Their presentations introduced me to groups at other universities and gave insight into how students collaborate, learn, and develop projects

### 2. Layered network security on AWS

The technical session focused on system segmentation, selecting controls that match risk levels, and regularly checking configurations. The reference diagram illustrated the role of each layer:

- **Edge layer:** Protect a public website and control traffic from the internet
- **Network layer:** Segment the environment and review routes between zones
- **Application layer:** Use security groups and identity controls to limit resource access
- **Verification:** Check connectivity, review network logs, and manage infrastructure changes as code for easier review

From this, I concluded that teams should identify the connections an application truly needs before creating rules. After a change, they can test one allowed connection and one blocked connection to compare with the design

### 3. Project experience and community activities

In **Unlocking Prove It**, Ngũ Hành Team shared its journey to become **2nd runner-up** in the Prove It competition. The presentation gave me an example of how to report a project clearly: describe what was tested, the criteria behind choices, and lessons learned

**Quiz Quest** and **Word Quest** gave attendees a chance to review AWS and cloud concepts through short questions. These activities also helped students from different universities exchange experiences and meet others with similar interests

## What I Learned and How I Can Apply It

For MediMind Clinical AI, I can apply the security concepts by documenting the required connections from the public entry point to the application and database layers. In a test environment, I will check both an allowed route and ensure the database remains isolated. When writing a workshop report, I will also record the reasons for architectural choices and verification results so readers can follow the decision‑making process

## Personal Reflection

The event helped me understand how student groups build cloud‑learning communities and share project experiences. The layered network security session also gave me a more systematic approach: identify required connections, set appropriate boundaries, and verify configurations after changes

## Event Photos

![AWS Student Community Day Opening Screen](images/event.png)

![Networking at AWS Student Community Day](images/clubs.png)

![Slide on Multi-Layer Cloud Security](images/security.png)

![Group photo of attendees](images/group.png)

---

## Conclusion

The **First Cloud AI Journey Kickoff** delivered both motivation and actionable engineering depth through the Triage Bot and Market Slack Bot case studies. The practical lessons in requirement scoping, system boundary enforcement, and event‑driven architecture will serve as invaluable guidance throughout my upcoming internship projects
