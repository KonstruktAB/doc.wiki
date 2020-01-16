### Summary:
1.	In the Azure Portal create a new App registration, provide redirect-uri, set a client secret and allow implicit flow and add an optional claim called ‘upn’
2.	Send us Directory Id (the Azure Tenant Id), Application Id and the Secret
3.	Add user UPN for your users (our consultants can help you with this)
4.	Once configured we can enable SSO and the users can log in with AzureAD/Office 365

####  Checklist for your convenience:
- [ ] Create App Registration
- [ ] Add redirect URIand allow implicit flow
- [ ] Create (and save) Client Secret
- [ ] Add UPN claim
- [ ] Send your Konstrukt contact person config information
- [ ] Add UPN for users
- [ ] Let us know when you are ready to enable SSO

### Create new App Registration
Go to the Azure portal and select App registrations. If the options is missing you can use the search field.   
App registrations can also be accessed from AzureAD blade in the Manage section of the menu.  
<img src="https://user-images.githubusercontent.com/1671084/72523291-c0728280-385f-11ea-802d-ea52bb63084d.png"  width="600"/>

Select New Registration, set a name, select access, and set redirect URI for Web. You can add additional allowed redirects later in the process.
![Step 2 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523292-c10b1900-385f-11ea-8342-e117d6ca96f0.png)

The redirect URI should be:  
For AT testing:  
`https://oauth.AT-konstrukt.net/api/signin/{tenant domain}  `  
For PROD:  
`https://oauth. konstrukt.net/api/signin/{tenant domain}  `

**Example:**  
Tenant is https://FoodTrucks.kontrukt.net  
`https://oauth. konstrukt.net/api/signin/foodtrucks  `

Add registration

### Set Authentication details (redirect URI and implicit flow)

Select Authentication on the menu, and add additional allowed redirect URIs  
Allow implicit grant for Access and ID tokens  
![Step 3 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523294-c10b1900-385f-11ea-9bb5-c1a4d23793a1.png)

Save!

### Create Client Secret
Under Certificates and Secrets add a secret- save the secret as it will only be shown once! This secret is used in our service to validate the login request.
![Step 4 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523283-bf415580-385f-11ea-9980-823487a319ad.png)
![Step 5 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523285-bf415580-385f-11ea-9b38-72bc6f50cce7.png)

### Add UPN claim
On the left menu select Token Configuration, and Add optional claim  
![Step 6 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523286-bfd9ec00-385f-11ea-82c0-a4c432bf8060.png)  
Select ID and ‘upn’ (user principal name- usually email format)  
![Step 7 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523287-bfd9ec00-385f-11ea-9b6b-0e2942688b1d.png)  
OBS! This claim must have already been configured in Active Directory!  

### Add user UPN for your users in Konstrukt
In Azure AD under Users there is an export function you can use if you don’t know where to find the users UPN
Add this to your Konstrukt users in the Admin panel in Konstrukt or with the help of one of our consultants.  
![Step 9 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523289-c0728280-385f-11ea-86f0-4a054fe48491.png)
  
The Users admin panel is in beta and therefore the second option is preferred right now. You can later use the view to verify that everything looks alright

### Send us this information (using a secure channel)
Information you need to provide us so we can configure this on our side:  
•	The secret created earlier  
•	Application Id (Client Id)  
•	Directory Id (Tenant Id)  
This is found in the Overview for the App Registration  
![Step 8 OpenIdConnect App registration](https://user-images.githubusercontent.com/1671084/72523288-bfd9ec00-385f-11ea-9b71-cf3a250b4ff7.png)

### Enable SSO
Once everything is configured, we’ll enable SSO for your tenant

