Extraction Engine MetaData/Document MetaData mainly consists of three kinds of attributes:
1. Generic Attributes: General document/batch related attributes
2. Feature Attributes: Attributes which can be used to extract features for the ML engine
3. Derived Attributes: Attributes derived from ML engine output

MetaData at different levels is maintained for each document. As of now, it is assumed that documents can be uploaded in various formats and batches. Each upload is considered as a batch. A typical batch upload can consist of a set of files (zipped files, individual PDF, individual JPEGS etc. clubbed together) uploaded simultaneously. 

The different levels for MeatData are as follows:
1. Global
2. Batch
3. File
4. Invoice
5. Page
6. Region
7. Entity
8. Token

## Global Level:

* timeStamp 
* userId
* userStatus: Uploaded / Processing / Complete / Partial Complete
* internalStatus: Status for internal tracking.

