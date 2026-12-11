
# Harvest Share - Sprint 2

## Sprint Overview

- **Sprint:** HS Sprint 2
- **Start Date:** December 7, 2026
- **End Date:** December 11, 2026

### Sprint Goal

Complete the core Harvest Share business flows, including food matching, pickup, delivery, and notifications, and deploy a secure, resilient, and fully integrated system on Kubernetes.

## Team Responsibilities

| Team Member | Responsibilities |
| --- | --- |
| Heer Soni | Sprint planning, Jira management, service contracts, architecture documentation, Kubernetes shared platform, and Reporting Service |
| Christian Moll | Delivery Service, driver assignment, delivery tracking, and Notification Service |
| Antonio Lee | Matching Service, food bank eligibility, and signature challenge |
| Leonardo | Edge Service, CSRF protection, Kustomize, Tilt, and system integration |
| Chris Duncan| Donation Service, shelter acceptance, synchronous communication, resilience, and CI |

## Sprint Review

During Sprint 2, we focused on expanding the functionality developed during Sprint 1 and moving our system from Docker Compose to Kubernetes.

The team worked on the following features:

- Food donation creation and management.
- Matching food donations with eligible shelters.
- Shelter acceptance of donations.
- Driver assignment and delivery tracking.
- Asynchronous notifications using RabbitMQ.
- Monthly donation reports for restaurants.
- Authentication and authorization using Keycloak.
- Synchronous communication with timeout and failure handling.
- Kubernetes deployment of the shared platform and application services.
- Updated service contracts and architecture documentation.

The shared platform was deployed on Minikube, including PostgreSQL, Redis, RabbitMQ, and Keycloak.

Reporting Service was developed and deployed on Kubernetes with authentication, input validation, monthly report generation, synchronous communication, circuit breaker protection, and health probes.

All Sprint 2 Jira stories were moved to Done by December 11, 2026.

### Supporting Documentation

- [Demo Instructions](demo.md)
- [System Architecture](architecture.md)
- [Service Contracts](contracts.md)
- [Kubernetes Demonstrations](kubernetes.md)

## Sprint Retrospective

**Planned Duration:** 30 minutes

### Heer

**What went well?**

We had a clearer understanding of the project compared to Sprint 1. We were able to update our architecture and service contracts and deploy the shared platform on Kubernetes. I was also able to develop and test Reporting Service independently.

**What did not go well?**

Some requirements changed during the sprint, which required additional updates to the architecture and service contracts. Testing communication between services was also difficult when other services were still being developed.

**What should we change in future projects?**

We should finalize service contracts earlier, communicate changes regularly, and begin integration testing as early as possible.

### Christian

**What went well?**

Having clearly assigned responsibilities helped us focus on our individual services. RabbitMQ also helped simplify asynchronous communication between services.

**What did not go well?**

Coordinating event formats and dependencies between services took additional time.

**What should we change in future projects?**

We should agree on event contracts earlier and regularly test communication between services.

### Antonio

**What went well?**

The team had a better understanding of the project requirements, and having individual responsibilities helped us focus on our assigned tasks.

**What did not go well?**

Balancing the business functionality with the additional technical requirements was challenging within the short sprint.

**What should we change in future projects?**

We should prioritize the main business workflows and leave more time for testing and integration.

### Leonardo

**What went well?**

The shared deployment structure helped organize the services. Having a central Edge Service also helped manage communication between the client and backend services.

**What did not go well?**

Integrating multiple services required additional coordination, especially when endpoints and configurations changed.

**What should we change in future projects?**

We should integrate services throughout the sprint instead of leaving most integration work until the end.

### Chris Duncan

**What went well?**

The team had a clearer understanding of the donation workflow and how the different services needed to communicate.

**What did not go well?**

Changes to requirements and service dependencies made some implementation and testing tasks more time-consuming than expected.

**What should we change in future projects?**

We should communicate changes earlier and regularly test the complete workflow instead of only testing individual services.

## Review of Sprint 1 Retrospective Action Items

During Sprint 1, we identified communication, task assignment, and earlier integration testing as areas for improvement.

### 1. Improve Communication and Task Assignment

This improvement helped because team members had clearer responsibilities and individual Jira stories. We also discussed the system architecture as a team and updated our service contracts based on the revised requirements.

However, communication between dependent services could still be improved.

### 2. Begin Integration Testing Earlier and Review Pull Requests Regularly

Using separate branches and pull requests helped organize our changes and allowed team members to review each other's work.

Although individual services were developed and tested throughout the sprint, some integration testing depended on other services being completed.

Overall, the changes from Sprint 1 helped improve organization and collaboration, but earlier integration testing remains an area for improvement.

## Three Lessons Learned

### 1. Define Service Contracts Early

Having clear API endpoints, event formats, and service responsibilities before implementation reduces confusion and makes integration easier.

### 2. Test Services Together Throughout Development

Individual unit tests are important, but they do not guarantee that the entire system works correctly. Earlier integration testing helps identify communication, authentication, and configuration issues.

### 3. Prioritize Core Functionality and Plan Realistically

Completing the main business workflows and technical requirements should take priority over additional features. Sprint planning should account for implementation, dependencies, testing, documentation, and deployment.

## Sprint Burndown Chart


<img width="1253" height="563" alt="chart" src="https://github.com/user-attachments/assets/81afada9-fe1b-4fae-921f-ca0879732021" />


The sprint began with 65 story points. Additional stories were added during the sprint to reflect changes in the system architecture and business requirements, including shelter acceptance, driver assignment, and monthly donation reporting.

Although progress was uneven throughout the sprint, the remaining story points reached zero on December 11, 2026, before the sprint deadline.

The chart also shows that a significant amount of work was marked as completed toward the end of the sprint. In future projects, we should aim to complete and update tasks more consistently throughout the sprint.

## Final Sprint Results

| Metric | Result |
| --- | --- |
| Initial planned story points | 65 |
| Remaining story points | 0 |
| Sprint start date | December 7, 2026 |
| Sprint end date | December 11, 2026 |
| Jira story status | All moved to Done |

## Unfinished Work

No remaining story points were recorded in the Sprint 2 burndown chart. All Sprint 2 Jira stories were moved to Done.


## Project Conclusion

Throughout both sprints, we gained experience developing a distributed application using microservices, synchronous and asynchronous communication, authentication, containerization, and Kubernetes.

We also learned how to manage a software development project using Jira, GitHub, sprint planning, service contracts, and pull requests.

The project helped us understand the importance of communication, clear service responsibilities, early integration testing, and handling failures in distributed systems.
