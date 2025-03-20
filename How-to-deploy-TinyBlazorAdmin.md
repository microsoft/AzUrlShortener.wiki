> ⚠️ Deprecated ⚠️ <br/>
> With v4, documentation is moving into the main repo see the [faq](https://github.com/microsoft/AzUrlShortener/blob/main/doc/faq.md) to get started, or the [Discussion](https://github.com/microsoft/AzUrlShortener/discussions) tab.  

## First thing first

### 👉 **Fork this repository** into your own account

> To Fork GitHub repository click on the Fork button on the top right of the screen.

![Click on the button Fork](https://github.com/microsoft/AzUrlShortener/assets/2404846/63dfbd6f-2d6c-4598-b018-1b23fc84c5d7)

Provide a name. It can be anything, it just needs to be unique in your account (you can keep AzUrlShortener if you want). Add a description it you want and click the button **Create repository from template**. 

![Give it a name description and click Create](https://github.com/microsoft/AzUrlShortener/assets/2404846/2a96809e-ac55-40f1-bc56-9b2242afb770)

After a few seconds, you should now be in your version of the AzUrlShortener project. If you need more detail have a look to this GitHub doc: [Fork a repo](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo).

> Make sure you are currently in YOUR GitHub repository.
>
>![This should be YOUR repo](https://github.com/microsoft/AzUrlShortener/assets/2404846/bc14b109-5174-40d6-bb58-2cec2e429a81)


## Deploy TinyBlazorAdmin

There are many ways you could run Tiny Blazor Admin website. In this deployment, we will use the new [Azure Static Web App (SWA)](https://azure.microsoft.com/en-ca/services/app-service/static/?WT.mc_id=tinyblazoradmin-github-frbouche). 

Open Azure portal (portal.azure.com), create a new **resource group** and note its name you  will need it to deploy the backend (ex: streamDemo is our case). Click the "**+**" and search **Static Web App**, and click the *Create* button. 
* Be sure to choose Standard plan type since the API is bring-your-own (see [SWA Plans](https://learn.microsoft.com/en-us/azure/static-web-apps/plans) for more info). 
* Also be sure to choose your GitHub account - one you have write permissions on.

![Creating swa](https://github.com/microsoft/AzUrlShortener/assets/2404846/d859dda0-9822-415c-8a6f-97c23a813a0f)

> Note: You will need to **Authorize Azure Static Web Apps**, to have access to _your_ GitHub repository (the one created when you forked the project). This is required because SWA uses GitHub Action to deploy.

![Creating swa part 2](https://github.com/microsoft/AzUrlShortener/assets/2404846/2c10d2ba-8944-4775-be86-1cb1ae59ec1b)

Select your organization, repository and branch (ex: main).

![Creating swa part 3](https://github.com/microsoft/AzUrlShortener/raw/main/Media/TBA-BuildDetails.png)

Select **Blazor** as your *Build Presets*. 
* The *App location* needs to be the location of the project file; in our case `./src/Cloud5mins.ShortenerTools.TinyBlazorAdmin`.  
* The *Api location* should be left blank (delete any text that is there by default) - that will be deployed as part of the [AzUrlShortener deploy](https://github.com/microsoft/AzUrlShortener/wiki/How-to-deploy-your-AzUrlShortener). 
* The *Output location* should be left as wwwroot. 

Once it's all filled, click the *Review + create* button and the *Create* button on the following page.

This will create a continuous integration continuous deployment (CI-CD) on in your GitHub repository. You can see it in the **Actions** tab.

![Github Action](https://github.com/microsoft/AzUrlShortener/assets/2404846/a5af5bc7-90ee-41a7-80e3-f8c1dec5dd86)

It will take a few minutes to get deployed. When finished successfully, you will see a little green circle with a check mark in it.

## Configuration 

The TinyBlazorAdmin doesn't need to have a custom domain name. It's just a website that will be used internally. So, we can use the default URL provided by Azure Static Web App. However, to let it know what is the domain add another application setting named `customDomain`. This will be used in the copy button to quickly copy the short URL to the clipboard.

![add customDomain application setting](https://github.com/microsoft/AzUrlShortener/raw/main/Media/TBA-CustomDomain.png)

⚠️ Don't forget to save by clicking the **Save** button, at the top of the page.

## Create Invite to add users to the Admin role

Users need to be part of the of the role **admin** (all lowercase). To add them you need to use the *Role management* interface from in the Azure portal.

From the [portal](https://portal.azure.com/), open your static web app and select the *Role management* from the left options list. From there click the Invite button make sure you type **admin** all lowercase without extra spaces in the Role field.

![Create invite](https://github.com/microsoft/AzUrlShortener/raw/main/Media/TBA-InviteAdmin.png)

This will create an invite that you can share with the recipient. Once the invite is accepted, the name should be visible in the list.

Be sure to wait for deployment to finish (the GitHub action completing), then follow next steps to deploy the backend.

## Next Steps

- [Deploy AzUrlShortener backend](https://github.com/microsoft/AzUrlShortener/wiki/How-to-deploy-your-AzUrlShortener)
