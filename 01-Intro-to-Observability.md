## Defining Observability

At its core, **Observability** is the ability to understand the internal state of a complex system by analyzing the external data it produces.

In modern environments (like Kubernetes or Microservices), the "system" is no longer just a server; it is a distributed web of applications, infrastructure nodes, and networking layers. Observability allows you to navigate this complexity by answering:

- **What:** What is the current state? (e.g., "The site is down for 10% of users.")
- **Why:** Why is it happening? (e.g., "The database is timing out due to a locked table.")
- **How:** How can we fix it? (e.g., "Roll back the last deployment or scale the DB cluster.")

---

## The Three Pillars of Observability

**1) Monitoring(Metrics):** **(The "What")**

Metrics provide **_historical data_** regarding **_events_** over time. They allow engineers to track the state of the system across hours, days, or weeks to identify trends or anomalies. involves tracking system metrics like CPU usage, memory usage, and network performance. Provides alerts based on predefined thresholds and conditions

- **_Examples_**: CPU utilization, memory usage, disk I/O, and the count of successful versus failed API calls.
- **_Utility_**: Identifying if a system is over- or under-utilized and recognizing peaks in resource consumption that may cause instability.

**2) Logging(Logs): (The "Why")**

Logs offer granular context about specific events within an application. They are essential for understanding the reasoning behind the state identified by metrics.

- **_Log Types:_** Info, Debug, Error, and Trace logs.
- **_Utility:_** By examining logs at a specific timestamp—identified through metrics—developers can pinpoint which package or module caused a failure or a resource spike.

**3) Tracing(Traces): (The "How")**

Tracing, specifically distributed tracing, follows a single request as it moves through the entire system architecture. It involves tracking the flow of a request or transaction as it moves through different services and components within a system.

- **_Path:_** Tracks a request from the client to the load balancer, through the front end and back end, and finally to the database.
- **_Utility:_** It reveals the duration of each jump (e.g., 5ms from front end to back end) and identifies exactly where a request failed or slowed down, providing a roadmap for troubleshooting.

---

## **Monitoring vs. Observability**

While the terms are often used interchangeably, monitoring is a functional subset of observability.

| **Feature**    | **Monitoring**                                                   | **Observability**                                                                                                       |
| -------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Scope**      | Focuses primarily on **Metrics**.                                | Encompasses **Metrics, Logs, and Traces**.                                                                              |
| **Components** | Metrics + Alerts + Dashboards.                                   | The entire feedback system of the system state.                                                                         |
| **Goal**       | Tracking known failure modes and historical data.                | Providing a comprehensive understanding of "What, Why, and How."                                                        |
| **Alerts**     | Sends notifications when something goes wrong                    | Correlates events and anomalies to identify root causes                                                                 |
| **Example**    | If a server's CPU usage goes above 90%, monitoring will alert us | If a website is slow, observability helps us trace the user's request through different services to find the bottleneck |
| **Insight**    | Identifies potential issues before they become critical          | Helps diagnose issues and understand system behavior                                                                    |

---

## **Business Value and SRE Principles**

Observability is a prerequisite for Site Reliability Engineering (SRE) and is vital for maintaining customer trust through **Service Level Agreements (SLAs)**.

**Service Level Objectives (SLOs)**

> Organizations use observability to ensure they meet the "promises" made to customers.

**SLO's** are your internal targets (e.g., "99.9% of requests must succeed"). Observability tells you exactly how close you are to failing that goal.

**_Examples of SLOs include:_**

- **_Availability:_** The platform will be available 99.9% of the time.
- **_Latency:_** 9,995 out of 10,000 requests will respond within 30ms with a 200 HTTP status code.

**Error Budgets:** If your SLO is 99.9%, you have a 0.1% "budget" for downtime. Observability helps you decide if you can afford to deploy a risky new feature or if you must focus on stability.

**The Feedback Loop**

Observability provides a continuous feedback system. It transforms "guessing" into "knowing," allowing teams to resolve incidents before they violate a **Service Level Agreement (SLA)** with the customer.  
**_Example:_** If a system begins to drift toward failing an SLO—such as an error rate increasing from one to three requests—observability tools alert developers to act before the "error budget" is exhausted and the SLA is violated.

---

## **Roles and Responsibilities**

Implementation is a shared responsibility across the lifecycle of an application.

**Responsibilities**

- **Developers (Instrumentation):** They write the code using libraries (like **OpenTelemetry**) to ensure the app emits the right logs and traces.
- **DevOps/SRE (Implementation):** They build the "plumbing"—installing **Prometheus** for metrics, **ELK/EFK** for logs, and **Jaeger** for traces—and creating the dashboards.

**The Toolbelt**

- **Metrics/Monitoring:** Prometheus, Grafana, Zabbix, Datadog.
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana), Splunk, Graylog.
- **Tracing:** Jaeger, Zipkin, Honeycomb.
- **Full-Stack (SaaS):** New Relic, Dynatrace, Datadog.

---

## **Does Observability Cover Monitoring?**

- Yes!! Monitoring is subset of Observability
- Observability is a broader concept that includes monitoring as one of its components.
- Monitoring focuses on tracking specific metrics and alerting on predefined conditions
- Observability provides a comprehensive understanding of the system by collecting and analyzing a wider range of data, including **logs, metrics, and traces**.

## **What Can Be Monitored?**

- Infrastructure: CPU usage, memory usage, disk I/O, network traffic.
- Applications: Response times, error rates, throughput.
- Databases: Query performance, connection pool usage, transaction rates.
- Network: Latency, packet loss, bandwidth usage.
- Security: Unauthorized access attempts, vulnerability scans, firewall logs.

## **What Can Be Observed?**

- Logs: Detailed records of events and transactions within the system.
- Metrics: Quantitative data points like CPU load, memory consumption, and request counts.
- Traces: Data that shows the flow of requests through various services and components.

## **Observing on Bare-Metal Servers vs. Observing Kubernetes**

### Bare - Metal Servers

- **Simplicity:** Fewer layers between the OS and the app.
- **Direct Access:** Easier to pull hardware-level metrics and persistent logs.
- **Static:** IP addresses and hostnames rarely change, making data correlation straightforward.

### **Kubernetes (Cloud-Native)**

- **Complexity:** Highly distributed and ephemeral. Containers may only live for minutes.
- **Dynamic Scaling:** Requires tools that can handle **High Cardinality** (tracking thousands of unique Pod IDs).
- **Abstraction:** Networking and storage are virtualized, requiring specialized sidecars (like Envoy) to capture traffic data.

### Summary

Observability is a critical framework for understanding the internal state of complex systems—comprising applications, infrastructure, and networking—by analyzing external outputs. It moves beyond traditional monitoring by answering not just what is happening, but why it is happening and how to remediate issues.
