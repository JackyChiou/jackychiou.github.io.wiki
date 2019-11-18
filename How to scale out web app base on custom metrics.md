Scenario: How to scale out web app base on custom metrics. For example: request, response time and etc.

Currently, Web App Linux only CPU and memory are available. 

Here is the end to end steps/screenshots:
// Step1. How to: Use the portal to create an Azure AD application and service principal that can access resources
//      https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal
 
Step 1. Use the portal to create an Azure AD application and service principal that can access resources
	1. Click “App registration”
       ![](images/20191118/1RegApp/1.png)
	2. “New registration”
	   ![](images/20191118/1RegApp/2.png)
	3. Enter a Name and click Register
	   ![](images/20191118/1RegApp/3.png)
	4. In Overview page, you can find the Application Id and Tenant Id.
       ![](images/20191118/1RegApp/41.jpg)

	5. Create a client secret.
	   ![](images/20191118/1RegApp/5.png)

	   ![](images/20191118/1RegApp/6.png)
	 	
	6. Copy the client secret in Azure Portal
	   ![](images/20191118/1RegApp/7.png)
	 
	 
// Step2. How to: Add app roles in your application and receive them in the token
//      https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps
// For security concerns, I only give the resource group => contributor 
//                          and the service plan read permission
 
Step 2. Add app roles in your application and receive them in the token
	1. Go to your resource group and “Access Control” and “Add a role assignment”
	   ![](images/20191118/1RegApp/8.png)

	2. Select “Contributor” and select your app (Registered in Step1)
		![](images/20191118/1RegApp/9.png)
		 
	3. Go to your App Service Plan
		![](images/20191118/1RegApp/11.png)

	4. Select “Reader” Role
		![](images/20191118/1RegApp/12.png)
		 
	5. Publish your function app.
		![](images/20191118/1RegApp/131.jpg)

	6. Test Your Function App in Azure Portal
		![](images/20191118/1RegApp/14.png)

	7. Verify the Instance Count in Azure Portal
		![](images/20191118/1RegApp/15.png)

	8. Get the Function URI:
		![](images/20191118/1RegApp/16.png)
		 
		![](images/20191118/1RegApp/17.png)
		 
	9. Test it in browser.
		![](images/20191118/1RegApp/18.png)

	10. Verify it in Azure Portal
		![](images/20191118/1RegApp/19.png)
		 
// Step 3. Setup an alert to change capacity
 
    1. Create an alert and choose a custom metric
		![](images/20191118/1RegApp/21.png)

	2. Create a action group and action type “Webhook”, the function URI is from step2.8
		![](images/20191118/1RegApp/22.png)

	3. Save alert
		![](images/20191118/1RegApp/23.png)

    4. Simulate a User Load and verify the Instance Count:
		![](images/20191118/1RegApp/241.jpg)
		 
		![](images/20191118/1RegApp/25.png)
		 
		![](images/20191118/1RegApp/261.jpg)

		![](images/20191118/1RegApp/271.jpg)
		 
	5. Instance Count changed to 5
		![](images/20191118/1RegApp/28.png)

                
```C# 
using System;
using System.IO;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;
using Microsoft.Azure.Management.ResourceManager.Fluent;
using Microsoft.IdentityModel.Clients.ActiveDirectory;
using Microsoft.Rest;
using System.Linq;
 
namespace ScaleWebAppFunction
{
    public static class Function1
    {
        [FunctionName("ScaleWebApp")]
        public static async Task<IActionResult> Run(
            [HttpTrigger(AuthorizationLevel.Function, "get", "post", Route = null)] HttpRequest req,
            ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a request.");
 
            int capacity;
 
            if (!string.IsNullOrEmpty(req.Query["capacity"]) && int.TryParse(req.Query["capacity"], out capacity))
            {
                log.LogInformation("You want to chagne the capacity to "+ capacity.ToString());
                // Step1. How to: Use the portal to create an Azure AD application and service principal that can access resources
                //      https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal
 
                // Step2. How to: Add app roles in your application and receive them in the token
                //      https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps
                // For security concerns, I only give the resource group => contributor 
                //                          and the service plan read permission
 
                var subscriptionId = "Your subscription id";
                var appId = "e6f6d231-Your-App_id";
                var secretKey = "2z]pj0vy2JRapjo:R@TJSoW1AmOCC=o8";
                var tenantId = "72f988bf-Your-Tenant-Id";
                var resourceGroup = "jackywebl1rg";
                var servicePlanName = "ASP-jackywebl1rg-81ee";
 
 
                // Step 3. change capacity
                var context = new AuthenticationContext("https://login.windows.net/" + tenantId);
                ClientCredential clientCredential = new ClientCredential(appId, secretKey);
                var tokenResponse = context.AcquireTokenAsync("https://management.azure.com/", clientCredential).Result;
                var accessToken = tokenResponse.AccessToken;
                TokenCredentials credential = new TokenCredentials(accessToken);
                var webSiteManagementClient = new Microsoft.Azure.Management.WebSites.WebSiteManagementClient(credential);
                webSiteManagementClient.SubscriptionId = subscriptionId;
                var servicePlan = webSiteManagementClient.AppServicePlans.ListByResourceGroupWithHttpMessagesAsync(resourceGroup).Result.Body.Where(x => x.Name.Equals(servicePlanName)).FirstOrDefault();
 
                var appServicePlanRequest = await webSiteManagementClient.AppServicePlans.ListByResourceGroupWithHttpMessagesAsync(resourceGroup);
                appServicePlanRequest.Body.ToList().ForEach(x => log.LogInformation($">>>{x.Name}"));
                var appServicePlan = appServicePlanRequest.Body.Where(x => x.Name.Equals(servicePlanName)).FirstOrDefault();
                if (appServicePlan == null)
                {
                    log.LogError("Could not find app service plan.");
                }
 
                //scale up/down
                //servicePlan.Sku.Family = "P";
                //servicePlan.Sku.Name = "P1v2";
                //servicePlan.Sku.Size = "P1v2";
                //servicePlan.Sku.Tier = "PremiumV2";
                servicePlan.Sku.Capacity = capacity; // scale out: number of instances 
                var updateResult = webSiteManagementClient.AppServicePlans.CreateOrUpdateWithHttpMessagesAsync(resourceGroup, servicePlanName, servicePlan).Result;
                log.LogInformation("Completed!!");
                return (ActionResult)new OkObjectResult($"Hello, {capacity} {updateResult.Response.StatusCode}");
            }
            else
            {
                return new BadRequestObjectResult("Please pass a capacity on the query string or in the request body");
            }
            
        }
    }
}
```

HTH. By Jacky 2019-11-18