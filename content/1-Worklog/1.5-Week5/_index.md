---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
### Week 5 Objectives:

* Deploy Amazon RDS for PostgreSQL relational database inside an isolated private subnet.
* Set up secure Amazon S3 cloud storage for automated database backups.
* Finalize the proposal draft and select optimal AWS cloud services for the AI application.

### Tasks to be implemented this week:

| Day | Task | Start Date | End Date | Resource |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Create DB Subnet Group associating Private Subnets across both AZs (`ap-southeast-1a` and `ap-southeast-1b`) | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Initialize Amazon RDS for PostgreSQL (`db.t4g.micro`, Single-AZ) in Private Subnet <br> - Configure database storage parameters and credentials | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Configure Database Security Group to allow inbound port 5432 only from EC2 Application Security Group | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Initialize Amazon S3 Bucket with encryption policy (SSE-S3) and enable Block Public Access <br> - Write automated script to dump PostgreSQL database and upload backups periodically to S3 | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Apply acquired knowledge into the proposal <br> - Select suitable AWS services tailored for the AI project <br> - Draft system architecture and core application functionality | 16/10/2026 | 16/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |

### Week 5 Achievements:

* Successfully provisioned and secured PostgreSQL database running inside a Private Subnet.
* Automated regular database backups to an encrypted S3 bucket.
* Finalized the project proposal outlining the full AWS architecture for Clinical AI.
