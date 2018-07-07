# Welcome to the RESTSPO wiki!

## Connecting to SharePoint Online or Azure Web APIs using APP Only IDs

The steps are the following:
* create an App using the appregnew.aspx page
* assign the correct permissions with appinv.aspx
```xml
<AppPermissionRequests AllowAppOnlyPolicy="true">
    <AppPermissionRequest Scope="http://sharepoint/content/sitecollection/web" Right="Manage" />
    <AppPermissionRequest Scope="http://sharepoint/content/sitecollection" Right="Manage" />
  </AppPermissionRequests>
```
* create a provider hosted app project with visual studio
* add a console application, remove the App and the Web
* in the console get a Token using the TokenHelper class
* get a Request Digest using the token, posing to _api/contextinfo
* create an item in your target list with REST using the token and Request Digest
