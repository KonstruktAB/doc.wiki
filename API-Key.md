## Important!
The API Key feature was never fully completed (other features prioritized), but I highly recommend reafctoring to include the following as per the [older issue](https://github.com/KonstruktAB/Konstrukt/issues/2328):

**Split if needed**  
* Api key can be toggled off or on (keys remain)
* All keys can be deleted (if admin)
* The service only stores hashed and salted keys
* The api only sends the API key on post, Subsequent gets only returns the API key id
* Due to the above the table schema will be updated to have unique strings as id (instead of numeric)
* As a result all calls will use key id instead of value for delete and get


### Usage
1. To use an API key **insert a key (GUID) for in the tenant** ApiKey table (example below)
2. Make a GET request using the key in the **X-Konstrukt-ApiKey header**. Don't forget to set the X-Origin header.

You can pass in an optional querystring param, nameId. If nameId is not provided, nameId (same as user name) the key is registered for is used. However, if nameId is provided- and the key is a masterkey, then the nameId is used for the token- and not the one the key is registered for. This is to allow for impersonation.

### Response object (JSON)
```json
{
	"token": "Bearer [BASE64StringToken]",
	"claims": {
		"tenantId": "d4ac2d6d-a659-4543-b7d0-8c73a32a86aa",
		"accessExpiryDate": "5/4/2059 1:34:11 AM",
		"nameId": "dave"
	}
}
```
### Scenarios
**Example 1:**
API Key is masterkey, and belongs to **Dave**

_api/authentication/apiaccess/token?**nameId=Loke**_

Result: JWT token created with **nameId:Loke**

**Example 2:**
API Key is masterkey, and belongs to **Daniel**

_api/authentication/apiaccess/token_

Result: JWT token created with **nameId:Daniel**

**Example 3:**
API Key is NOT masterkey, and belongs to **Iris**

_api/authentication/apiaccess/token_

Result: JWT token created with **nameId:Iris**

**Example 3:**
API Key is NOT masterkey, and belongs to **Jonas**

_api/authentication/apiaccess/token?**nameId=Loke**_

Result: JWT token created with **nameId:Jonas** (queryparam is ignored!)

We do NOT check if the user exists, keys can be created for deleted or not yet created users. 

### SQL Inserts
Example insert of API key:

```sql
-- Not expired, not masterkey (user key is registered for is used. cannot impersonate)
INSERT [dbo].[ApiKey] ( [Purpose], [UserName], [Key], [Created], [LastModifiedOn], [ExpiresOn], [IsMasterKey], [LastModifiedBy]) 
VALUES (N'LogicApps', N'admin', N'a3e9f2ac-a4b2-4f49-9617-38442965f39b', CAST(N'2019-05-04T01:34:11.9330000' AS DateTime2), CAST(N'2019-05-04T01:34:11.9330000' AS DateTime2), CAST(N'2059-05-04T01:34:11.9330000' AS DateTime2), 0, N'loke')

-- Valid Token, masterkey (user can impersonate)
INSERT [dbo].[ApiKey] ( [Purpose], [UserName], [Key], [Created], [LastModifiedOn], [ExpiresOn], [IsMasterKey], [LastModifiedBy]) 
VALUES (N'LogicApps', N'admin', N'e89e348e-2bac-4639-9105-c4e529a71002', CAST(N'2019-05-04T01:34:11.9330000' AS DateTime2), CAST(N'2019-05-04T01:34:11.9330000' AS DateTime2), CAST(N'2059-05-04T01:34:11.9330000' AS DateTime2), 1, N'admin')

--Expired token, not masterkey (user key is registered for is used. cannot impersonate)
INSERT [dbo].[ApiKey] ( [Purpose], [UserName], [Key], [Created], [LastModifiedOn], [ExpiresOn], [IsMasterKey], [LastModifiedBy]) 
VALUES ( N'LogicApps', N'admin', N'59d5a563-bb66-401e-a02c-9fecc8be86ca ', CAST(N'2019-05-04T01:34:11.9330000' AS DateTime2), CAST(N'2019-05-04T01:34:11.9330000' AS DateTime2), CAST(N'2019-05-04T01:34:11.9330000' AS DateTime2), 0, N'admin')
```

### Postman Requests
More can be found in the shared Postman collection!

Example requests for demo_kommun tenant (The Api Key Postman collection has been shared with the team):
```json
{
	"info": {
		"_postman_id": "fb66ab38-271c-4c2a-8323-5e5bd5269b62",
		"name": "API Key",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "Requesting JWT token with valid master API Key",
			"request": {
				"method": "GET",
				"header": [
					{
						"key": "X-Origin",
						"value": "demo_kommun.konstrukt",
						"type": "text"
					},
					{
						"key": "X-Konstrukt-ApiKey",
						"value": "e89e348e-2bac-4639-9105-c4e529a71002",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": ""
				},
				"url": {
					"raw": "https://demo_kommun.qa-konstrukt.net/api/authentication/apiaccess/token?nameId=dave",
					"protocol": "https",
					"host": [
						"demo_kommun",
						"qa-konstrukt",
						"net"
					],
					"path": [
						"api",
						"authentication",
						"apiaccess",
						"token"
					],
					"query": [
						{
							"key": "nameId",
							"value": "dave"
						}
					]
				},
				"description": "Username will be used in JWT token"
			},
			"response": []
		},
		{
			"name": "JWT token request with expired HWT token",
			"request": {
				"method": "GET",
				"header": [
					{
						"key": "X-Origin",
						"value": "demo_kommun.konstrukt",
						"type": "text"
					},
					{
						"key": "X-Konstrukt-ApiKey",
						"value": "59d5a563-bb66-401e-a02c-9fecc8be86ca",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": ""
				},
				"url": {
					"raw": "https://demo_kommun.qa-konstrukt.net/api/authentication/apiaccess/token?nameId=dave",
					"protocol": "https",
					"host": [
						"demo_kommun",
						"qa-konstrukt",
						"net"
					],
					"path": [
						"api",
						"authentication",
						"apiaccess",
						"token"
					],
					"query": [
						{
							"key": "nameId",
							"value": "dave"
						}
					]
				}
			},
			"response": []
		}
	]
}
```

To view the result of the JWT token use [JWT.io](http://jwt.io), but avoid using the site with production data
