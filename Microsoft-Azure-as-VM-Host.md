
## Status
Accepted

## Context
The project yovi_en1a requires a reliable, scalable environment to host the application and its associated services (likely Docker containers or Node.js instances). We need a cloud provider that offers robust VM management, global availability, and integration with common DevOps tools.

Alternatives
AWS (Amazon Web Services): High feature set but can have a steeper learning curve for billing and permissions.

Google Cloud Platform (GCP): Strong container support, but less alignment with existing academic or enterprise subscriptions.

## Decision
We will use Microsoft Azure (Azure Virtual Machines) to sustain our infrastructure. Azure provides seamless integration with GitHub Actions for CI/CD, offers a "Azure for Students" credits which are ideal for this project's scope, and provides a straightforward web portal for monitoring VM health.

## Consequences
Positive: Simplified deployment pipeline using Azure-specific GitHub Actions; high availability for the application.

Negative: Potential for "vendor lock-in" regarding specific Azure CLI tools; requires monitoring of credit usage to avoid service suspension.

Neutral: Team members must familiarize themselves with Azure Resource Groups and SSH key management within the Azure portal.