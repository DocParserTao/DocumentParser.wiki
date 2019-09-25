## ABBYY Setup and Onboarding
As part of migration to TAPP, a new ABBYY instance will need to be installed and setup the projects, document definitions and other configurations.

### Project
Create a new project in the new ABBYY instance. _**Project Id**_ has to be captured and associate it with the tenant in TAPP.

### Document Definitions
Export document definitions from existing ABBYY installation and import into new ABBYY instance.

> Q: can we import definitions in bulk or has to be done one at a time?

### Hot Folder Setup
Hot folders in ABBYY allows documents to be dropped in a folder and ABBYY will automatically pick them up for processing. A poll interval should be configured to define the frequency of reading the folders for new documents. ABBYY will create one batch per poll interval, i.e all documents added between two polls are processed as one batch.

> Q: should the hot folder setup done once per project or once per ABBYY installation?

> Q: is ABBYY intelligent enough to create a batch only if new documents are added since the last poll?

## TAPP Configuration

1. Project Id configuration
2. Hot Folder location
3. Poll interval
4. Number of documents per batch

## Integration

![](https://github.com/DocParserTao/DocumentParser/blob/master/wiki/images/ABBY_integration_sequence_1.png)

