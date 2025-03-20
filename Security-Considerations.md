> ⚠️ Documentation is moving ⚠️ <br/>
> With v4, documentation is moving into the main repo see the [faq](https://github.com/microsoft/AzUrlShortener/blob/main/doc/faq.md) to get started, or the [Discussion](https://github.com/microsoft/AzUrlShortener/discussions) tab.  

## Security Responsibilities
This is open-source software and delivered as a Proof-of-concept. Please consider which security approaches is appropriate for your use case.

## Current Implementation 
The [TinyBlazorAdmin](./src/Cloud5mins.ShortenerTools.TinyBlazorAdmin/README.md) is secured using [role management](https://github.com/microsoft/AzUrlShortener/wiki/How-to-deploy-TinyBlazorAdmin#create-invite-to-add-users-to-the-admin-role), but the backend function is currently open to allow for users to choose their appropriate authentication option. 

## Basic Security Approaches
See [Securing Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts?tabs=v4) for the possibilities for securing the Azure Function backend. One of the most straightforward is [using function keys](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts?tabs=v4#function-access-keys).

Including the option to secure with function keys as a config setting is on our backlog.

## Advanced Security Approaches
Corporate clients will likely want to set up other options like using [Managed Identities](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts?tabs=v4#managed-identities) or fronting with [APIM](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts?tabs=v4#use-azure-api-management-apim-to-authenticate-requests).