> ⚠️ Deprecated ⚠️ <br/>
> With v4, documentation is moving into the main repo see the [faq](https://github.com/microsoft/AzUrlShortener/blob/main/doc/faq.md) to get started, or the [Discussion](https://github.com/microsoft/AzUrlShortener/discussions) tab.  

## Deployment

If you want to use [TinyBlazorAdmin](https://github.com/microsoft/AzUrlShortener/tree/main/src/Cloud5mins.ShortenerTools.TinyBlazorAdmin) a static website for management, you must first [follow the steps for TinyBlazorAdmin](https://github.com/microsoft/AzUrlShortener/wiki/How-to-deploy-TinyBlazorAdmin). Once the TinyBlazorAdmin is deployed you can continue here. The TinyBlazorAdmin is optional.

To deploy the AzUrlShortener resources in your subscription click on the following button.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fmicrosoft%2FAzUrlShortener%2Fmain%2Fsrc%2Fdeployment%2FazureDeploy.json)

This will open the Azure Portal (portal.azure.com) in your subscription and create the required resources.

![Custom deployment form from the Azure portal](https://github.com/microsoft/AzUrlShortener/assets/2404846/4655e945-281b-4f4b-8b1f-97f531e528d1)

- **Resource group**: Logical group where your resources will be created. IF deploy with the TinyBlazorAdmin use the same.
- **Region**: Select a location (usually closest to your users)
- **Base Name**: This is how you would like to name your resources. Because some names need to be globally unique, the deployment will generate a suffix and append it to the end of your Base name.
- **Existing SWA Name**: If you are using [TinyBlazorAdmin](https://github.com/microsoft/AzUrlShortener/blob/main/src/Cloud5mins.ShortenerTools.TinyBlazorAdmin/README.md), this is the name of the **already deployed** TinyBlazorAdmin static web app. If you don't want to use this UI, keep the default: "SKIP-THIS-RESOURCE".
- **Default Redirect Url**: Default URL used when the short URL passed by the user is not found.
- **GitHub URL and Branch**: Keep the default if you when to deploy from Microsoft's main repo. 
- **Expire On and Owner Name**: Those values are for tags. They **won't affect** your deployment. I use it in another project ([AzSubscriptionCleaner](https://github.com/FBoucher/AzSubscriptionCleaner)) to clean my subscription; without this project, it's just informational.

Click the *Review + create* button to create the resources. You will have this agreement notification as you are creating Azure resources in your Azure subscription. Click the *Create* button.

![Agreement notification.](https://github.com/microsoft/AzUrlShortener/blob/main/Media/AgreeToTerms.png)

## Result

The resources will be created quickly, but the Azure Function App code deploy will take a few minutes. Once you receive the *Deployment Complete* message, you will end up with the following:

- Azure Function App (ending in `-fa`): This is the API that will serve the data and perform the redirection.
- App Service Plan (ending in `-asp`): Dynamic service plan (a.k.a. [Consumption Plan](https://azure.microsoft.com/en-us/pricing/details/functions)) to make sure you are only charged on a per-second granularity.
- Application Insights (ending in `-ai`): Collects metrics/usage of our function. (In the future we could Frontend that information in a friendly web UI)
- A storage account (ending in `sa`): Stores data for the azure function itself and the [Azure Table storage](https://azure.microsoft.com/en-us/services/storage/tables) containing the URL data.
- A static web app: **If previously deployed**, this is the UI to manage the URL data.

![View of the Azure portal with all the resources deployed](https://github.com/microsoft/AzUrlShortener/blob/main/Media/UrlShortener-DeployedResources.png)

## Validate the deployment

> The tables in the Azure Storage will be created automatically, if they do not already exist.

Before adding a domain and testing the frontend, let's test if the redirect works. From the Azure Portal open the Azure Function. In the *Essentials* section, at the top of the Overview blade find the URL. In this example, it's `https://shortenertool-be5cq-fa.azurewebsites.net`

![Azure Function blade](https://github.com/microsoft/AzUrlShortener/blob/main/Media/UrlShortener-API-URL.png)

In your favorite browser enter that URL + `/test`. It will look like this `https://shortenertool-be5cq-fa.azurewebsites.net/test`.

It should redirect you to the *Default Url Redirect* web page you selected. In this case https://azure.microsoft.com.

![urlRedirect-test](https://github.com/microsoft/AzUrlShortener/blob/main/Media/UrlRedirection.gif)


## Next Steps

- [Security Considerations](https://github.com/microsoft/AzUrlShortener/wiki/Security-Considerations)
- [Add a Custom Domain](https://github.com/microsoft/AzUrlShortener/wiki/How-to-Add-a-Custom-Domain) 
- [How to Use Azure Storage Explorer as Admin Tools for AzUrlShortener](https://github.com/microsoft/AzUrlShortener/wiki/How-to-Use-Azure-Storage-Explorer-as-Admin-Tools-for-AzUrlShortener)


