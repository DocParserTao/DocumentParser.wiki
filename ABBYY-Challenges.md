# > Scientific Games India - 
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
* 3 different licenses were required for – Development(Standalone ABBYY), UAT(20% additional pages – Standalone SDK), Prod(Standalone SDK) – We got this in the end. Initially, one development and one prod were there.
* Capturing of dot, comma and 0,O was difficult.(scripts can be used for this)(case of false positive)
* Only one machine restriction was there for development and prod as the license type used was Standalone.
* Vendors had multiple date formats(ex. – DD/MM/YYYY, MM/DD/YYYY). Identifying date and month in such cases was difficult as 02/03/2019 could be either 03rd February or 2nd March. We created multiple document definitions for each date format to overcome this issue.
***
# > GE-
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
# > HCCB-
***
Description – The assessment was completed in HCCB for analysing the existing ABBYY solution, which was created by Deloitte team. 
License Type – ABBYY SDK Local(Standalone) with UiPath
Accuracy – 85%-95%
Challenges – 
* There were total ~250 vendors, out of which layouts were already there for ~130 vendors(created by Deloitte).
* We did analysis of the 130 available layouts.
* 130 layouts were created for 130 vendors, and also ABBYY classifier was used before extraction.
* Bar code couldn’t get captured for few invoices(we used alternate approach of reading the number below Barcode to resolve this issue)
* GST/PAN numbers getting extracted inaccurately(it could be resolved by integrating Vendor Master Database within Abbyy).
* Incorrect date extraction(scripts can be used to resolve this)
***
# > OLAM - 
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
* Change in the license model from development(Standalone Non-SDK) to UAT(Distributed Non-SDK) to prod(FlexiCapture for Invoices).
* Extraction of description from table is not correct. The data being pushed to DB is getting corrupted and only few characters of the field is saved in DB.(Increase DB column size).
* Client doesn’t want to put Master data in ABBYY, they want it in excel. Matching invoice data with excel master data is complicated, sometimes it gives incorrect matches.
***
# > Flipkart - 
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



***
# Template Issues - 

***

1. Incorrect Extraction – data getting extracted from incorrect location.

Recommended Approach – Using relations in FlexiLayout will resolve this issue.

2. Multiple Instances of a single field – Multiple instances of a field being captured and extracted

Recommended Approach – Always make sure to have single hypothesis tree in FlexiLayout.

3. Multi Templates in a single FlexiLayout Project – If a single FlexiLayout project is used for multiple templates, fields to be extracted should be common for all.

Recommended Approach – Use single Blocks for all the fields as well as table columns, mark the fields optional if they are not present for any vendor. This would help to get output in similar format for all vendors.

4. Creating one template for more than one vendor – When one template is being used for more than one vendor, extraction might not be accurate for all the fields.

Recommended Approach – When using one template for more than a vendor, always choose the vendors which have similar patterns. Also, if a field in FlexiLayout is unable to satisfy the requirement for all vendors, create a group element and have separate fields inside group.

5. Using table for multiple columns – Table being used for more than one vendor.

Recommended Approach – When creating table block, give a union of the fields available for all vendors. In table element, only use the columns present for that particular vendor, mark all the remaining columns as disabled.

6. Data of one column spilling over to the next column in table – Data of one column of table is getting spilled over to the next column.

Recommended Approach – Using Repeating groups in FlexiLayout will resolve this.

7. Missing table header – When table headers are not present.

Recommended Approach – Use any other field as header or if nothing could be found, create elements containing space and use them as header.

8. Data extraction for one field being uncertain

Recommended Approach

9. Table not getting captured in case of Field Extraction Training

Recommended Approach

10. If table footer is on the last page, few rows are not getting captured

Recommended Approach – When specifying column header properties, always try to use keyword instead of providing search elements.

11. Table columns are there beyond Footer

Recommended Approach – Try to look for any other footer which appears always below table.

12. Date Format – Date format being different for different vendors.

Recommended Approach – Extract date as text block in FlexiLayout and create different Document Definitions for date formats which do not have similar pattern.

13. Paragraphs with line breaks – Paragraphs having line breaks in between of text.

Recommended Approach – Forcefully create region and increase minimum number of lines expected in paragraph properties.

14. Uncertain Table Headers – missing table headers in some pages.

Recommended Approach – Make headers as optional in table element properties.

15. Multiple patterns of single vendor 

Recommended Approach – Create different layouts for different patterns.