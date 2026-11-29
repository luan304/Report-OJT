---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
### Week 6 Objectives:

* Deploy an Amazon EC2 instance attached with Amazon EBS (gp3) for vector database persistence.
* Configure server management via AWS Systems Manager (SSM) replacing SSH.
* Finalize the project topic, flesh out project ideas, and start project execution.

### Tasks to be implemented this week:

| Day | Task | Start Date | End Date | Resource |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Launch an Amazon EC2 instance (`t3.large`) in Public Subnet associated with Application Security Group | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Create and attach an Amazon EBS volume (`30 GB gp3`) as persistent storage for ChromaDB vectors and uploads | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Configure EBS auto-mount on Linux boot (fstab) and grant directory permissions to Docker non-root user (UID 1000) | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Install AWS SSM Agent and attach IAM Role for EC2 remote administration via Session Manager (port 22 closed) <br> - Store configuration variables in AWS Systems Manager Parameter Store | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Finalize topic selection and ideas for the project and initiate development | 23/10/2026 | 23/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |

### Week 6 Achievements:

* Successfully set up an EC2 t3.large instance with EBS gp3 optimized for vector database workloads.
* Achieved secure, portless instance management using AWS Systems Manager Session Manager.
* Finalized the project direction and kickstarted the initial project implementation phase.
