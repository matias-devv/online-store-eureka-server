# 🧭 Eureka Server – Online Store

## Overview

This repository contains the **Eureka Server** for the **online-store** microservices ecosystem.

Eureka Server acts as the **central Service Discovery authority**, enabling microservices to register themselves and discover other services dynamically at runtime. It is a foundational infrastructure component that supports scalability, resilience, and loose coupling across the system.

The implementation is intentionally minimal and aligned with **traditional, proven microservice architectures**, prioritizing correctness, clarity, and architectural discipline over unnecessary complexity.

---

<br>

## 🎯 Responsibilities


The Eureka Server is responsible for:


- Acting as the **single Service Discovery server** for the entire ecosystem  

- Maintaining a registry of all running microservices  

- Allowing services to dynamically discover each other by logical name  

- Supporting client-side load balancing through service discovery  

- Providing a centralized view of system topology (via dashboard)  

**Important:**


- Eureka Server **does not consume any other microservice**

- It is a **pure infrastructure component**

- It is never part of the business flow

---

<br>

## 🧭 Architecture Positioning


```
Client
  ↓
API Gateway
  ↓
Eureka Service Discovery
  ↓
Business Microservices
```

- All microservices register with Eureka at startup

- The API Gateway uses Eureka to resolve service instances

- Some services (e.g. Products, Shopping Carts) apply client-side load balancing

- Eureka itself remains passive and authoritative

This setup follows **long-standing enterprise microservices patterns**.

---

<br>

## 🧩 How Service Discovery Is Used

- Microservices register themselves in Eureka

- The registry is used for:

   - API Gateway dynamic routing

  - Client-side discovery in selected services

- No hardcoded service URLs are required

- Service topology can change without impacting clients

This enables flexibility while keeping infrastructure concerns centralized.

---

<br>

## ⚙️ Configuration


### application.properties


```properties
spring.application.name=eureka-server
server.port=8761

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
eureka.instance.lease-renewal-interval-in-seconds=0
```


**Design decisions:**

- `register-with-eureka=false`  

   → Eureka Server does not act as a client of itself

- `fetch-registry=false`  

  → Registry is authoritative and server-only

- `lease-renewal-interval-in-seconds=0`  

  → Simplified configuration replicated intentionally for learning and clarity

---

<br>

## 🚀 Application Bootstrap


```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaApplication {

    public static void main(String[] args) {
        SpringApplication.run(EurekaApplication.class, args);
    }
}
```


**Enabled features:**

- `@EnableEurekaServer`: activates Eureka Server functionality

- No additional layers, filters, or customization

The server is intentionally kept clean and transparent.

---

<br>

## 🌐 Eureka Dashboard


- Available at:  

  **http://localhost:8761**


- Intended usage:

   - Internal development

  - Service registration monitoring

  - Infrastructure visibility


**Important:**

- The dashboard is **never intended for clients**

- It should **not be publicly exposed** in production environments

---

<br>

## 🚫 What This Service Does NOT Do

To keep the service focused and correct, the following concerns are intentionally out of scope:

- ❌ Load balancing logic

- ❌ Business orchestration

- ❌ Security or authentication

- ❌ Clustering or high availability

- ❌ Metadata customization

- ❌ Cross-region replication

Those capabilities are either handled elsewhere or planned for future iterations.

---

<br>

## 🔐 Security Considerations

**Current state:**

- No authentication

- No authorization

- No encryption

**Rationale:**

This project focuses on:

- Architectural correctness

- Clear separation of responsibilities

- Learning-oriented but production-aligned design

**Security hardening is planned** for future iterations once the ecosystem evolves.

---

<br>

## 🧠 What This Project Demonstrates

- Correct implementation of a Service Discovery server

- Clear separation between infrastructure and business logic

- How Eureka fits into a real microservices architecture

- When minimalism is the right architectural decision

- Infrastructure-first thinking

Although simple, this service is **foundational** for the entire system.

---

<br>

## 🚀 Future Improvements

Potential enhancements include:

- Eureka clustering and high availability

- Security integration

- Metadata-based routing

- Health-based instance filtering

- Exploration of alternative discovery solutions (e.g. Consul)

These were intentionally excluded to keep the scope controlled.

---

## 📌 Status

✔ Stable  

✔ Infrastructure-ready  

✔ Learning-oriented but architecturally correct  

---


## Author

**Matias**  
Backend Java Developer  

---

<br>

### 🧱 Final Positioning

> Eureka Server is a silent but critical backbone of the system.  

> It does not execute business logic, yet enables everything else to scale, evolve, and remain loosely coupled.
