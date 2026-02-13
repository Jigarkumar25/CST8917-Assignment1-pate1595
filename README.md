# Serverless Computing Critical Analysis

**Name:** Jigarkumar Patel  
**Student Number:** 041169204  
**Course Code:** CST8917 - Serverless Applications  
**Assignment:** Assignment 1  
**Date:** 13 Feb 2026

---

# Part 1: Paper Summary

In *Serverless Computing: One Step Forward, Two Steps Back* (Hellerstein et al., 2019), the authors argue that serverless computing simplifies infrastructure management but simultaneously reintroduces architectural limitations that distributed systems research had previously overcome. The phrase “one step forward, two steps back” reflects this tension: serverless platforms remove operational burdens such as server provisioning and scaling, yet they constrain communication, state management, and hardware flexibility in ways that limit advanced distributed workloads.

The central thesis of the paper is that first generation Function as a Service platforms, such as AWS Lambda, provide abstraction and elasticity at the cost of control and performance. While serverless computing is effective for event driven applications and lightweight microservices, it struggles to support data intensive, stateful, and high performance workloads. The authors argue that these limitations are not incidental but stem from the design principles of stateless, short lived functions.

One major limitation is strict execution time constraints. Serverless platforms typically impose maximum runtime limits on functions. According to the authors, this prevents long running analytics, machine learning training, and scientific workloads from running efficiently. Developers must artificially decompose applications into smaller fragments, increasing orchestration complexity and reducing performance predictability.

Communication is another core issue. Serverless functions are not directly addressable and cannot maintain persistent network connections. Instead, they communicate through external storage systems such as object storage or databases. The authors argue that this design introduces input output bottlenecks and increases latency, making distributed coordination inefficient. This reliance on storage as an intermediary is presented as a regression compared to traditional distributed systems that allow direct communication.

The paper also identifies the “data shipping” anti pattern. Instead of moving computation closer to where data resides, serverless systems frequently require large datasets to be transferred to ephemeral functions. This separation between compute and storage increases network overhead and degrades performance, especially for big data workloads.

Limited hardware access further restricts serverless adoption. First generation platforms generally do not provide access to GPUs or specialized accelerators. As a result, high performance computing and advanced machine learning workloads cannot fully leverage serverless infrastructure.

To address these shortcomings, the authors propose future directions for cloud programming. They advocate for stateful services as first class abstractions, longer running executions without artificial time limits, improved communication mechanisms between functions, tighter integration of compute and storage, and support for specialized hardware. Their vision suggests that serverless must evolve beyond stateless event handlers to support modern distributed systems effectively.

Overall, the paper concludes that while serverless computing simplifies deployment and scaling, its architectural trade offs significantly limit its applicability to complex distributed workloads.

---

# Part 2: Azure Durable Functions Deep Dive

## 1. Orchestration Model

Azure Durable Functions introduces a structured orchestration model composed of client, orchestrator, and activity functions. A client function initiates a workflow, the orchestrator defines the control flow, and activity functions execute individual tasks. This model differs significantly from basic Function as a Service platforms where functions execute independently without built in coordination.

This orchestration framework directly responds to the paper’s criticism that first generation serverless lacks proper distributed programming abstractions. Instead of manually coordinating functions using storage or messaging systems, developers define workflows declaratively in code. Durable Functions therefore restores a level of structured coordination that the authors argue is missing in early serverless models. However, it achieves this through abstraction rather than through a fundamental redesign of the underlying execution model.

**Source:** Microsoft Learn Durable Functions Overview

---

## 2. State Management

Durable Functions manages state using event sourcing. The execution history of an orchestrator function is stored in Azure Storage. When the function resumes, the runtime replays past events to reconstruct its state deterministically.

This approach directly addresses the paper’s criticism that serverless functions are stateless and therefore unsuitable for stateful applications. Durable Functions provides reliable, long lived state without requiring developers to manually persist application state. In this sense, it moves toward the authors’ proposal for stateful services as first class abstractions.

However, state persistence still depends on external storage systems. The architecture continues to separate compute and storage, which means the fundamental storage mediated coordination model remains unchanged.

**Source:** Microsoft Learn Orchestrator Functions and State Management

---

## 3. Execution Timeouts

Durable orchestrator functions can run for extended durations because their state is checkpointed and replayed. Unlike standard Azure Functions that are subject to strict runtime limits, orchestrations can represent long running business processes lasting hours or days.

This capability directly addresses the authors’ concern that short execution time limits make serverless unsuitable for long running workflows. By decoupling logical workflow duration from physical execution time, Durable Functions removes a major practical constraint identified in the paper.

However, activity functions still operate within hosting plan time limits. As a result, long running computation must still be divided into bounded tasks. The platform reduces, but does not completely eliminate, the structural constraint of time limited execution.

**Source:** Microsoft Learn Azure Functions Hosting and Timeout Behavior

---

## 4. Communication Between Functions

Durable Functions uses the Durable Task framework to coordinate communication between orchestrator and activity functions. The orchestrator schedules activities and awaits their results through built in APIs, simplifying distributed coordination from the developer’s perspective.

This abstraction partially addresses the paper’s criticism that serverless relies on inefficient storage based communication. Developers no longer manually move data through storage layers. However, under the hood, Azure Storage queues and tables still mediate communication. Therefore, the architectural dependence on storage as an intermediary persists. Durable Functions improves the programming model but does not eliminate the input output bottleneck at the infrastructure level.

**Source:** Microsoft Learn Durable Task Framework Architecture

---

## 5. Parallel Execution Fan Out Fan In

Durable Functions supports the fan out fan in pattern, allowing orchestrators to launch multiple activity functions in parallel and aggregate their results. This provides built in support for distributed parallel workloads.

This feature responds directly to the paper’s concern that first generation serverless platforms are poorly suited for distributed computing patterns. Developers can implement parallelism without manually managing infrastructure.

Nevertheless, scalability remains bounded by storage throughput and platform limits. While the abstraction simplifies distributed programming, it does not fully resolve the underlying architectural trade offs described in the paper.

**Source:** Microsoft Learn Fan Out Fan In Pattern

---

# Part 3: Critical Evaluation

Although Azure Durable Functions makes meaningful progress, it does not fully realize the architectural vision proposed by Hellerstein et al.

The first unresolved limitation is the data shipping problem. Durable Functions does not fundamentally integrate compute and storage. Application data remains stored in external systems, and functions retrieve it across the network. For large scale analytics or data intensive workloads, this separation continues to introduce latency and cost. The authors specifically advocate for tighter compute storage integration, yet Durable Functions preserves the traditional cloud separation model. As a result, the inefficiencies associated with data movement remain.

The second unresolved limitation is restricted hardware access. The paper emphasizes the importance of supporting specialized hardware such as GPUs for modern workloads. Azure Durable Functions does not provide built in hardware acceleration within the serverless model. Developers must use alternative services for GPU based computation. This indicates that serverless, even in its evolved form, still cannot support certain classes of high performance workloads as envisioned by the authors.

In evaluating whether Durable Functions represents true architectural progress, it is important to distinguish between abstraction and structural change. Durable Functions significantly improves developer experience, workflow reliability, and state management. It addresses practical barriers such as short execution limits and manual orchestration complexity. These improvements align with the authors’ proposals for better stateful support and more flexible execution models.

However, Durable Functions primarily abstracts complexity rather than eliminating the core architectural trade offs. Communication still depends on storage mediation. Compute and storage remain logically separate. Hardware specialization is not integrated into the serverless abstraction. Therefore, while Durable Functions demonstrates evolutionary improvement, it does not fundamentally redefine the serverless execution model.

My verdict is that Azure Durable Functions represents substantial practical progress but not a complete realization of the paper’s forward looking vision. It mitigates several first generation limitations but leaves core structural constraints intact. Serverless computing has matured since 2019, yet the foundational concerns identified by Hellerstein et al. remain relevant in modern implementations.

---

# References

Hellerstein, J. M., Faleiro, J., Gonzalez, J. E., Schleier Smith, J., Sreekanti, V., Tumanov, A., and Wu, C. 2019. *Serverless Computing: One Step Forward, Two Steps Back.* CIDR.  
https://arxiv.org/abs/1812.03651  

Microsoft Learn. Durable Functions documentation.  
https://learn.microsoft.com/azure/azure-functions/durable/  

Microsoft Learn. Orchestrator Functions and State Management.  
https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-code-constraints  

Microsoft Learn. Fan Out Fan In pattern in Durable Functions.  
https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-cloud-backup  

Microsoft Learn. Azure Functions hosting and timeout behavior.  
https://learn.microsoft.com/azure/azure-functions/functions-scale  

---

# AI Disclosure Statement

I used ChatGPT as a writing support tool to help organize the structure of this assignment, refine explanations, and ensure alignment with the required word limits and grading criteria. All analysis, evaluation, and final editing were completed by me, and I verified all technical claims using the cited sources before submission.
