There are 4 steps to integrate MS Azure B2C authentication in Angular application.
1.	Create an Azure AD B2C tenant and link it to your subscription.
2.	Create sign-in, sign-up and password reset user flows.
3.	Register and configure a web application in the B2C tenant.
4.	Create an Angular application and authenticate it using B2C.

STEP 1: Create an Azure AD B2C tenant and link it to your subscription.
Login to Azure portal using below link.
https://portal.azure.com/
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/2437bcb6-4e41-4809-ac55-a857505e182f)

•	From the Azure portal menu, select Azure Active Directory.
•	On the overview page, select Manage tenants
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/d72a82d1-0c6f-456d-886f-abf590b670b9)

•	On the Basics tab, select the type of tenant you want to create, either Azure Active Directory or Azure Active Directory (B2C).
•	Select Next: Configuration to move on to the Configuration tab.
•	On the Configuration tab, enter the following information:
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/110be9bd-021a-4f9c-8f30-c370f06156fc)

•	Type your desired Organization name (for example Contoso Organization) into the Organization name box.
•	Type your desired Initial domain name (for example Contosoorg) into the Initial domain name box.
•	Select your desired Country/Region or leave the United States option in the Country or region box.
Select Next: Review + Create. Review the information you entered and if the information is correct, select create.






STEP-2: Create sign-in, sign-up and password reset user flows.
•	Open user flow
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/9b9964cd-a140-4903-894f-55d8f6f7fea2)


•	Click on New user flow option.
•	And create a user flow.
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/077e2bb4-959c-4412-b815-83a9b7e88fa3)


•	Click on create flow for SignUp and SignIn

 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/8180f855-84d9-4eb5-9270-f42620f2a28d)
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/919cfcbe-64be-462a-8248-1a5c4ab7815c)


 
•	Same create for Password Reset.

 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/ede42fd2-7089-4397-afda-e6be12310c0c)
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/4cb0ba6c-113a-415a-a800-8e0dd1a6670d)

 


We are not collecting nor returning claims during this flow. Now our user flows are ready. These user flows are specific to the tenant and any applications registered in this tenant can use this user flow. Please take note of the user flow names.

 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/7137a4b9-d010-4505-8d78-2fc54610f634)


Select “Company Branding”. Then you can supply a background image, your companies banner logo (280 X 80), and a background color.
Click on New language
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/6748f118-59e4-4129-8250-8be0455e161f)


STEP 3: Register and configure a web application in the B2C tenant.
•	Now in the Azure portal switch your directory to the newly created one.
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/40fe0fc1-10a0-4761-9918-9d41eb15cd63)

•	Now click the App registrations -> New.
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/f2aa26b8-f303-4481-b8cf-995a4b1f8c52)

•	Redirect URI: I provided the URI of my local angular application.
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/b52bfb12-ef65-4a5a-9530-8872bdc6fd53)

•	Now go to the authentication tab and select the Id and Access Token. Since this is a SPA application, we will be carrying out an implicit flow where we will have to retrieve both tokens from the JavaScript.
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/ff06c157-1036-4ee4-99df-089798250996)

•	Now go to the API Permission tab.
 
![image](https://github.com/abhikalmegh/azure-sso-login/assets/70816993/f77ba494-15f4-40d6-a9c6-b1fba999c988)

STEP 4: Create an Angular application and authenticate it using B2C.
Create an Angular App and configure MSAL
Refer below link for integrate Azure B2C authentication in Angular app.
https://learn.microsoft.com/en-us/azure/active-directory-b2c/enable-authentication-angular-spa-app


****************************************** **THANK YOU** ******************************************