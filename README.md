BSC Scope of Work for Northern Trust — WMM Template Management Migration
Executive Summary
According to Noella and the team, BSC’s work for Northern Trust (NT) on WMM is primarily a targeted replatforming and migration effort for the in-scope Template Management microservices.
The target WMM cloud platform and deployment patterns are already established, so this is not expected to be a greenfield redesign. The primary effort will be to understand the existing on-premises applications, migrate them into the established WMM cloud architecture, migrate the associated Oracle database objects and data to Azure SQL, validate integrations, document the environment, and support deployment through Dev, UAT, and Production.

1. Source-System Discovery and Validation
BSC must first determine exactly what is running today and confirm the correct source code for each in-scope service.
Tasks
• Identify the exact on-premises source repositories for all in-scope Template Management microservices.
• Confirm which repositories correspond to the services shown in the current architecture diagrams and documentation.
• Resolve any naming differences between:
Architecture documentation
SDD documentation
Repository names
Actual deployed services
• Compare the documented architecture with the current production implementation.
• Confirm the final list of services that are actually in scope for migration.
Key Outcome
A verified mapping of:
Service → Source Repository → Current Deployment → Target WMM Component

2. Application Code Review
Once the correct repositories are identified, BSC must review each Java microservice and determine what changes are required for WMM.
Tasks

Inspect each in-scope Java/Spring microservice.
Understand the current application structure, configuration, dependencies, libraries, and integrations.
Compare each on-premises service with the cloud-native patterns already being used by WMM.
Confirm that each service can operate within the established Azure Container Apps (ACA) deployment model.
Identify configuration or code changes required for cloud deployment.
Identify deprecated libraries, end-of-life dependencies, or technical risks.
Reuse existing WMM patterns instead of introducing new architecture unnecessarily.
Key Principle
The team should follow the established WMM implementation wherever possible rather than designing a new application or deployment model.

3. Prepare Cloud-Ready Repositories
Each service must be placed into a repository structure compatible with the existing WMM development and deployment model.
Tasks
• Create a separate repository for each microservice where required.
• Mirror the repository structure used by existing WMM cloud services.
• Move or adapt the existing application code into the new structure.
• Configure:
Project structure
Dependencies
Build configuration
Environment configuration
Required libraries
Workflow files
• Verify that each service builds successfully using the expected WMM conventions.
Key Outcome
Each microservice should have a clean, buildable, cloud-ready repository consistent with existing WMM services.

4. CI/CD and Deployment Integration
BSC must integrate migrated services into the deployment framework already established by the WMM team.
Tasks
• Reuse existing GitHub workflows.
• Reuse existing Axel integrations.
• Connect each repository to the established CI/CD process.
• Configure each microservice to deploy into its own Azure Container App.
• Follow existing WMM infrastructure and security patterns.
• Confirm routing and service exposure through components such as:
Azure API Management (APIM)
Application Gateway
Azure Front Door
• Validate environment-specific deployment configurations.
Key Outcome
Every migrated service should be deployable through the same automated deployment process already used by WMM.

5. Database Discovery and Migration
Database migration is a significant parallel workstream.
Jeff is expected to focus heavily on database discovery and migration-related analysis.
Tasks
• Identify the Oracle schemas used by the in-scope services.
• Identify:
Tables
Views
Stored objects
Relationships
Data dependencies
Service-specific database usage
• Review the Flyway schema definitions contained within the service repositories.
• Determine how the Oracle database objects map to the existing Azure SQL architecture used by WMM.
• Migrate required:
Schemas
Tables
Database objects
Application data
• Validate application compatibility with Azure SQL.
• Confirm existing platform expectations for:
Backup
Retention
High availability
Failover
Disaster recovery
Key Outcome
The required Oracle application data and schema components are successfully migrated into the existing WMM Azure SQL model.

6. Integration Analysis and Outlier Identification
Most services are expected to follow the standard migration pattern, but integrations must be validated carefully.
Solace

Preserve the existing use of Solace, because downstream systems depend on it.
Validate the existing connectivity between Azure-hosted WMM services and Solace.
Determine whether any additional configuration or networking work is necessary.
Salesforce / Kafka
The Salesforce/Kafka integration appears to be one of the primary potential outliers.
BSC must:

Understand how the integration currently operates.
Determine whether the existing WMM cloud architecture already supports the required pattern.
Identify additional development, infrastructure, networking, or security work if required.
Key Outcome
Separate services into two categories:
Standard migrations: Services that can follow the established WMM lift-and-shift pattern.
Outliers: Services or integrations requiring additional design or technical discussion.

7. Discovery Documentation
BSC must create consistent documentation describing what was discovered and what will need to change.
The discovery documentation should capture:

Application/service name
Repository
Current architecture
Target architecture
Application technology
Java/Spring versions
Dependencies
Database dependencies
Integration dependencies
Infrastructure dependencies
Security requirements
Configuration requirements
CI/CD requirements
End-of-life concerns
Migration risks
Technical blockers
Open questions
Migration complexity
Identified outliers
Reusable Discovery Template
The team should create a standardized discovery template that can potentially be reused by other BSC teams performing similar Northern Trust migrations.
Copilot
While waiting for Ariad, the team can use Copilot to assist with:

Code navigation
Repository analysis
Code summarization
Dependency identification
Documentation generation
Copilot should accelerate discovery, but findings should still be validated by the engineering team.

8. Break the Work into Jira Stories
The migration should be divided into manageable stories with clear ownership.
Tasks
• Create an initial discovery/migration story for each microservice.
• Assign individual services across the engineering team.
• Track the work on the Phoenix board / Jira structure referenced by Jonathan.
• Add additional stories as deeper discovery identifies:
Database work
Integration work
Infrastructure changes
Code changes
Testing requirements
Additional services
Suggested Story Structure
Each microservice can initially have work covering:

Repository discovery
Code analysis
Dependency analysis
Database analysis
Integration analysis
Cloud-readiness assessment
Migration implementation
Deployment
Validation


9. Access and Team Coordination
BSC will need the appropriate access before deeper discovery and implementation can proceed.
Required Access

GitHub repositories
Azure portal visibility
Appropriate Azure RBAC roles
On-premises PCF access
Oracle database read access, where possible
Existing architecture and SDD documentation
Existing WMM repositories and pipelines
Coordination
BSC should maintain a dedicated team/client communication channel for:

Technical questions
Repository mapping
Architecture clarification
Access requests
Approval requests
Blocker escalation
Noella and Soumya will be important contacts for confirming repository mappings, architecture details, access, and other technical questions.

10. Environment Deployment and Handoff
Following discovery and implementation, BSC will support deployment through the required environments.
Environments

Dev
UAT
Production
Tasks

Deploy migrated services into Dev.
Validate basic functionality and integrations.
Promote and configure services for UAT.
Support Northern Trust during UAT validation.
Resolve defects or migration issues found during testing.
Deploy to Production.
Hand the environments and migrated services over to Northern Trust.
Support the agreed post-handover validation/go-live period.


What Is Already in Place
According to Noella, a significant amount of the target architecture already exists.
The WMM platform already has established patterns for:

Azure Container Apps (ACA)
Azure API Management (APIM)
Application Gateway
Azure Front Door
Key Vault
CyberArk
CI/CD pipelines
GitHub workflows
Failover
High availability
Environment deployment
Security and secrets management
The applications are also already using relatively modern Java/Spring versions.
Because of this, the work should largely be a migration into an established cloud platform, rather than a major application redesign.

Primary BSC Workstreams
The overall effort can be summarized into eight major workstreams:

Application Discovery — Determine the correct services, repositories, architecture, and dependencies.
Code Analysis and Adaptation — Prepare each Java service to run within the existing WMM cloud model.
Repository Preparation — Create or restructure repositories according to established WMM standards.
CI/CD and ACA Deployment — Integrate services into existing GitHub, Axel, and Azure Container Apps deployment patterns.
Database Migration — Move required Oracle schemas and data into the existing Azure SQL architecture.
Integration Validation — Preserve Solace connectivity and investigate Salesforce/Kafka and other outliers.
Documentation and Planning — Document findings, risks, dependencies, and migration requirements.
Environment Deployment and Handoff — Deploy through Dev, UAT, and Production and support NT validation/go-live.


Immediate Next Actions
The team's immediate priorities are:
Priority 1 — Confirm Scope

Confirm the actual source repositories for all in-scope services.
Confirm the final list of microservices included in the migration.
Reconcile repository names with architecture documentation.
Priority 2 — Create and Assign Work

Create one Jira story per microservice.
Assign service ownership across the engineering team.
Track the work through the Phoenix board.
Priority 3 — Begin Discovery

Review application repositories.
Analyze application dependencies and integrations.
Begin database discovery in parallel.
Review Flyway scripts and Oracle dependencies.
Priority 4 — Standardize Documentation

Create the BSC discovery template.
Document findings consistently across every service.
Capture risks, blockers, dependencies, and outliers.
Priority 5 — Resolve Access
Obtain any remaining:

GitHub access
Azure/RBAC access
PCF access
Oracle access
Architecture/documentation access
Priority 6 — Investigate Outliers

Validate Solace connectivity.
Investigate the Salesforce/Kafka integration.
Identify anything that does not fit the standard WMM migration pattern.



Bottom Line
BSC's responsibility is to take the existing Northern Trust Template Management services, understand exactly how they work today, and migrate them into the established WMM Azure cloud architecture.
The target platform is largely ready, which means the majority of the effort should center on:
Source discovery → code analysis → repository preparation → service adaptation → database migration → integration validation → automated deployment → testing → NT handoff and go-live support.
The most important early objective is to establish an accurate understanding of which services and repositories are actually in scope, because that will drive the application, database, integration, Jira, and migration work that follows.
