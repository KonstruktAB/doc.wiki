# Documentation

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

# Example using Qlik Sense Cloud

## Set up connection
Create new connection and choose Azure Storage under File locations.
![](https://user-images.githubusercontent.com/13363915/137593874-e2a033f5-500a-4e84-bf0a-5a5fb3d7e649.png)

![](https://user-images.githubusercontent.com/13363915/137593965-26595f16-4e2a-4115-bb61-e88b84733483.png)

![](https://user-images.githubusercontent.com/13363915/137593967-786da269-dcee-48a6-9855-487d4940e08b.png)

![](https://user-images.githubusercontent.com/13363915/137593970-cdd91a03-d66a-4f43-bdf0-a41847f57d8e.png)

![](https://user-images.githubusercontent.com/13363915/137593974-98a46a66-72ba-4ab7-935d-33717b90ba4e.png)

![](https://user-images.githubusercontent.com/13363915/137593978-a1494855-f919-4024-b1d1-fc76bb01c814.png)

![](https://user-images.githubusercontent.com/13363915/137593983-9a676141-1ed2-4611-b64a-79f2ddd72a1d.png)

