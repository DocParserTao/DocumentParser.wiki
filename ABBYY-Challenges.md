**Scientific Games India - **
Description - Project caters to the Complete Invoice Processing Solution using UiPath(RPA) + Intelligent OCR (ABBYY). From Intelligent OCR we captured the data of American Invoices which are then fed into the Mainframe ERP solution. 
License Type – ABBYY SDK Local(Standalone) with UiPath
Accuracy – 93%-95%
Challenges –
* Few of the ABBYY features were not supported because of the license type. Unavailable features are – 
1. Batch Processing
2. Splitting invoices from a document
3. Export destination as DB cannot be used directly
* 16 layouts were created for 20 different vendors.
* 3 different licenses were required for – Dev(Standalone ABBYY), UAT(20% additional pages – Standalone SDK), Prod(Standalone SDK) – We got this in the end. Initially, one dev and one prod were there.
* Capturing of dot, comma and 0,O was difficult.(scripts can be used for this)(case of false positive)
* Only one machine restriction was there for dev and prod as the license type used was Standalone.
* Vendors had multiple date formats(ex. – DD/MM/YYYY, MM/DD/YYYY). Identifying date and month in such cases was difficult as 02/03/2019 could be either 03rd February or 2nd March. We created multiple document definitions for each date format to overcome this issue.