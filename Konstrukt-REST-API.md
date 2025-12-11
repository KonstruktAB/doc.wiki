# Konstrukt REST API Guide
Full endpoint documentation is available via the Swagger UI within your specific tenant.

**Documentation URL:** `https://YOUR_TENANT.konstrukt.net/api/documentation/index.html`

## Authentication

The API uses **OAuth 2.0 (Client Credentials Grant)**. Follow these steps to authenticate.

### Step 1: Obtain Credentials

Generate an **API Key** and **Key ID** within your Konstrukt tenant. Save these immediately, as the secret key cannot be retrieved later.

### Step 2: Request an Access Token

Exchange your credentials for a bearer token by making a POST request.

* **Endpoint:** `/api/v1/token`

* **Method:** `POST`

* **Content-Type:** `application/x-www-form-urlencoded`

**Request Body Parameters:**

| Parameter | Value | 
 | ----- | ----- | 
| `grant_type` | `client_credentials` | 
| `client_id` | Your Key ID | 
| `client_secret` | Your API Key | 

**Example Request (cURL):**

```bash
curl -X POST https://YOUR_TENANT.konstrukt.net/api/v1/token \
     -d "grant_type=client_credentials" \
     -d "client_id=YOUR_KEY_ID" \
     -d "client_secret=YOUR_API_KEY"
```

### Step 3: Authenticate Requests
The token endpoint will return a JSON object containing an access_token. Include this token in the header of all subsequent API calls.

**Header Format:**
```
Authorization: Bearer YOUR_ACCESS_TOKEN
```

## Python Implementation Example

The following script demonstrates how to authenticate and perform a basic API call.
```
import requests

# Configuration
TENANT = "your_tenant"
BASE_URL = f"https://{TENANT}.konstrukt.net"
CLIENT_ID = "YOUR_KEY_ID"
CLIENT_SECRET = "YOUR_API_KEY"

# 1. Get the Token
token_url = f"{BASE_URL}/api/v1/token"
payload = {
    'grant_type': 'client_credentials',
    'client_id': CLIENT_ID,
    'client_secret': CLIENT_SECRET
}

try:
    response = requests.post(token_url, data=payload)
    response.raise_for_status() # Check for HTTP errors
    access_token = response.json().get('access_token')
    
    print("Authentication successful.")

    # 2. Use the Token
    headers = {
        'Authorization': f'Bearer {access_token}',
        'Content-Type': 'application/json'
    }

    # Example call to an endpoint
    api_endpoint = f"{BASE_URL}/api/v1/some-endpoint"
    api_response = requests.get(api_endpoint, headers=headers)
    
    # Check if the API call was successful
    api_response.raise_for_status()
    print(api_response.json())

except requests.exceptions.RequestException as e:
    print(f"An error occurred: {e}")
```