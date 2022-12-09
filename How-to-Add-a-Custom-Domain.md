Of course, the beauty of a URL shortener is to have short links and this is done best by a naked domain (ex: 07f.ca). To realize this you would need to buy an expensive certificate with a wild card, and this doesn't fit in with the goals of this project. 

We will achieve it nevertheless by having a secure `www` domain and doing a dynamic forward from a naked domain to www. (ex: 07f.ca to www.07f.ca)

[<img src="https://img.youtube.com/vi/srZv8aj3ZP8/maxresdefault.jpg" width="50%">](https://youtu.be/srZv8aj3ZP8)

[https://youtu.be/srZv8aj3ZP8](https://youtu.be/srZv8aj3ZP8)

## Assign a Custom Domain to the Azure Function

Let's start by Adding a domain to the App Service.

![Add Custom Domain](https://user-images.githubusercontent.com/2404846/205320097-764b586e-4b5a-4b2f-bbc0-62618b39ae63.png)

From the Azure portal (portal.azure.com), open the ShortnerTools App Service (Azure Function). From the left panel select *Custom domains*. Then Click the **Add custom domain** button in the middle of the screen.

![Add Custom Domain Details](https://user-images.githubusercontent.com/2404846/205320329-07b9bd2b-9663-4e30-a21c-f455e57ef279.png)

This will open a tab where you will need to enter your domain with the `www` sub-domain. In our case it was www.07f.ca.

You will now need to validate the domain with your provider (in our case it's GoDaddy.com). Navigate to the domain provider and create two new DNS records (TXT + CNAME) as explained in the bottom of the panel in the Azure portal.

Here is an exemple from GoDaddy where: 
- The CNAME was created with the URL of the Azure function.
- The TXT was created with the Custom Domain Verification ID provided on the Azure portal page.

![domain Provider DNS](https://user-images.githubusercontent.com/2404846/205320539-30a62c45-b1e2-475e-a92c-303577b334b5.png)

Once all that is entered. Click the validate button on the Azure portal. If you don't have the green check beside Hostname availability and Domain ownership, be patient as it can take up to 48 hours. (You can always double-check that you didn't do any typo anywhere ;P )

![domain Validated](https://user-images.githubusercontent.com/2404846/205320606-c52d8396-733f-4135-9bc2-009b982c1b30.png)

When you have it green, you are ready for the next step.

### Validating the domain

We now have a `www` domain mapped to the Azure function. At this state, only HTTP is configured. To try it, make sure you have at least one short URL created (learn how to create one [here](https://github.com/FBoucher/AzUrlShortener/wiki/How-to-Use-Azure-Storage-Explorer-as-Admin-Tools-for-AzUrlShortener)). 

In a browser type: `HTTP://www.[yourDomainName]/api/urlredirect/{vanity}`. As an example, a complete URL would look like this: http://www.07f.ca/api/urlredirect/test2

## Add a certificate (to support https)

The custom domain has been added, we now first need to create a certificate before we can add the binding

![4_AddBinding](https://user-images.githubusercontent.com/52791126/83807076-c81db100-a6b2-11ea-8cc4-1facc50d6dd4.png)

Create a **free** App Service managed certificate as described in the documentation [Secure a custom DNS name with a TLS/SSL binding in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service/configure-ssl-bindings?WT.mc_id=azurlshortener-github-frbouche) 

From the left navigation of your Azure Function (same page as before), select **TLS/SSL settings**. Then from the top of the new panel, click on **Private Key Certificates (.pfx)** and then **Create App Service Managed Certificate**.

![Create free certificate in App Service](https://docs.microsoft.com/en-us/azure/app-service/media/configure-ssl-certificate/create-free-cert.png)
 
Select the custom domain to create a free certificate and select Create. You can create only one certificate for each supported custom domain.

When the operation completes, you see the certificate in the Private Key Certificates list.

![Create free certificate finished](https://docs.microsoft.com/en-us/azure/app-service/media/configure-ssl-certificate/create-free-cert-finished.png)
 
Go back to the **Custom domain** panel. Click the **Add binding** link beside the big red "Not Secure" label.

Select your custom domain, the created certificate thumbprint which has been created in step 5, and "SNI SSL" as the SSL Binding

![7_create_certificate_binding](https://user-images.githubusercontent.com/52791126/83808893-d5886a80-a6b5-11ea-9cf0-c3268b57d250.png)

Voila! You can now call your azURLShortener from your secured custom domain! ✔

### Validate the secure domain

Now that the certificate is binded you should be able to call the same URL as before but using HTTPS.

In a browser type: `HTTPS://www.[yourDomainName]/api/urlredirect/{vanity}`. As an example, a complete URL would look like this: https://www.07f.ca/api/urlredirect/test2

## Remove the `www` sub-domain

This next section is to "fake" a naked domain.

![cf_addSite](https://user-images.githubusercontent.com/2404846/205320989-ab0f5397-7ba8-481d-a57b-0022b1ba3188.png)

Create an account in cloudflare.com and add a site for your domain. We will need to customize the DNS and create some Page Rules. 

![cf_DNS_Rules](https://user-images.githubusercontent.com/2404846/205321033-84b585a3-858b-4c36-baaf-d59b9e48509b.png)

On cloudflare.com note the 2 nameservers' addresses. Go to the origin name provider (in my case GoDaddy) and replace the nameserver's names with the value found on Cloudflare.

![cl_dns_details](https://user-images.githubusercontent.com/2404846/205322567-3b769428-a049-40e6-a379-8ffcdc9ea553.png)

Now let's create a rule that will redirect all the incoming traffic from the naked-domain to www.domain. On the option on the top, click the **Pages Rules** (B). Then Click the Button **Create Page Rule**

![fc_EditRule](https://user-images.githubusercontent.com/2404846/205324702-2df12018-5275-4ecb-b181-bf6e951c70ca.png)

In the field for **If the URL matches:** enter the naked-domain follow by `/*`. That will match everything coming from that URL

For the **settings** select `Forwarding URL` and `301- Permanent Redirect`. 

Then the destination url should be `https://www.` with your domain and `/api/urlredirect/$1`.

> Note: Because proxies aren't supported anymore in Azure Function v4 we need to specify the URL of the redirect function. In this case `/api/urlredirect/$1`.

The URL shortener is now completely configured, and your users will be pleased. There is only one last step to make YOUR experience more enjoyable.

## Add the new Custom Domain to the Settings file

The last step is to update the `src\settings.json`. This is the setting file for the Azure Function. Add (or edit if already present) `customDomain` and set it to your new domain.

```
 "customDomain":"https://c5m.ca"
```

Congratulations, you are all set!

