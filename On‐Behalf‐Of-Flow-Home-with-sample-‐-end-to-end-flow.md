Pre-requisites

1) Create a sharepoint list call it as OBOTest
2) Update the Web.config with Tenant, Audience, ClientId, AppKey, AADInstance, RedirectUri.
3) Update the App.config with Tenant, ClientId, AADInstance, TodoListScope(Backend app with Sharepoint permissions), TodoListBaseAddress
4) Update the TodoListController.cs with AzureADAppId, certificateThumbprint(thumbprint of the certificate uploaded to App which is registered in AAD with SharePoint permissions,spscopes(SharePoint Tenant with .default) and tenantId.

