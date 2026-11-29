---
title: "Event 4 - From Prototype to Production"
date: 2026-11-14
weight: 4
chapter: false
pre: "<b>4.4. </b>"
---

# Event Report: From Prototype to Production

## Event Information

- **Event:** From Prototype to Production
- **Topic:** Building secure, reliable, and scalable enterprise AI systems on the cloud
- **Date:** November 14, 2026
- **Role:** Attendee

## Overview

The session used a restaurant example to illustrate how an AI prototype can be moved into real-world operation. I learned that a model is only one part of a product: the surrounding system must also protect data, adapt to changing traffic, and respond when a dependent service fails

The main topics included designing systems for production, operating agents with Amazon Bedrock AgentCore, retrieving information, controlling actions, and monitoring system activity

## Key Topics

### 1. Designing systems for production

The speakers discussed four factors to consider when building a system: security, scalability, reliability, and cost. AWS KMS supports data encryption, IAM manages access permissions, and guardrails help control risks specific to AI applications. Load balancing and Auto Scaling help systems adapt to changing traffic. Health checks, retries, and failover support recovery, while caching and smaller models can reduce costs for suitable tasks

### 2. Operating agents with Amazon Bedrock AgentCore

The AgentCore introduction focused on Runtime for running agent sessions, Gateway for connecting tools, and Memory for retaining useful context. The discussion of permissions distinguished a user's permission to invoke an agent from the agent's permission to access resources while processing a request. A hybrid architecture example showed how an AWS-based agent can work with internal components while the ticketing system remains on premises

### 3. Document retrieval and action controls

The RAG example presented document indexing and question-time retrieval as separate steps. The system finds relevant passages and adds them to the model's context so it can generate a grounded response. In the Strands and FastAPI example, a router directed policy questions, ticket-drafting requests, and research requests to suitable agents. The ticket workflow included human approval before submission. The speakers also introduced Langfuse for tracing tool calls and helping investigate slow or failed requests

### 4. Components working together in an AI system

#### Context, document retrieval, and memory

An agent's context can include instructions, conversation history, retrieved documents, tools, and memory. In a RAG workflow, documents are split into passages and converted into vectors for indexing. When a question arrives, the system retrieves relevant passages and provides them to the model. This structure makes it possible to assess retrieval quality separately from answer quality, such as determining whether an inaccurate response resulted from irrelevant retrieved passages or from the model's interpretation

The Memory section distinguished in-session state from information retained for later sessions, such as preferences or summaries. Long-term storage requires consideration of outdated data, retrieval accuracy, and privacy. For MediMind, I need to decide which information is only needed during a consultation and which information users may save to their accounts before considering its use across sessions

#### Tool permissions and human approval

The Gateway example showed why a user's permission to invoke an agent should be distinguished from the agent's permission to use resources while handling a request. In a hybrid support setup, an internal component can retrieve tickets and post replies, while the AWS agent uses only authorized information and tools

In the Strands example, FastAPI received requests and routed policy questions, drafting requests, or research tasks to specialized agents. Looking up information, drafting a response, and submitting a ticket were separate actions; a draft required approval before submission. This approach suggests that MediMind's OCR workflow should let users review extracted information before confirming that it is saved or used to create a reminder

#### Deployment, reliability, and cost

The AWS diagram illustrated a container image stored in Amazon ECR, an application running on Amazon ECS with AWS Fargate across two Availability Zones, and an Application Load Balancer receiving traffic. IAM and Secrets Manager support access control and the handling of sensitive deployment information, while AWS Budgets helps track spending

The session also connected health checks, retries, and failover to specific failure scenarios. If a dependent service temporarily stops responding, the application should clearly communicate its status and limit retries to avoid generating additional load. Caching and smaller models may suit some simple or repeated requests. When choosing an approach, teams should monitor answer quality, latency, and cost together

#### Tracing agent workflows

Langfuse can record steps such as document retrieval, model calls, and tool calls. When a request is slow or fails, a trace helps identify which step to investigate. For the project, I can use simulated scenarios to assess source relevance, citation accuracy, and processing time

## What I Learned and How I Can Apply It

The event gave me a clearer understanding of how to consider security, scalability, reliability, and cost when moving an AI prototype into production. I also learned to separate retrieval from response generation, limit agent permissions, and include human review before important actions

For MediMind Clinical AI, I can assess retrieval and response quality separately and check whether citations match the retrieved documents. Before expanding the prototype, I need to test how the application asks users to confirm uncertain OCR data before saving it, and how it responds when an external service is interrupted

## Personal Reflection

The session helped me better understand the work needed after an AI model reaches the prototype stage. A complete system needs access controls, recovery mechanisms, monitoring, and a process for people to review important actions. These are topics I can continue studying and relate to MediMind's development

## Event Photos

![Group photo at the event](images/group-photo.png)

![AWS deployment architecture with ECS and Fargate across two Availability Zones](images/aws-architecture.png)

![Document indexing and question-based retrieval in RAG](images/rag.png)

![Permissions for invoking an agent and accessing resources](images/authorization.png)
