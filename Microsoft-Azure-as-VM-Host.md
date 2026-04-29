## Status: Accepted

## Context:
The project yovi_en1b requires a stable, scalable environment to host the application and its services. We needed a cloud provider offering solid VM management, good availability, and smooth integration with our existing DevOps tooling. The main alternatives considered were:

AWS (Amazon Web Services): Extensive feature set but a steeper learning curve for billing and permissions management.
Google Cloud Platform (GCP): Strong container support, but less alignment with existing academic subscriptions available to the team.

## Decision:
We chose Microsoft Azure (Azure Virtual Machines) to host our infrastructure. Azure offers seamless integration with GitHub Actions for our CI/CD pipeline, provides "Azure for Students" credits which fit the scope of this academic project, and includes a straightforward web portal for monitoring VM health and resource usage.

## Consequences:
Positive: Streamlined deployment pipeline using Azure-specific GitHub Actions; reliable availability for the application.
Negative: Some risk of vendor lock-in regarding Azure-specific CLI tooling; credit usage must be monitored to avoid unexpected service suspension.
Neutral: Team members need to become familiar with Azure Resource Groups and SSH key management within the Azure portal.