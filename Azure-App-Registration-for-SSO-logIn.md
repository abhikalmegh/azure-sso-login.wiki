Creating a New Azure App Registration

1. First login to **Azure portal**. ([Azure Portal](https://portal.azure.com))
2. Search for **App Registration** and click on registration an application to start the process of provisioning a new Azure App.

   <img width="671" alt="image" src="https://github.com/abhikalmegh/azure-sso-login/assets/70816993/6e9bcd14-1d88-47be-93ba-e8ba0dc18e43">

3. After clicked on App Registration you can see the **New Registration** option.(as shown on image)

   <img width="530" alt="image" src="https://github.com/abhikalmegh/azure-sso-login/assets/70816993/943ca95e-7601-4311-a2f7-03c477e4bab1">

4. Click on New registration and you can navigate to **Registration** page.

   <img width="569" alt="image" src="https://github.com/abhikalmegh/azure-sso-login/assets/70816993/b1fb4515-65c6-4aca-87f0-870574d49fcb">
   <img width="563" alt="image" src="https://github.com/abhikalmegh/azure-sso-login/assets/70816993/9f14e5e0-ce57-4874-8683-76995b4f554b">

5. Enter your App name. (ex- Personal-SSO)
6. Select options from "Who can use this application or access this API?". (Select Single sign-on option for SSO)
7. In **Redirect URI** section, select Single sign-on option and enter redirect url. (for local add http://localhost:3000 or http://localhost:4200)
8. Click on **Register** button. App Registration done now.

   <img width="175" alt="image" src="https://github.com/abhikalmegh/azure-sso-login/assets/70816993/0e2898ab-13fb-489c-b089-e7f6f6bdd333">


9. Goto **Overview** page for other details like **ClientId**, **Redirect Url** etc.
10. Click on **Authentication** and select option shown on image.

    <img width="371" alt="image" src="https://github.com/abhikalmegh/azure-sso-login/assets/70816993/39cfb5f0-442a-4c3d-af2d-44e5d1ad5bd9">

11. And click on **Save** button.

_**Congratulations**_ you successfully Register your App. 

Now you can ready to integrate Azure SSO login in your application.

****************************************************************** **THANK YOU** ******************************************************************



