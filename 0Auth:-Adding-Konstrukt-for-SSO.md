## Creating a new Application registration
Create a new Application registration (Applications - Create Application)  
Add redirect URL(s)  

**The redirect URI should be:**  
For AT testing:  
`https://oauth.at-konstrukt.net/api/signin/{tenant domain}`  
For PROD:  
`https://oauth.konstrukt.net/api/signin/{tenant domain}`  

Application Type should be **Regular Web Application**

## Creating a UPN claims rule
Go to Rules – Create Rule
Add the function below and Save:

```
function (user, context, callback) {
  const namespace = 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/';
  context.idToken[namespace + 'upn'] = user.email;
  callback(null, user, context);
}
```

This creates a UPN claim with the user email as the value.

[Add user UPN as described here](https://github.com/KonstruktAB/doc/wiki/AzureAD-Office365:-Registering-an-application-for-OpenId-Connect-Single-Sign-On#add-user-upn-for-your-users-in-konstrukt)

Contact your Konstrukt consultant so we can enable SSO and register the connection details. We need from you:  
* Domain  
* ClientId  
* ClientSecret  

This information can be found in 0Auth under Applications - MyRegisteredApp- Settings