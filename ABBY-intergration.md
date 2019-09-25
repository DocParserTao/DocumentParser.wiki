## ABBYY Setup and Onboarding
As part of migration to TAPP, a new ABBYY instance will need to be installed and setup the projects, document definitions and other configurations.

### Project
Create a new project in the new ABBYY instance. _**Project Id**_ has to be captured and associate it with the tenant in TAPP.

### Document Definitions
Export document definitions from existing ABBYY installation and import into new ABBYY instance.

> Q: can we import definitions in bulk or has to be done one at a time?

### Hot Folder Setup
Hot folders in ABBYY allows documents to be dropped in a folder and ABBYY will automatically pick them up for processing. A poll interval should be configured to define the frequency of reading the folders for new documents. ABBYY will create one batch per poll interval, i.e all documents added between two polls are processed as one batch.

> Q: can there be one hot folder per project or we can have only one per ABBYY installation? 

> Q: is ABBYY intelligent enough to create a batch only if new documents are added since the last poll?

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



