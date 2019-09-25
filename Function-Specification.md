# Introduction

This document details the list of various functional areas and their key functionalities to be considered for the design of the APIs. Following are the key functional areas:

1. Users
2. Org Management
3. Policies - Data, Infra and Security
4. Configuration - System, App Integrations, Throttling limits, Billing & Extraction Engine
5. Governance - SLA's agreed
6. Master data setup

## Users

Key stakeholders in User management:

1. System Admin - For tenant management
2. Infra Admin - For infra management
3. Clerks - For document processing, verification and correction
4. Analytics Users - to view reports/dashboards
5. Tao users - For finance and billing

Key functionalities:

1. Single sign-on integration
2. User registration and authentication
3. User will have customized spaces
4. User permissions will be dependent on org setup
5. All users need some tech support, for ex: chatbots, tech support etc


> **Design Principle:** The whole point is non user intervention, so the functionality for user management should be minimal
> **Point to think about for later** Communication channel with support team especially in a managed services use case. What if the business finds that the data posted/extracted by managed services team is incorrect, etc., the business users must be able to communicate to the support team OR a bot (FAQ) to respond to

## Tenant/Org Management

Key Stakeholders:

1. Tenant admin
2. Infra management team
3. Process management team
4. Policy management team

Key functionalities:

1. Only configure policies for the tenant

**Infra Management**
1. No of documents that can be processed per day/month
2. Max no of documents that can be processed per day
3. Maximum number of pages per document
4. Number of days to store in runtime storage
5. Configure Document SLA's like max time to be processed
6. Setup upload process
    1. Via signed URL
    2. Secure cli like azure cli
    3. Mailbox
7. Setup isolated data storage per tenant

**Policy Management**
1. Encryption at rest
2. Only API can decrypt the data
3. Encryption keys are located per tenant and can be configured by tenant admin. Multiple encryption keys can be provided
4. Configure rules for the data that can be stored
    1. No financial information to be stored. Should be erased out of the documents
    2. Certain data like phone number/email should be anonymized
5. Configurations like runtime storage keys, ip addresses/urls for integrations etc are also encrypted

**Process Management**
1. Tenant specific emails to be configured for all notifications
2. Configure billing related information

## System/App Integrations

Key functionalities:

1. Single sign-on
2. RPA integration
3. Data exhaust for metrics
4. Integration into tenant document system
5. Telemetry back from the RPA system on the current document status
6. MFA authentication
7. Master Data Setup