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


# Configuration of TAPP Settings

It involves the following:
1. Document related settings
2. Data security
3. Throttling
4. Specific app related settings
5. 

# User Management

# Import Master Data

# Certify On-boarding