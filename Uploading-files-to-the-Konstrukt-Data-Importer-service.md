# Uploading files to the Konstrukt Data Importer service

It's possible to import data to Konstrukt by uploading files to a specific Azure blob storage container.  

The URL is on the form:  
`https://konstruktdataimporter.blob.core.windows.net/konstruktdataimporter/<config_key>.<extension>?<access_token>`  

where
- `config_key` is the key of the import configuration for the specific valuetype or dimension
- `extension` is the file extension (`.csv`, `.tsv` or `.xlsx`)
- `access_token` is the SAS token created in the Konstrukt integration admin page
- Note also that both the account name and container name is `konstruktdataimporter`

Some tools and applications have built-in support for uploading to storage containers, otherwise the easiest way to upload a file is to do an `HTTP PUT` to the URL with the `x-ms-blob-type` header set to `BlockBlob` and the file content as the request body.

In addition to this Microsoft provides various SDKs (JavaScript, Python, C# and more) that can be used to upload file.

## File formats
### Valuetypes
Valuetype files should contain one column per dimension (as identified by the dimension ID or name) and one column for the value. CSV files use `;` to separate values and TSV files use tab characters.

Example:  
```
Period;Sales
202401;10.0
202402;12.2
202403;12.9
```

### Dimensions
Dimension files should contain one column for Code and optionally columns for Name and dimension properties (as identified by ID, code or name).
A property will not be updated if it's omitted from the file (but will be cleared if a cell is left empty).

Example:  
```
Code;Name;Is active?
202401;Jan 2024;0
202402;Feb 2024;0
202403;Mar 2024;1
```

### Dimension properties
Dimension property files are similar to dimension files but are expected to only contain columns for Code and Name.

## Examples
If your access token is `sv=2022-11-02&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2024-10-06T11:29:18Z&st=2024-10-05T03:29:18Z&spr=https&sig=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx%3D` and the import config key is `bc54026cf90f94194240337294d221ff`, then the full URL will be:  

https://konstruktdataimporter.blob.core.windows.net/konstruktdataimporter/bc54026cf90f94194240337294d221ff.csv?sv=2022-11-02&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2024-10-06T11:29:18Z&st=2024-10-05T03:29:18Z&spr=https&sig=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx%3D  
(assuming a `.csv` file)

### cURL
```
curl -H "x-ms-blob-type: BlockBlob" --upload-file path/to/file.csv --url "https://konstruktdataimporter.blob.core.windows.net/konstruktdataimporter/bc54026cf90f94194240337294d221ff.csv?sv=2022-11-02&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2024-10-06T11:29:18Z&st=2024-10-05T03:29:18Z&spr=https&sig=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx%3D"
```

### PowerShell
```
Invoke-WebRequest -Uri "https://konstruktdataimporter.blob.core.windows.net/konstruktdataimporter/bc54026cf90f94194240337294d221ff.csv?sv=2022-11-02&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2024-10-06T11:29:18Z&st=2024-10-05T03:29:18Z&spr=https&sig=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx%3D" `
  -Method PUT `
  -Headers @{
      "x-ms-blob-type" = "BlockBlob"
      "Content-Type" = "application/octet-stream" 
  } `
  -InFile "path/to/file.csv" 
```

### Python
```
# Requires: pip install azure-storage-blob
from azure.storage.blob import BlobServiceClient

def upload_konstrukt_import_file(sas_token, file_path, config_key):
    """
    Uploads a file to the Konstrukt data importer storage container.

    Args:
        sas_token (str): The token used for authentication.
        file_path (str): The path to the file to upload (.csv or .xslx).
        config_key (str): The key of the import configuration to use.
    """
    extension = file_path.split(".")[-1]
    file_name = f"{config_key}.{extension}"

    blob_service_client = BlobServiceClient(account_url="https://konstruktdataimporter.blob.core.windows.net", credential=sas_token)

    # Get a reference to the container
    container_client = blob_service_client.get_container_client("konstruktdataimporter")

    # Upload the file
    with open(file_path, "rb") as data:
        container_client.upload_blob(name=file_name, data=data)

    print(f"File '{file_name}' uploaded to Konstrukt successfully!")


# Usage:
sas_token = "<your token, created in the Konstrukt integration admin page>"
file_path = "pat/to/file.csv"
config_key = "<entity config key, copied from the valuetype or dimension editor>"

upload_konstrukt_import_file(sas_token, file_path, config_key)
```

## Comparison to using the REST API
Files can also be uploaded using the `/api/v1/import/{key}` API endpoint. See documentation at: `https://<tenant>.konstrukt.net/api/documentation`.

There are some noteworthy differences in behavior between the API endpoint and the storage area however:
* **File Handling:** Files uploaded to the storage area are archived and stored for future reference. Archived files can be downloaded until their corresponding log entries are deleted (which happens automatically as only a number of log entries are stored for each import configuration).
* **Processing:** Files can be uploaded to the storage inbox in parallel and will be processed in the background. Results are emailed to designated users and logged for later reference. The API, on the other hand, processes requests immediately and returns the outcome within the same call.
* **Authentication:** The Azure URL simplifies authentication by using SAS tokens embedded in the upload URL. Requests to the API, on the other hand, must be authorized using an API key.

In essence, the storage service is ideal for bulk uploads and asynchronous processing, while the API is better suited for real-time integration and immediate feedback.