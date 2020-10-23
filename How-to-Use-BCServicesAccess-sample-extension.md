This is how-to for [BCServicesAccess](https://github.com/microsoft/BCTech/tree/master/samples/BCServicesAccess) sample usage.

Prerequisites:

* Business Central 17.1 or later
* Registered Application in your tenant in Azure AD, see [How-To](https://github.com/microsoft/BCTech/wiki/How-To-for-OnBehalfOf-services-access-sample) here. To complete the steps that follow, you'll need information about the registered application, which you can get from the Azure portal.

1. Install "Sample Services Access" extension.
2. Open page **50105**, “Sample Services Access”, click “Edit List” to switch to edit mode:

![Step 2 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/101.png)

3. Fill out parameters needed to run sample actions:
    - “Aad Client Id” – use “Application (client) ID” value from registered app
    - “Aad Client Secret” – use “App Secret” value from registered app
    - “Redirect Url” – use “Redirect Uri” value from registered app
    - “Login Hint” – use UPN (Authentication email) of a user, which will acquire initial token. Normally this will be current user in Business Central.
    - “Authority Url” – use `https://login.microsoftonline.com/<AAD TENANT ID>/oauth2`

![Step 3 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/102.png)

4. Click “Actions” – “Acquire Initial Token”. This will open a dialog window “Waiting for a response” and a popup window to enter user credentials:

![Step 4.1 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/104.1.png)

![Step 4.2 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/104.2.png)

![Step 4.3 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/104.3.png)

5. When credentials are entered and verified, popup and dialog windows will close, and “Token” and “Cache” values will appear in “Initial Access Token + Token cache” section:

![Step 5 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/104.4.png)

6. Fill out scopes to access with On-Behalf flow, which were previously configured and consented to in the registered app, for example:
    - For Graph:  `https://graph.microsoft.com/User.Read` or just `User.Read`
    - For SharePoint: `https://microsoft.sharepoint-df.com/Files.ReadWrite.All`
    - For Business Central: `https://dynamics.microsoft.com/business-central/overview/Financials.ReadWrite.All`

![Step 6 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/105.png)

7. Click “Actions” – “Acquire On-Behalf Access Token”. Status on currently selected line will change to “Token Acquired”. You can do that for every line to acquire on-behalf tokens for all services.

![Step 7.1 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/106.1.png)

![Step 7.2 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/106.2.png)

8. Now you can click “Actions” - “See Access Token for Scope” to see and inspect on-behalf access tokens:

![Step 8.1 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/107.1.png)

![Step 8.2 image](https://bctechsmstorage.blob.core.windows.net/bctech-images/107.2.png)
