# Documentation
**Note:** In future versions of Konstrukt this configuration is done inside your tenant and SAS tokens will be the only supported way to authenticate (i.e. there will not be any need to set up a separate Azure AD account). See the [Uploading files to the Konstrukt Data Importer service](https://github.com/KonstruktAB/doc/wiki/Uploading-files-to-the-Konstrukt-Data-Importer-service) documentation page for more details.

## Introduction
The Konstrukt Data Importer Service (KDIS) allows for easy import of data to Konstrukt, by simply storing a blob (ie file) to an Azure Storage Account. This can for example be done from Qlik Sense Cloud, which is shown in example below.

## Credentials
Login credentials (Azure AD) will be provided by Konstrukt Customer Success (support@konstrukt.se). These are Azure AD credentials and should be kdi_SOMETHING@konstrukt.se and a provided password.

## Configuring files
All files that will be uploaded must first be configured at dataimporter.konstrukt.net. Files can be of three types; ValueType - plan or reference data, Dimensions or Dimension Property. 
Click the (i) icon in the Import files app for more information on import parameters. 

## Connecting to Azure Storage
Storage blob container path: https://konstruktdataimporter.blob.core.windows.net/konstruktdataimporter/
Authenticate using Access key. This can be retrieved using above credentials.

## File name and format
The files that can be saved should be in one of the following formats.
csv - semicolon (;) delimited
txt - tab delimited
xls/xlsx - ordinary Excel files

Encoding will be detected in most cases, but UTF8 is the way to go if you want to be safe.

Files should be named ONLY with the GUID received in dataimporter.konstrukt.net. Eg 817bd92e-1b81-4475-92a4-a9471449d41d.csv

Once files are imported, they are deleted from the blob container. If troubleshooting is needed, contact Konstrukt Support and they can access imported files for a short while. Old files are purged.

## File content and column names
All files should be flat files, ie straight tables with first row containing column headers. The following headers are allowed.

### ValueType files
DimensionIds - These should match the specified DimensionIds in the target tenant, eg Period, Account, CostCenter.
DecimalValue - In format ####.## (ie no thousand separator and . for decimals)
StringValue - Ordinary strings
DateValue - In format "YYYY-MM-DD HH:MM:DD" (24 hours).

### Dimension files
DimValueNo - This column should contain Code/Number/Id for the dimension value.
DimValueName - This column should contain the dimension value name/description.
Dimension properties - Any number of dimension property columns can be added. These should be named exactly as the dimension property in the relevant dimension. 

### Dimension Property files
DimTagNo - This column contains the Code for the property value.
DimTagName - This column contains the name for the property value.

# Example using Qlik Sense Cloud

## Set up connection
Create new connection and choose Azure Storage under File locations. In the create new connections dialogue, fill in the path from above and click Authenticate to retrieve access key.
![](https://user-images.githubusercontent.com/13363915/137593874-e2a033f5-500a-4e84-bf0a-5a5fb3d7e649.png)

Log in using your credentials and approve Qlik.
![](https://user-images.githubusercontent.com/13363915/137593965-26595f16-4e2a-4115-bb61-e88b84733483.png)

You should now receive an authentication code. Copy to clipboard. 
![](https://user-images.githubusercontent.com/13363915/137593967-786da269-dcee-48a6-9855-487d4940e08b.png)

Paste and click Verify.
![](https://user-images.githubusercontent.com/13363915/137593970-cdd91a03-d66a-4f43-bdf0-a41847f57d8e.png)

You should now be authenticated and be able to test the connection.
![](https://user-images.githubusercontent.com/13363915/137593974-98a46a66-72ba-4ab7-935d-33717b90ba4e.png)

To import data to Konstrukt, store a table with the relevant column names (see above) to a file with the name given from dataimporter.konstrukt.net. Make sure the file is semicolon (;) delimited and named .csv or tab delimited and named .txt. 
![](https://user-images.githubusercontent.com/13363915/137593983-9a676141-1ed2-4611-b64a-79f2ddd72a1d.png)

