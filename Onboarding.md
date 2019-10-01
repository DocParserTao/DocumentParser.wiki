On-boarding of a Tenant/Client involves the following major steps:

1. Migration of ABBYY projects/templates
2. Configuration of TAPP settings
3. User Management
4. Import master data e.g. Product Catalog, Vendor master data
5. Certify on-boarding
6. RPA and other integrations

# Migration of ABBYY Projects/Templates

## ABBYY setup

Projects and templates have to be migrated from client environment. Project and template settings have to be customized to define an unattended workflow in ABBYY, which will take the process from a dedicated folder, extract structured info based on templates, export the results, which can be used for verification

The above steps in ABBYY will be done without manual intervention. A max time limit for processing can be configured in ABBYY for this entire workflow. It also uses "Hot Folder", which is polled at regular intervals (configured) for incoming files

Following settings should be done in ABBYY projects and templates to set the Unattended workflow

### Project settings

1. A project should be uploaded to server (ABBYY app server). ** Note: ** This option is available only on Distributed and Distributed SDK versions. If the project is not uploaded to server, APIs cannot be used
2. All templates should be created and kept in one server, where processing server is configured
3. "Skip verification and data verification if percentage of characters need verification is equal or less than" should be set to 100% for verification to be skipped. This is also done at Project setup
4. Processing stage should be selected as "Unattended" at Project setup (Workflow)
5. At a project level, Import profile has to be set up.
6. Import profile is where the Hot Folder will be set up. Hot folder path (absolute or UNC path) can be given
7. Poll interval will be defined here

### Template level setting

1. At a document definition level, "Export Settings" has to be set. Export file format should be .XML, .CSV or .XLS.
2. Options like DB, Sharepoint should not be selected.
3. Information like extraction error, suspicious symbols, etc., must be selected explicitly for XML export.
4. The export profile must be marked as "Critical" for ABBYY to process for every files
5. Export path in export settings should be a shared n/w path.
6. Export condition should be set to "Errors are irrelevant". This will ensure all documents are exported regardless of extraction errors
7. Export file/folder creation has four options. Option to create folder for each batch with the batch name should be selected.
8. Exported filename should be same as source filename. This option is also available in the Export setting.

Following should be done on the server not in ABBYY

### Server settings

1. Three folders for a. Input ("Hot Folder"), b. Errors and c. Export will be created
2. If project is uploaded to server, then the folders should be a network/shared path
3. Full control permissions on the ABBYY user should be provided on the folders.

# Configuration of TAPP settings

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
5. Max time to process a single document
6. Max number of documents in a single batch (or folder or a zip file)
7. Setup upload process
    1. Via signed URL
    2. Secure client (e.g. Azure Client)
    3. Mailbox (Recommended)
8. Isolated data storage settings - URL of the root folder?

**Policy Management**
1. Encryption key for runtime storage (Private) - This is to encrypt data at rest
2. Financial information can be stored OR erased OR anonymized
3. Fields to be extracted
3. Fields to be erased
4. Fields to be anonymized

**Process Management**
1. Email IDs for notification for batch extraction failure
2. Email IDs for notification for throttling limit exceeded
3. Email IDs for notification for exceeding max number of pages, per day document limit
4. Maximum no of API calls in a day, month
5. Cost of processing per page

# User Management

**Note** In a managed services instance, client users would be added only to view dashboards and billing information. Internal users will do the processing

## Functional Groups
Following are the functional groups to which users will have access to:
1. Document Upload
2. Document Processing
3. Document Verification
4. Post Processing Function
5. Reports and Dashboards
6. Configurations and Settings
7. Billing and Support related information

## Roles
Following are the roles that will have access to various functions mentioned above:
1. System Admin
2. Processing Clerk
   1. Document Upload
   2. Document Processing
   3. Document Verification
   4. Post Processing Function
3. Configuration Manager
   1. Configurations and Settings
4. Analytics User
   1. Reports and Dashboards
5. Finance Control
   1. Billing and Support related information

**Note** Custom roles can be added based on client request.

## Users
1. Users may not be added in the application. Instead, enterprise will map the role of their internal users in their AD and the role will be passed for authorization
2. Authentication will be done by enterprise's single sign on system.

# Master Data Setup

Master data setup will be of the following types:

1. Application master data - This will be setup within the application and will be used only in our application. Some of the master data are:
    1. User Roles
    2. Application Functional Groups
2. Enterprise master data - This will be data maintained by the enterprise in a single source of truth. Examples are vendor names, vendor address, product catalogue, etc.,
3. Global Reference data - This will be data like a. addresses/postal codes of a country, b. First name and Last names in a country, c. Postal Code to Lat/Lon coordinates mapping, Country/State/Province codes etc.,  ** Note ** This data need to be purchased from data providers, only if required. Having such external addresses could improve extraction accuracy. But lot of enterprises might have already subscribed and can be used as part of enterprise master data

# Certify On-boarding

On-boarding process must be documented well.
Following documents are required for certifying that on-boarding is complete:

1. TAPP settings checklist
2. Test automation scripts
3. Manual test cases
4. Test results

These documents must be signed off before certifying that on-boarding is completed


