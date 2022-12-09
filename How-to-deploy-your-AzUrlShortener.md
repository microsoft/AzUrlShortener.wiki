## Deployment

To deploy the AzUrlShortener resources in your subscription click on the following button.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/?WT.mc_id=urlshortener-github-frbouche#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FFBoucher%2FAzUrlShortener%2Fmain%2Fdeployment%2FazureDeploy.json)

This will open the Azure Portal (portal.azure.com) in your subscription and create the required resources.

![Custom deployment form from the Azure portal](https://user-images.githubusercontent.com/2404846/205051334-9686f347-90b6-4b3a-8572-ce2bd53dab47.png)

- **Resource group**: Logical group where your resources will be created.
- **Location**: Select a location (usually closer to your users)
- **Base Name**: This is how you would like to name your resources. Because some names need to be globally unique, the deployment will generate a suffix and append it to the end of your Base name.
- **Default Url Redirect**: Default URL used when the short URL passed by the user is not found.
- **GitHub URL and Branch**: Keep the default if you when to deploy from Frank's main repo. 

- **Expire On and Owner Name**: Those value are for tags. They **won't affect** in any case, your deployment. I use it in another project ([AzSubscriptionCleaner](https://github.com/FBoucher/AzSubscriptionCleaner)) to clean my subscription; without this project, it's just information.

Click the *Review + create* button to create the resources. You will have this agreement notification as you are creating Azure resources in your Azure subscription. Click the *Create* button.

![Agreement notification.](https://user-images.githubusercontent.com/2404846/205052296-f089bc43-72f8-427e-9dd8-07cd4642fccb.png)

## Result

Once all the resources are created you will end up with the following:

- Azure Function: Where the code from the project will be copied.
- Service Plan: Dynamic service plan (aka. [Consumption Plan](https://azure.microsoft.com/en-us/pricing/details/functions/?WT.mc_id=azurlshortener-github-frbouche)) to make sure you are only charged on a per-second granularity.
- Application Insights: To get some metrics/ usage of our function. (In the future we could Frontend that information in a friendly web UI)
- Two Storage accounts: 
  1. The first one is for the Azure Function itself.
  2. The second, its name starts with _urldata_, is the data storage leveraging the [Azure Table storage](https://azure.microsoft.com/en-us/services/storage/tables/?WT.mc_id=azurlshortener-github-frbouche).

![View of the Azure portal with all the resources deployed](https://user-images.githubusercontent.com/2404846/205054461-7bf0f851-5f59-474d-858e-ce0e50035c3e.png)

## Validate the deployment

> The tables in the Azure Storage will be created automatically, during the redirect, if they are not existing.

Before adding a domain and a frontend, let's test if the redirect works. From the Azure Portal open the Azure Function. In the *Essentials* section, at the top of the Overview blade find the URL. In this example, it's `https://urldemov376wcm.azurewebsites.net`

![Azure Function blade](https://user-images.githubusercontent.com/2404846/205197424-c310bb80-1e22-4519-899f-2be6bd1ebf13.png)

In your favorite browser enter that URL + `/api/urlredirect/test`. It will look like this `https://urldemov376wcm.azurewebsites.net/api/urlredirect/test`.

It should redirect you to the *Default Url Redirect* web page you selected. In this case https://azure.microsoft.com.

![urlRedirect-test](https://user-images.githubusercontent.com/2404846/205198204-09844bb5-c278-4fec-9828-e7fbea466dc4.gif)


## What's Next?

Now, you could decide to [Add a Custom Domain](https://github.com/FBoucher/AzUrlShortener/wiki/How-to-Add-a-Custom-Domain) or try it with the [Azure Storage Explorer as an admin tool](https://github.com/FBoucher/AzUrlShortener/wiki/How-to-Use-Azure-Storage-Explorer-as-Admin-Tools-for-AzUrlShortener).
For the best experience, we suggest using the TinyBlazorAdmin website to manage your URLs. [Read the deployment steps of this project here](https://github.com/FBoucher/TinyBlazorAdmin/wiki/Deployment).


