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




