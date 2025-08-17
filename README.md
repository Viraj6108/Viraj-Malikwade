# Viraj-Malikwade
Welcome to my GitHub 

About me :
Hey there! I’m Viraj Malikwade 👋, a Java Developer with 3 years of experience in building scalable applications and exploring the world of Microservices, Kafka, and Cloud.
💡 I love solving real-world problems with clean code and designing systems that are not just functional, but secure, resilient, and production-ready.
🌱 Currently leveling up in Event-Driven Microservices, CQRS, Saga Pattern, and Cloud (AWS & Azure).
⚡ I enjoy turning complex business requirements into robust backend systems

Personal Projects 

**Insurance Management System **– Microservices with Kafka
 
This is a production-like insurance management system built using Spring Boot Microservices, Apache Kafka, and Spring Cloud Gateway.
It demonstrates event-driven architecture, JWT authentication, and resilient inter-service communication with Feign clients.

Features
 
✅ API Gateway with JWT Authentication (centralized entry point)
✅ User & Admin Services for user registration and credential validation
✅ Quote Service – creates quotes and produces events on acceptance
✅ Policy Service – consumes quote events, generates policies, and produces policy events
✅ Notification Service – consumes policy events, sends automated emails via JavaMail + SMTP
 
Sends initial policy email with data in the body
 
Sends final email with PDF attachment (policy details) generated using Jasper Reports
 
✅ Event-driven flow powered by Apache Kafka
✅ Resilience4j Circuit Breaker & Retry for fault tolerance
✅ Feign Client integration for inter-service communication
 
🏗️ System Architecture
flowchart LR
    subgraph Gateway[API Gateway]
        A[JWT Authentication] -->|Validate User| B[Admin Service]
    end
    
    C[User Service] -->|Register / Update User| Gateway
    Gateway -->|Pass Request| D[Quote Service]
    
    D -->|Quote Accepted Event| E[Kafka Topic - Quotes]
    E --> F[Policy Service]
    
    F -->|Policy Created Event| G[Kafka Topic - Policies]
    G --> H[Notification Service]
    
    H -->|Email with Policy Data| I[(Business Email)]
    H -->|Final Email + PDF Attachment| I
 
📂 Microservices
 1. Gateway service - https://github.com/Viraj6108/Insurance-Gateway
 2. Quote Service - https://github.com/Viraj6108/Insurance-Quote
 3. Policy Service - https://github.com/Viraj6108/Insurance-PolicyService
 4. Notification Service - https://github.com/Viraj6108/Insurance-Notification
 5. Admin Service - https://github.com/Viraj6108/Insurance-admin
 
⚙️ Tech Stack
Java 17
Spring Boot
Spring Cloud Gateway
Spring Security (JWT)
Apache Kafka
Feign Client
Resilience4j
Jasper Reports (PDF generation)
JavaMail + SMTP (emails) 
MySQL / PostgreSQL
