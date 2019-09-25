There are two ways ABBYY can be integrated with TAPP:
1. Using ABBYY APIs to submit documents and read document results
2. Using shared input and output folders (hot folder setup in ABBYY) to share documents and document results between ABBYY and TAPP

The first approach requires TAPP to create a session to submit a document and keep it alive till the document processing is complete. This may be challenging if TAPP loses hold of the session and was not able to persist the session.

The second approach seems more feasible as there is very minimal API integration with ABBYY. This document provides high level details of how the integration happens in the second approach. 

## ABBYY Setup and Onboarding
As part of migration to TAPP, a new ABBYY instance will need to be installed and setup the projects, document definitions and other configurations.

### Project
Create a new project in the new ABBYY instance. _**Project Id**_ has to be captured and associate it with the tenant in TAPP.

### Document Definitions
If customer has an existing ABBYY instance, export document definitions from existing ABBYY installation and import into new ABBYY instance. Else, document definitions should be created afresh in the new ABBYY instance.

> Q: can we import definitions in bulk or has to be done one at a time?

> Q: do we need to set export format as XML if we want to use hot folder setup?
No. If we go for hot folder and unattended ABBYY setup, export format could be .XML, or .Csv or .Xls. .XML or .CSV if preferred. I will check DB also and see if that's even more convenient. To retrieve document metadata, we are planning to use DB. Myself and Harshita would be exploring this option.

### Hot Folder Setup
Hot folders in ABBYY allows documents to be dropped in a folder and ABBYY will automatically pick them up for processing. A poll interval should be configured to define the frequency of reading the folders for new documents. ABBYY will create one batch per poll interval, i.e all documents added between two polls are processed as one batch.

> Q: can there be one hot folder per project or we can have only one per ABBYY installation? 
Hot folder is set up at a project level. I don't think a hot folder can be set up globally for all projects

> Q: is ABBYY intelligent enough to create a batch only if new documents are added since the last poll?
Basically, it polls at a regular time interval (Which is configurable in ABBYY project setup). At each interval, whatever files it can take up for processing is created as one batch. The files are moved to a different folder the moment it is picked up.

## TAPP Configuration

Following configurations should be done in TAPP for enabling ABBYY integration:

1. Project Id: ABBYY's project id should be associated with the appropriate tenant (customer) in ABBYY. This information is required for making API calls to ABBYY.
2. Hot Folder location: Locations of input and output folders configured in ABBYY. 
3. Poll interval: Polling interval configured in ABBYY. 
4. Number of documents per batch: Maximum number of documents to be submitted per batch. If more documents are submitted to TAPP, TAPP queues the documents and uploads them to hot folder in the next interval.

## Integration

![](https://github.com/DocParserTao/DocumentParser/blob/master/wiki/images/ABBY_integration_sequence_1.png)

> Q: does GetDocuments API return the file name so that we can map ABBYY's document id to document metadata in TAPP using the file name?


### Alternate and Exception flows

[[ To be detailed ]]

1. If ABBYY did not pick up documents at the specified poll interval
2. If batch creation failed in ABBYY and document processing did not start
3. If document processing in ABBYY fails
4. If document processing in ABBYY takes very long time



