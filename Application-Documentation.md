# Application

<table>
<tbody>
</tbody>
</table>

### Application.Controllers.AuthenticationController.AuthenticateExternalUser(request)

Authenticates external vendor users into the system. Will redirect them to their homepage

| Name | Description |
| ---- | ----------- |
| request | *Application.Requests.Authentication.UserLogonRequest*<br>Request asks for their email address |

#### Returns

Returns a json result to tell the javascript if their login was successful

### Application.Controllers.AuthenticationController.AuthenticateInternalUser(request)

Authenticates abc users into the system. Will redirect them to their homepage

| Name | Description |
| ---- | ----------- |
| request | *Application.Requests.Authentication.UserLogonRequest*<br>Request asks for their email address |

#### Returns

Returns a json result to tell the javascript if their login was successful

### Application.Controllers.AuthenticationController.Login

Used for loading the login screen

#### Returns

Returns a login screen for external and internal users.

### Application.Controllers.BaseController.GetSessionUser

Used as a shared mthod across all controllers to quickly access the current user session.

#### Returns

Returns the active user session, will reutrn null if there is no user session

### Application.Controllers.QuoteResponseController.Create(newResponse)

For creating a new quote response for a given quote. Used by external vendor users

| Name | Description |
| ---- | ----------- |
| newResponse | *Services.EntityFramework.DbEntities.QuoteResponse*<br>Wull respond with a json object for the javascript to determine if the request has been completed |

#### Returns

Quote response object asks for a price and a text response.

### Application.Controllers.QuoteResponseController.QuoteResponseModal(request)

Loads up the html for the modal that allows for external vendor users to respond to a specific quote

| Name | Description |
| ---- | ----------- |
| request | *Application.Requests.Vendor.BaseQuoteRequest*<br>Requests a quote id fot the associated quote |

#### Returns

Returns a html string for the javascript to render in a modal

### Application.Controllers.VendorHomeController.Index

This is for the home screen of external users, it will load up a list of thier current quotes that are active for the vendor that they work for.

#### Returns

Returns a View
