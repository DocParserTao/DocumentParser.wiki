> Scientific Games India - 
***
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
***
> GE-
***
Description - This project caters to the complete Invoice Processing solution using Intelligent OCR(Abbyy) + RPA(UiPath) along with some scripting in C#.
License Type – ABBYY Non-SDK Distributed and UiPath
Accuracy - 80%-85%
Challenges –
* Complex Indian Invoices.
* 60 layouts were created for 70 vendors.
* Invoices had stamps, handwritten data(removed using scripts – if stamp/handwritten data is of different colour)
* Creating a layout of custom invoice(there is no pattern followed – unstructured invoice)
* In case of multi page tables, headers were on alternate pages.
* In case of tables, data of one column being spilled over to the next column.(resolved using repeating groups of ABBYY FlexiLayout)
***
> HCCB-
***
Description – The assessment was completed in HCCB for analysing the existing ABBYY solution, which was created by Deloitte team. 
License Type – ABBYY SDK Local(Standalone) with UiPath
Accuracy – 85%-95%
Challenges – 
* There were total ~250 vendors, out of which layouts were already there for ~130 vendors(created by Deloitte).
* We did analysis of the 130 available layouts.
* 130 layouts were created for 130 vendors, and also ABBYY classifier was used before extraction.
* Barcode couldn’t get captured for few invoices(we used alternate approach of reading the number below Barcode to resolve this issue)
* GST/PAN numbers getting extracted inaccurately(it could be resolved by integrating Vendor Master Database within Abbyy).
* Incorrect date extraction(scripts can be used to resolve this)
***
> OLAM - 
***
Description – This project caters 3 invoice processing solutions using Intelligent OCR(ABBYY FlexiCapture for Invoices) and UiPath. We captured invoice data using Intelligent OCR and then the data was fed into SAP, Citrix 3River and Oracle DB.
License Type – FlexiCapture for Invoices Distributed and UiPath
Accuracy - ~90%
Challenges – 
* Timelines(40 vendors in 2 days)
* Layouts were created for only Indian vendors.
* Shared license
* Only 1 development environment
* Complex invoices.
* Change in the license model from dev(Standalone Non-SDK) to UAT(Distributed Non-SDK) to prod(FlexiCapture for Invoices).
* Extraction of description from table is not correct. The data being pushed to DB is getting corrupted and only few characters of the field is saved in DB.(Increase DB column size).
* Client doesn’t want to put Master data in ABBYY, they want it in excel. Matching invoice data with excel master data is complicated, sometimes it gives incorrect matches.
***
> Flipkart - 
***
Description – This POC was done to assess ABBYY’s capabilities for complex Indian Invoices.
License Type – ABBYY SDK Local(Standalone) with UiPath
Accuracy - ~90%
Challenges – 
* Created 6 Layouts for 6 vendors.
* Complex Indian Invoices.
* Number of fields to be extracted were ~35 from an invoice.
* A lot of handwritten data along with stamps.
* Poor invoice quality causing inaccurate data extraction(ex. – 0 being read as O, comma and dot being interchanged etc)